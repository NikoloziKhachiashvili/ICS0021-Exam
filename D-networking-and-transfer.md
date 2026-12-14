# D — Networking and data transfer (in depth)

Weeks 8–10: interfaces and routes, ports and sockets, netcat, SSH (keys, hardening, client config, forwarding), scp/rsync, archives, firewalld.

[[_TOC_]]

---

## 0. How D tasks usually look

"Make a service reachable on port X", "block/allow traffic from Y", "forward port A to B", "set up SSH access / harden SSH / write a client config", "transfer/archive these files", "find what's listening".
**Biggest risk: locking yourself out** (firewall, sshd). Runtime first, test, then make permanent. Keep a second SSH session open.

---

## 1. Concepts in one table

| Term | Meaning | See it |
|---|---|---|
| interface | network card (`eth0`, `ens3`, `lo`) | `ip -br link` |
| IP/prefix | address + network size (`192.168.42.10/24` = 256 addresses) | `ip -br a` |
| gateway | router for everything outside your subnet | `ip r` (`default via ...`) |
| route | which interface/gateway a destination uses | `ip r get 1.1.1.1` |
| DNS | name → IP | `/etc/resolv.conf`, `getent hosts name`, `dig name` |
| port | number identifying a service on a host (TCP/UDP) | `ss -tulpn` |
| socket | one endpoint of a connection (IP:port) | `ss -tan` |
| listening | waiting for connections | `ss -tlnp` |

Wrong prefix (mask) → the host thinks some addresses are local (on-link) when they aren't, or the reverse → traffic is sent directly instead of via the gateway → it fails. `ip r get ADDRESS` shows the decision.

---

## 2. Inspect and change network config

```bash
ip -br a; ip a show eth0; ip -br link; ip r; ip -6 r
nmcli dev status; nmcli dev show eth0; nmcli con show; nmcli con show "System eth0"
hostnamectl; sudo hostnamectl set-hostname web01
cat /etc/hosts /etc/resolv.conf; getent hosts example.com
```
nmcli (connection = saved profile; device = the card). **Don't change the interface you're connected through on the exam VM** (OpenStack anti-spoofing → you lose the VM).
```bash
sudo nmcli con mod "NAME" ipv4.addresses 10.0.0.5/24 ipv4.gateway 10.0.0.1 ipv4.dns "1.1.1.1 8.8.8.8" ipv4.method manual
sudo nmcli con mod "NAME" +ipv4.addresses 10.0.0.6/24      # add a second address
sudo nmcli con up "NAME"                                    # apply
sudo nmcli con add type ethernet ifname eth1 con-name lab ipv4.method manual ipv4.addresses 10.1.1.5/24
sudo nmcli con mod "NAME" ipv6.method disabled
```
Static name: add `10.0.0.50 db01` to `/etc/hosts`.

---

## 3. Ports, sockets, testing connectivity

```bash
sudo ss -tulpn                        # t tcp, u udp, l listening, p process, n numeric
sudo ss -tlnp 'sport = :8080'         # one port
ss -tan state established
curl -v http://host:8080/; curl -I http://host/      # HTTP; -I headers only; -s silent; -o /dev/null -w '%{http_code}'
nc -zv host 22                        # is the TCP port open? (z = just check)
ping -c 3 host; tracepath host
```
Listening on `127.0.0.1:X` = only local; `0.0.0.0:X` / `*:X` = all interfaces.

### netcat (RHEL: `nc` is `ncat`)
```bash
ncat -l 9000                          # listen once (exits after first client)
ncat -lk 9000                         # keep listening (many clients)
ncat -lk 9000 --sh-exec "echo pong"   # reply to every connection
ncat host 9000                        # client; type, Ctrl+C to quit
echo hello | ncat host 9000
ncat -l 9000 > received.txt  /  ncat host 9000 < file.txt     # file transfer
```
Persistent listener = a systemd service (`ExecStart=/usr/bin/ncat -lk 9090 --sh-exec "echo pong"`, `Restart=always`, enabled), or `python3 -m http.server PORT` for HTTP.

---

## 4. SSH

### Keys
```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "nikolo@laptop"     # -N '' for no passphrase
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host
# manual: append the .pub line to ~user/.ssh/authorized_keys on the server
ssh -i ~/.ssh/id_ed25519 user@host
ssh-keygen -l -f key.pub              # fingerprint / type
ssh-keygen -R host                    # remove old host key from known_hosts
```
**Permissions sshd insists on** (or key login silently fails):
`~` not group/other-writable · `~/.ssh` 700 · `authorized_keys` 600 · private key 600 · owned by the user.
Debug: client `ssh -v user@host`; server `sudo journalctl -u sshd -n 30` ("Authentication refused: bad ownership or modes").

