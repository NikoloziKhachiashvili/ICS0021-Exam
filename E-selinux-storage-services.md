# E — Miscellaneous: SELinux, storage, service hosting, containers (in depth)

Weeks 12, 13, 15: SELinux, partitions/LVM/filesystems/swap/fstab, web servers, reverse proxy, containers.

[[_TOC_]]

---

## 0. How E tasks usually look

"Make app X work while SELinux is enforcing", "serve this site / block this path / proxy this app", "create a partition/LV/filesystem/swap and mount it persistently", "run this container and keep it running".
On RHEL, **a service that should work but gives 403/502/permission denied while file permissions look fine is almost always SELinux.**

---

## 1. SELinux

### The idea
Normal permissions ask *"is this user allowed?"*. SELinux adds *"is this kind of process allowed to touch this kind of object?"*. Every process, file, port has a **context** `user:role:TYPE:level`, and for us only the **type** (`_t`) matters.
The policy is a list of `allow` rules: `allow httpd_t httpd_sys_content_t:file { read open getattr };`. **No rule = denied**, even with `chmod 777`.

| Thing | Typical type |
|---|---|
| nginx/httpd process | `httpd_t` |
| web content (read) | `httpd_sys_content_t` |
| web content (writable) | `httpd_sys_rw_content_t` |
| web/http ports 80, 443, 8008, 8009, 8443, 9000… | `http_port_t` |
| home files | `user_home_t` |
| /tmp files | `user_tmp_t`, `tmp_t` |
| generic /var, /srv defaults | `var_t`, `var_log_t`, `etc_t` |
| ssh port | `ssh_port_t` |

```bash
getenforce; sestatus; cat /etc/selinux/config            # Enforcing / Permissive / Disabled
ls -Z file; ls -Zd dir; ps -eZ | grep nginx; id -Z
sudo semanage port -l | grep -w 8080; sudo semanage fcontext -l | grep '/srv'
```
`setenforce 0/1` = runtime only, and only for **diagnosis**. Disabling SELinux or making the domain permissive fails the task.

### Troubleshooting flow
1. Reproduce the failure (restart the service, curl the URL).
2. `sudo ausearch -m AVC,USER_AVC -ts recent` (or `-ts today`, `-c nginx`).
3. Read it: `avc: denied { read } for pid=… comm="nginx" name="index.html" scontext=…:httpd_t:… tcontext=…:user_home_t:… tclass=file` → *httpd_t may not read a file of type user_home_t*.
4. `sudo ausearch -m AVC -ts recent --raw | audit2why` or `sudo sealert -a /var/log/audit/audit.log` → suggests the fix.
5. Apply the **right** fix (below), re-test, re-check for new AVCs (fixing one often reveals the next).
6. Hidden denials? `sudo semodule -DB` (disable dontaudit) → reproduce → `sudo semodule -B` (restore).