### Server config and hardening
On RHEL 9 `/etc/ssh/sshd_config` includes `/etc/ssh/sshd_config.d/*.conf` **at the top**, and for each keyword the **first value found wins**. So name your drop-in so it sorts first: `00-hardening.conf` (beats `50-redhat.conf`, `01-permitrootlogin.conf`).
```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
MaxAuthTries 3
LoginGraceTime 30
PermitEmptyPasswords no
X11Forwarding no
AllowUsers alice bob            # or AllowGroups sshusers — careful not to exclude yourself/the grader
ClientAliveInterval 300
ClientAliveCountMax 2
Banner /etc/issue.net
```
```bash
sudo sshd -t                          # syntax check, ALWAYS before reload
sudo systemctl reload sshd
sudo sshd -T | grep -iE 'permitroot|passwordauth|maxauthtries|allowusers'   # EFFECTIVE values
```
Keep your current session open, test in a second terminal. Changing the port also needs `semanage port -a -t ssh_port_t -p tcp 2222` + firewall, and the teacher said don't change port/ListenAddress.
Per-user exceptions: `Match User backup` block at the **end** of the file, e.g. `PasswordAuthentication yes`.

### Client config `~/.ssh/config` (mode 600)
```
Host bastion
    HostName 10.10.0.1
    User ops
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host internal
    HostName 192.168.50.10
    User ops
    ProxyJump bastion

Host *.lab
    User student
    StrictHostKeyChecking accept-new

Host old-router
    HostName 192.0.2.10
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
    KexAlgorithms +diffie-hellman-group14-sha256
```
`ssh -G internal` prints the resolved config without connecting, so you can check it without the hosts existing. First match wins, so put specific `Host` blocks before `Host *`. `ssh -Q key|kex|cipher|mac` lists what's supported. One-off jump: `ssh -J bastion ops@192.168.50.10`.

### Forwarding (tunnels)
| | Listener | Command | Effect |
|---|---|---|---|
| local `-L` | your machine | `ssh -L 8080:internal-web:80 bastion` | `localhost:8080` → internal-web:80, via bastion |
| remote `-R` | the server | `ssh -R 9000:localhost:3000 server` | server's `localhost:9000` → your port 3000 |
| dynamic `-D` | your machine | `ssh -D 1080 server` | SOCKS proxy; apps choose destinations |
Add `-N` (no shell) and `-f` (background). Config: `LocalForward 8080 internal-web:80`, `RemoteForward`, `DynamicForward 1080`. Server side needs `AllowTcpForwarding yes` (default); `GatewayPorts` for -R to bind non-locally.

---

## 5. Copying and transferring

```bash
scp file user@host:/tmp/;  scp -r dir host:/dst/;  scp host:/var/log/x.log .;  scp -P 2222 ...
rsync -av src/ dst/                  # a = archive (perms, times, links, recursive), v verbose
rsync -av src  dst/                  # WITHOUT trailing slash: copies the directory itself → dst/src/
rsync -av --delete src/ dst/         # mirror (deletes extra files in dst)
rsync -av --exclude='*.tmp' src/ dst/
rsync -av -e 'ssh -p 2222' src/ host:/dst/
rsync -avn ...                       # dry run
rsync -avz ...                       # compress in transit (not for benchmarks that say "no compression")
time cp big.tar /tmp/                # measure; output real/user/sys
```
`mv` within one filesystem = instant rename; across filesystems = copy + delete. Check which fs a path is on: `df -h PATH` or `findmnt -T PATH` or `stat -c %d PATH`.

---

## 6. Archives

```bash
tar -cf out.tar dir/                 # create        c create, f file, v verbose
tar -czf out.tar.gz dir/             # gzip          -j bzip2 (.tar.bz2)   -J xz (.tar.xz)
tar -tf out.tar  / tar -tzf out.tar.gz              # list
tar -xf out.tar -C /dest             # extract into /dest
tar -czf /backup/www.tar.gz -C /srv www            # paths inside start with www/
tar -czf out.tgz --exclude='*.tmp' --exclude='cache' dir/
tar -cpf ... / --xattrs --selinux --acls           # preserve perms/extended attributes
gzip f; gunzip f.gz; gzip -k f (keep original); gzip -t f.gz (test)
zip -r out.zip dir/; unzip f.zip -d dest/; unzip -l f.zip
```
Check an archive: `tar -tzf x.tar.gz | head`, `tar -tzf x.tar.gz | wc -l` vs `find dir | wc -l`, `gzip -t`.
Don't write the archive **inside** the directory being archived.

---

## 7. firewalld (week 10)

### Concepts
- **Zones** = rule sets; each interface/source belongs to one zone (default `public`). Traffic from a **source** listed in a zone uses that zone.
- **Runtime** (active now, lost on reload/reboot) vs **permanent** (saved in `/etc/firewalld/zones/*.xml`, active after `--reload`).
- **Services** = named port sets (`ssh`, `http`, `https`) defined in `/usr/lib/firewalld/services/`.
- Default policy of `public`: incoming not explicitly allowed is rejected.

### Everyday
```bash
sudo firewall-cmd --state; --get-default-zone; --get-active-zones; --list-all; --list-all-zones
sudo firewall-cmd --add-service=http                     # runtime
sudo firewall-cmd --permanent --add-service=http         # permanent (needs --reload to activate)
sudo firewall-cmd --reload
sudo firewall-cmd --runtime-to-permanent                 # save the current runtime set
sudo firewall-cmd --add-port=8080/tcp; --remove-port=8080/tcp; --remove-service=cockpit
sudo firewall-cmd --add-service=http --timeout=15m       # auto-removed after 15 min (runtime only)
sudo firewall-cmd --zone=trusted --add-source=10.0.0.0/24      # whole subnet → trusted zone
sudo firewall-cmd --set-default-zone=home
sudo firewall-cmd --add-icmp-block=echo-request          # block ping from everyone
sudo firewall-cmd --add-masquerade                       # NAT (for forwarding to another host)
```
Safe workflow on the exam: runtime change → test (SSH still alive? service reachable?) → `--runtime-to-permanent`.
If `firewalld` can't run (e.g. in WSL), `sudo firewall-offline-cmd` takes the same options and writes permanent config.

### Rich rules
```
rule [priority="N"] [family="ipv4"] [source address="ADDR[/PREFIX]" [invert="true"]]
     [destination address="..."] [service name="X" | port port="N" protocol="tcp|udp" | icmp-type name="echo-request"]
     [log prefix="X: " level="info" limit value="1/m"]
     accept | reject [type="icmp-port-unreachable|tcp-reset"] | drop
```
```bash
# allow http only from one host
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.0.5" service name="http" accept'
# drop one host, reject the rest of its subnet, on one port — specific rule first via priority
sudo firewall-cmd --permanent --add-rich-rule='rule priority="-10" family="ipv4" source address="192.168.42.166" port port="4242" protocol="tcp" drop'
sudo firewall-cmd --permanent --add-rich-rule='rule priority="0" family="ipv4" source address="192.168.42.0/24" port port="4242" protocol="tcp" reject'
# explicitly deny ping from a subnet
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject'
# log + accept ssh from a subnet
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.0.0/8" service name="ssh" log prefix="SSH: " level="info" limit value="3/m" accept'
sudo firewall-cmd --reload; sudo firewall-cmd --list-rich-rules
sudo firewall-cmd --permanent --remove-rich-rule='...exact same text...'
```
- **priority**: lower number = evaluated earlier; negative = before normal rules. Use it when a specific rule must beat a broader one.
- **drop** = silent (client hangs until timeout) · **reject** = immediate "connection refused / unreachable". Test from another host: `nc -zv -w3 IP PORT`.
- Copy-paste the whole rule in single quotes; values in double quotes.

### Port forwarding
```bash
# same host: 80 → 8080
sudo firewall-cmd --permanent --add-forward-port=port=80:proto=tcp:toport=8080
# to another host (needs masquerade)
sudo firewall-cmd --permanent --add-forward-port=port=80:proto=tcp:toport=8080:toaddr=10.0.0.20
sudo firewall-cmd --permanent --add-masquerade
sudo firewall-cmd --reload; sudo firewall-cmd --list-forward-ports
```
Forwarding only applies to **incoming** traffic: `curl localhost:80` from the VM itself is not redirected, so test from another machine (or check `--list-all`). There must not be a real listener on the source port if the task says so.

### Panic mode and ipsets
```bash
sudo firewall-cmd --panic-on; --panic-off; --query-panic         # drops EVERYTHING incl. your SSH
sudo firewall-cmd --permanent --new-ipset=blocklist --type=hash:ip
sudo firewall-cmd --permanent --ipset=blocklist --add-entry=203.0.113.5
sudo firewall-cmd --permanent --add-rich-rule='rule source ipset="blocklist" drop'
sudo firewall-cmd --reload; sudo firewall-cmd --info-ipset=blocklist
```

### Verify
`sudo firewall-cmd --list-all` (runtime) and `sudo firewall-cmd --permanent --list-all` (saved). They should match unless you meant otherwise.

---

## 8. Traps checklist
- Runtime vs permanent: a rule that works now may vanish on reload; a permanent one isn't active until `--reload`.
- Never `--remove-service=ssh`, never panic without auto-off.
- sshd: `sshd -t` → reload → test in a 2nd session. First value wins; name drop-ins `00-*`.
- Key login fails → permissions on `~`, `~/.ssh`, `authorized_keys`.
- rsync trailing slash changes the result.
- `ncat -l` without `-k` serves one client and exits.
- Rich rules from one IP can't be tested from the VM itself.

Man pages: `ip(8)`, `nmcli(1)`, `nmcli-examples(7)`, `ss(8)`, `ncat(1)`, `ssh(1)`, `ssh_config(5)`, `sshd_config(5)`, `ssh-keygen(1)`, `rsync(1)`, `tar(1)`, `firewall-cmd(1)`, `firewalld.richlanguage(5)`, `firewalld.zone(5)`.