### The fixes, in order of likelihood
**1. Wrong file label** (files created elsewhere, `mv`'d from home, custom paths like /srv/www)
```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/www(/.*)?"     # persistent rule (regex: the dir and everything under it)
sudo restorecon -Rv /srv/www                                          # apply rules to existing files
matchpathcon /srv/www/index.html                                      # what the policy says it should be
sudo semanage fcontext -a -e /var/www /srv/www                        # "label exactly like /var/www" (equivalence)
sudo semanage fcontext -m -t ... "PATH"; sudo semanage fcontext -d "PATH"   # modify / delete rule
sudo semanage fcontext -l -C                                          # list YOUR custom rules
sudo chcon -t httpd_sys_content_t file                                # TEMPORARY, lost on restorecon/relabel
```
`mv` keeps the old label; `cp` gets the destination's default label; `cp --preserve=context` keeps it. `restorecon` is the cure.

**2. Non-standard port**
```bash
sudo semanage port -l | grep -w 8123                  # is it already some type?
sudo semanage port -a -t http_port_t -p tcp 8123      # add
sudo semanage port -m -t http_port_t -p tcp 8123      # if already defined as another type
sudo semanage port -d -t http_port_t -p tcp 8123      # remove a local definition
```

**3. A boolean (on/off switches for common behaviour)**
```bash
getsebool -a | grep httpd; sudo semanage boolean -l | grep -i proxy
sudo setsebool -P httpd_can_network_connect on        # nginx/httpd → other ports (reverse proxy)
sudo setsebool -P httpd_can_network_connect_db on     # → database
sudo setsebool -P httpd_enable_homedirs on            # ~/public_html
sudo setsebool -P httpd_read_user_content on
```
`-P` = persistent. Without it the change is lost at reboot.

**4. A custom policy module** (custom app domain, nothing above fits)
Quick way:
```bash
sudo ausearch -m AVC,USER_AVC -ts recent -c myapp --raw | audit2allow -M myapp_fix
cat myapp_fix.te                 # READ it: only allow what's needed
sudo semodule -i myapp_fix.pp
semodule -l | grep myapp_fix;  sudo semodule -r myapp_fix     # list / remove
```
Repeat (restart → exercise → ausearch → audit2allow) until no new denials. `audit2allow -m name` prints the `.te` text without building.

By hand (week 12: reference types from a supplied base module, don't redeclare them):
```
module myapp_fix 1.0;

require {
    type myapp_t;
    type myapp_conf_t;
    type myapp_log_t;
    class file { getattr open read append create write };
    class dir { getattr search add_name write };
}

allow myapp_t myapp_conf_t:file { getattr open read };
allow myapp_t myapp_log_t:dir { getattr search add_name write };
allow myapp_t myapp_log_t:file { getattr open append create };
```
```bash
checkmodule -M -m -o myapp_fix.mod myapp_fix.te
semodule_package -o myapp_fix.pp -m myapp_fix.mod
sudo semodule -i myapp_fix.pp
```
Find the real type names: read the supplied `.te`/`.fc` files, `ls -Z` the files, `ps -eZ` the process, `seinfo -t | grep myapp`, `sesearch -A -s myapp_t` (what's allowed already).
Appending to a log needs `append` (+ `open`, `getattr`); creating a file needs `create` on the file class plus `add_name write search` on the dir.

**New type** (e.g. make one file unreadable by the web server): needs macros → `make`.
```
policy_module(secret, 1.0)
type secret_file_t;
files_type(secret_file_t)
```
```bash
make -f /usr/share/selinux/devel/Makefile secret.pp && sudo semodule -i secret.pp     # pkg selinux-policy-devel
sudo semanage fcontext -a -t secret_file_t /srv/web/policy.txt && sudo restorecon -v /srv/web/policy.txt
```
No allow rule for httpd_t → denied → HTTP 403.

Permissive domain (debugging only): `sudo semanage permissive -a httpd_t` / `-d` / `semanage permissive -l`. Remove it before you finish.

---

## 2. Storage

### The stack
```
disk (/dev/vdb) → partition (/dev/vdb1) → [LVM: PV → VG → LV (/dev/vg/lv)] → filesystem (ext4/xfs) or swap → mount point (+ /etc/fstab)
```
**Only ever touch the extra disk (`/dev/vdb`…). Never `/dev/vda` / the root filesystem.**

### Look first
```bash
lsblk; lsblk -f; lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo blkid; findmnt; findmnt --fstab; df -hT; swapon --show; free -h
sudo pvs; sudo vgs; sudo lvs
```

### Partitioning (parted)
```bash
sudo parted -s /dev/vdb mklabel gpt                          # NEW partition table (wipes the old one)
sudo parted -s /dev/vdb mkpart data 1MiB 6GiB                # GPT: name start end
sudo parted -s /dev/vdb mkpart swap linux-swap 6GiB 8GiB
sudo parted -s /dev/vdb set 1 lvm on
sudo parted /dev/vdb print; sudo parted /dev/vdb unit MiB print free
sudo parted /dev/vdb rm 2                                    # delete partition 2
sudo udevadm settle; sudo partprobe /dev/vdb                 # make the kernel see changes
```
Interactive alternative: `sudo fdisk /dev/vdb` (`g` gpt, `n` new, `t` type, `p` print, `w` write). Clear signatures: `sudo wipefs -a /dev/vdb`.

### LVM
```bash
sudo pvcreate /dev/vdb1
sudo vgcreate datavg /dev/vdb1                    # add disks later: vgextend datavg /dev/vdc1
sudo lvcreate -n data -L 5G datavg                # or -l 100%FREE / -l 50%VG
sudo lvextend -r -L +2G /dev/datavg/data          # grow LV AND filesystem (-r)
sudo lvreduce -r -L 1G /dev/datavg/data           # shrink (ext4 only; -r shrinks fs first)
sudo lvremove /dev/datavg/data; sudo vgremove datavg; sudo pvremove /dev/vdb1
```
LV paths: `/dev/datavg/data` = `/dev/mapper/datavg-data`.

### Filesystems
```bash
sudo mkfs.ext4 /dev/datavg/data        sudo mkfs.xfs /dev/vdb3       sudo mkfs.ext4 -L DATA ...   (label)
sudo resize2fs /dev/datavg/data        (ext4 grow/shrink; shrink needs umount + e2fsck -f first)
sudo xfs_growfs /mnt/x                 (XFS grows only, never shrinks)
sudo e2fsck -f /dev/...                sudo xfs_repair /dev/...   (unmounted!)
```
**Shrink order:** filesystem first, then LV. **Grow order:** LV first, then filesystem. `lvextend/lvreduce -r` does both in the right order.

### Mounting persistently
```bash
sudo mkdir -p /mnt/data
sudo blkid /dev/datavg/data            # UUID="…"
```
`/etc/fstab` fields: `device  mountpoint  type  options  dump  fsck-order`
```
UUID=1111-…   /mnt/data   ext4   defaults            0 2
UUID=2222-…   none        swap   defaults            0 0
UUID=3333-…   /mnt/opt    xfs    defaults,nofail,x-systemd.device-timeout=5s 0 0
/dev/datavg/data  /mnt/data  ext4  defaults  0 2      # LV path is stable too
```
```bash
sudo findmnt --verify                  # checks fstab syntax/devices
sudo systemctl daemon-reload           # systemd re-reads fstab
sudo mount -a && findmnt /mnt/data     # mounts everything in fstab NOW: errors here = boot failure later
```
**Never reboot with an fstab that `mount -a` hasn't accepted.** No VM reset = a broken boot is fatal. `nofail` lets boot continue if that disk is missing.

### Swap
```bash
sudo mkswap /dev/vdb2;  sudo swapon /dev/vdb2;  swapon --show;  free -h
# fstab: UUID=…  none  swap  defaults  0 0     then: sudo swapon -a
# swap on an LV: lvcreate -n swap -L 1G datavg; mkswap /dev/datavg/swap
# swap file: sudo dd if=/dev/zero of=/swapfile bs=1M count=1024; chmod 600; mkswap; swapon
```

### LUKS (encrypted partition)
```bash
sudo cryptsetup luksFormat /dev/vdb3                   # type YES, passphrase
sudo cryptsetup open /dev/vdb3 secret                  # → /dev/mapper/secret
sudo mkfs.ext4 /dev/mapper/secret; sudo mount /dev/mapper/secret /mnt/secret
# /etc/crypttab:   secret  UUID=<uuid of /dev/vdb3>  none        (none = ask passphrase at boot, or a keyfile path)
# /etc/fstab:      /dev/mapper/secret  /mnt/secret  ext4  defaults  0 2
sudo cryptsetup close secret; sudo cryptsetup luksDump /dev/vdb3
```

---

## 3. Web servers

### nginx (RHEL)
```bash
sudo dnf install -y nginx; sudo systemctl enable --now nginx
sudo firewall-cmd --permanent --add-service=http; sudo firewall-cmd --reload
```
Config: main `/etc/nginx/nginx.conf` (already has a default `server` on port 80 with root `/usr/share/nginx/html`), your sites in `/etc/nginx/conf.d/*.conf`.
```nginx
server {
    listen 8080;                      # add default_server to make it the catch-all
    server_name www.example.com;      # or _ for any
    root /srv/www;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
    location ^~ /private/ {           # ^~ = prefix match that beats regex locations
        return 403;                   # or: deny all;
    }
    location = /secret.txt {          # exact match
        return 403;
    }
    location /admin/ {
        allow 10.0.0.0/24;
        deny all;
    }
    location /api/ {
        proxy_pass http://127.0.0.1:5000/;     # trailing / → /api/x is sent as /x
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    location /app/ {                  # websockets apps (e.g. HedgeDoc)
        proxy_pass http://127.0.0.1:3000/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
    location /files/ {
        alias /data/public/;          # alias: /files/x → /data/public/x  (root would give /data/public/files/x)
        autoindex on;
    }
}
```
Basic auth: `sudo dnf install httpd-tools; sudo htpasswd -c /etc/nginx/.htpasswd alice` + in a location: `auth_basic "Restricted"; auth_basic_user_file /etc/nginx/.htpasswd;`.
```bash
sudo nginx -t && sudo systemctl reload nginx
curl -i http://127.0.0.1:8080/;  curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/private/x
sudo tail /var/log/nginx/error.log
```
| Symptom | Likely cause |
|---|---|
| 403 on a file that exists | SELinux label, or Unix perms (nginx user needs r on file, x on every dir), or no index file |
| 404 | wrong `root`, or `root` vs `alias` confusion |
| 502 Bad Gateway | backend down, wrong port, or SELinux `httpd_can_network_connect` off |
| nginx won't start | `nginx -t`; port in use; SELinux port type (`semanage port`) |

SELinux for a site in /srv: `semanage fcontext -a -t httpd_sys_content_t "/srv/www(/.*)?"` + `restorecon -Rv /srv/www`.

### Apache httpd (alternative)
`/etc/httpd/conf/httpd.conf` (`Listen 80`), sites in `/etc/httpd/conf.d/*.conf`, check `httpd -t` / `apachectl configtest`.
```apache
Listen 8080
<VirtualHost *:8080>
    DocumentRoot /srv/www
    <Directory "/srv/www">
        Require all granted
    </Directory>
    <Directory "/srv/www/private">
        Require all denied
    </Directory>
    ProxyPass        /api/ http://127.0.0.1:5000/
    ProxyPassReverse /api/ http://127.0.0.1:5000/
</VirtualHost>
```
Don't run nginx and httpd on the same port.

### "Only reachable locally"
Bind the backend to `127.0.0.1` (app option or container `-p 127.0.0.1:3000:3000`), don't open its port in the firewall. Verify: `ss -tlnp | grep 3000` shows `127.0.0.1:3000`.

---

## 4. Containers (podman)

```bash
podman search nginx; podman pull docker.io/library/nginx:alpine; podman images
podman run -d --name web -p 8080:80 docker.io/library/nginx:alpine          # -d background, -p host:container
podman run -d --name app -p 127.0.0.1:3000:3000 -e KEY=value -v /srv/data:/data:Z IMAGE
podman ps; podman ps -a; podman logs -f web; podman exec -it web sh; podman inspect web
podman stop web; podman start web; podman rm web; podman rmi IMAGE
podman system prune -a [--volumes]                                           # remove unused everything
podman build -t myimg:1.0 -f Containerfile .
podman volume create data; podman run -v data:/var/lib/data ...
```
`Containerfile`:
```dockerfile
FROM docker.io/library/alpine:3.20
RUN apk add --no-cache python3
COPY site/ /srv/
WORKDIR /srv
EXPOSE 8000
CMD ["python3", "-m", "http.server", "8000"]
```
- `:Z` on a bind mount relabels it for SELinux (private to this container); `:z` = shared. Without it: permission denied inside the container.
- Rootless containers (your normal user) can't publish ports below 1024; use root (`sudo podman`) or a high port.
- Names: use full image names (`docker.io/library/...`) to avoid the short-name prompt.

**Keep it running across reboots: quadlet**
`/etc/containers/systemd/web.container` (root) or `~/.config/containers/systemd/web.container` (rootless):
```ini
[Unit]
Description=Web container

[Container]
Image=docker.io/library/nginx:alpine
ContainerName=web
PublishPort=127.0.0.1:8080:80
Volume=/srv/www:/usr/share/nginx/html:Z
Environment=TZ=Europe/Tallinn

[Service]
Restart=always

[Install]
WantedBy=multi-user.target default.target
```
```bash
sudo systemctl daemon-reload && sudo systemctl start web.service      # (--user for rootless)
systemctl status web.service                                          # generated unit; "enable" isn't needed, [Install] handles boot
loginctl enable-linger $USER                                          # rootless: keep user services running after logout
```
Older way: `podman generate systemd --new --files --name web` → copy unit to `/etc/systemd/system/` → `enable --now`.

---

## 5. Traps checklist
- SELinux: `semanage fcontext` + `restorecon` (not `chcon`), `setsebool -P`, never disable/permissive as a "fix".
- Read the newest AVC after each fix; there's often a second one.
- Storage: only `/dev/vdb`; `mount -a` before any reboot; UUIDs in fstab; shrink fs before LV.
- nginx: `nginx -t`; default server on port 80 already exists; `proxy_pass` trailing slash; `alias` vs `root`.
- Backend "local only" → bind 127.0.0.1 and keep its port closed in firewalld.
- Containers: `:Z` for volumes; rootless can't bind <1024; quadlet + `daemon-reload` for persistence.

Man pages: `selinux(8)`, `semanage-fcontext(8)`, `semanage-port(8)`, `semanage-boolean(8)`, `restorecon(8)`, `audit2allow(1)`, `ausearch(8)`, `httpd_selinux(8)` (if installed), `parted(8)`, `lvm(8)`, `lvcreate(8)`, `fstab(5)`, `mkswap(8)`, `cryptsetup(8)`, `crypttab(5)`, `podman-run(1)`, `podman-systemd.unit(5)`.
