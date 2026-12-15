# ICS0021 Linux Administration — Exam notes

[[_TOC_]]

ssh -J nikolo@10.13.76.67 nikolo@192.168.42.95

---

## Quick index — task wording → Ctrl+F keyword

Search the **keyword** (Ctrl+F in GitLab, or `grep -n -i -A8 'keyword' ICS0021-exam-notes.md`). Section letter = exam category.

| If the task says… | Search for | Section |
|---|---|---|
| create/modify/lock/expire a user, add to group | `useradd`, `usermod` | A |
| suspicious account, backdoor, UID 0, investigate users | `suspicious account` | A |
| give sudo rights, run command as root without password | `visudo` | A |
| password policy, lockout after N failures, only wheel can su | `pwquality`, `faillock`, `pam_wheel` | A |
| owner/group/others must have read/write/execute | `chmod`, `stat -c` | A |
| new files must inherit group, default permissions, umask | `setgid`, `umask` | A |
| user X must have access but Y not (named users), ACL | `setfacl` | A |
| find files by permission/owner/size/name, locate paths | `find PATH`, `-perm`, `-size` | A |
| write a script, arguments, error handling, exit code | `Bash template` | B |
| script reads a file line by line | `while read` | B |
| options like -f -d, cleanup on exit | `getopts`, `trap` | B |
| count/filter/extract from logs or text | `Text processing`, `uniq -c` | B |
| any language allowed | `Python fallback` | B |
| react to failed SSH logins, panic mode | `panic` | B / D |
| run at a time / every N minutes | `cron` (table of 15 schedules) | B |
| run once a day even if machine was off | `anacron` | B |
| systemd timer, every minute, OnCalendar | `OnCalendar`, `timers.target` | B |
| process state, PID, nice/renice, signals, stop/continue | `STAT codes`, `renice`, `kill -STOP` | C |
| file descriptors, cwd, executable, I/O stats of a process | `/proc/$PID` | C |
| create/fix/enable a service, service won't start | `myapp.service`, `troubleshooting` | C |
| journal, logs survive reboot | `journalctl`, `Storage=persistent` | C |
| send messages to a file / remote log server, facility | `rsyslog`, `logger` | C |
| rotate logs daily, keep N, compress, mail | `logrotate` | C |
| time sync, NTP, chronyd | `chrony` | C |
| install/remove/reinstall, who owns a file, broken package | `dnf`, `rpm -qf`, `rpm -V` | C |
| missing dependency, rpm -i error | `dnf provides` | C |
| undo/revert an installation | `history undo` | C |
| build an RPM, spec file, noarch | `rpmbuild`, `%files` | C |
| kernel argument, disable IPv6, boot parameter | `grubby` | C |
| initramfs, unpack | `lsinitrd` | C |
| emergency mode, rd.break, recover boot | `rd.break` | C |
| disk full, memory, load, health check | `Quick health` | C |
| IP address, routes, interfaces, DNS | `ip r`, `nmcli` | D |
| what's listening on a port | `ss -tulpn` | D |
| simple TCP listener / client, test a port | `ncat`, `nc -zv` | D |
| SSH keys, passwordless login | `ssh-copy-id` | D |
| harden SSH, disable root/password login | `00-hardening`, `sshd -T` | D |
| SSH client config, jump host, legacy algorithms | `ProxyJump`, `HostKeyAlgorithms` | D |
| tunnel, port forwarding over SSH, SOCKS | `-L`, `Forwarding` | D |
| copy between machines, benchmark transfers | `rsync`, `time cp` | D |
| zip/tar/gzip archives, extract | `tar -czf`, `unzip` | D |
| open a port/service in the firewall | `firewall-cmd`, `--add-service` | D |
| drop/reject from an IP or subnet, block ping, priority | `rich-rule`, `priority` | D |
| redirect port 80 to 8080 | `forward-port` | D |
| blocklist of IPs | `ipset` | D |
| SELinux denial, "must work while enforcing" | `ausearch`, `audit2allow` | E |
| label files for a service, wrong context after mv | `fcontext`, `restorecon` | E |
| service on non-standard port blocked by SELinux | `semanage port` | E |
| allow web server to connect/proxy | `setsebool`, `httpd_can_network_connect` | E |
| write a policy module referencing existing types | `checkmodule`, `require {` | E |
| new SELinux type, make a file unreadable by httpd | `files_type`, `week12_secret` | E |
| partition, LVM, volume group, logical volume | `parted`, `lvcreate` | E |
| mount at boot, fstab | `fstab`, `findmnt --verify` | E |
| swap | `mkswap`, `swapon` | E |
| grow/shrink a filesystem or LV | `lvextend`, `lvreduce` | E |
| encrypted disk | `LUKS`, `crypttab` | E |
| web server, serve static files, block one file | `nginx`, `location =` | E |
| reverse proxy, sub-path, app only reachable locally | `proxy_pass`, `127.0.0.1:3000` | E |
| run/build/remove a container, image | `podman run`, `Containerfile` | E |
| container must survive reboot | `quadlet`, `enable-linger` | E |
| export variables, PS1, vim, tmux | `Appendix` | — |

---

## 0. Exam day — read this first

**Format:** 3 h net · 5 tasks × 8 pts = 40 · **each task is pass/fail** (all criteria or 0) · categories A–E (likely one each) · VM is RHEL/Rocky 9 family · **no VM reset**.

### First 10 minutes
1. Log into Ubuntu → **start screen recording**.
2. One search engine with AI off: `https://noai.duckduckgo.com/`
3. SSH to the VM, then immediately: `tmux new -s exam` (reattach later: `tmux a -t exam`)
4. `tree ~/exam` → read **all 5 tasks** before touching anything.
5. Rank them: quickest/surest first. **Scripting task last** unless trivial (teacher warned about it).

### During
- Time-box ~30 min per task. Stuck → move on (sunk cost!). Come back later.
- One finished task > three half-done ones (pass/fail).
- Run local **verifier** scripts if a task has them. Real grader feedback lands under `~/exam/*` — it runs on a delay, so **verify yourself**, don't trial-and-error.
- Grader thinks you're right but it says wrong → message teacher on Teams, move on.
- Copy names/paths/ports **from the task text** (graders are literal).
- Grading checks the end result, not how you got there.

### Don't brick the VM (no reset!)
| Before you… | Do this |
|---|---|
| edit any config | `sudo cp -a FILE FILE.bak` |
| touch sshd | `sudo sshd -t` before reload, keep current session open, test with a **second** SSH session |
| touch firewall | add rules **runtime first** (`--timeout 15m` for risky ones), check SSH still works, then `--runtime-to-permanent`. Never remove `ssh` service |
| panic mode | only ever with an automatic `--panic-off` (see panic script) |
| edit fstab | `sudo findmnt --verify` + `sudo mount -a` — never reboot with an untested fstab. Consider `nofail` on non-root mounts |
| edit sudoers | only `visudo` / `visudo -f /etc/sudoers.d/x`, then `visudo -c` |
| kernel args | only `grubby`, never edit grub.cfg. `grubby --info DEFAULT` before reboot |
| network | **don't change the main interface's IP/connection** (OpenStack anti-spoofing → you lose the VM) |
| SELinux | never disable it (task fails anyway). `setenforce 0` only to diagnose, then `setenforce 1` |
| /dev/vda | never partition/format it. Only extra disks (`/dev/vdb`) |

### Persistence checklist (things that silently fail after reboot/restart)
- service: `systemctl enable --now X` (check `is-enabled`)
- firewall: `--permanent` + `--reload` or `--runtime-to-permanent`
- SELinux file labels: `semanage fcontext` + `restorecon` (not just `chcon`)
- SELinux booleans: `setsebool -P`
- mounts/swap: `/etc/fstab` with UUID
- umask/env/PS1: in `~/.bashrc` (login shells source it via `~/.bash_profile`)
- kernel args: `grubby`
- containers: quadlet/systemd unit + `loginctl enable-linger` if rootless

### Man pages = fastest docs
`man -k keyword` · `man 5 crontab` · `man anacrontab` · `man logrotate` · `man 5 fstab` · `man systemd.timer` · `man systemd.time` · `man systemd.service` · `man 5 firewalld.richlanguage` · `man firewall-cmd` · `man 5 sshd_config` · `man 5 ssh_config` · `man semanage-fcontext` · `man semanage-port` · `man nmcli-examples` · `man 5 proc` · `man find` (EXPRESSION section) · `man rsyslog.conf`
Search inside man: `/word`, `n` next, `q` quit.

---

## A. Users and access control

### Users & groups
```bash
id user; getent passwd user; getent group grp; groups user
sudo useradd -m -s /bin/bash -c "Comment" user        # -u UID, -G grp1,grp2, -d /home/x
sudo passwd user                                       # or: echo 'user:Pass123!' | sudo chpasswd
sudo usermod -aG grp user          # ADD to supplementary group (-a !! without it you replace all groups)
sudo usermod -s /sbin/nologin user # change shell
sudo usermod -L user / -U user     # lock / unlock password
sudo usermod -e 1 user             # expire account (or: sudo chage -E 0 user)
sudo gpasswd -d user grp           # remove from group
sudo groupadd [-g GID] grp; sudo groupdel grp
sudo userdel -r user               # removes home + mail spool; private group removed if empty
chage -l user; sudo chage -M 90 -W 7 user; sudo chage -d 0 user   # force pw change at next login
su - user        # LOGIN shell (reads .bash_profile)   sudo -iu user   # same via sudo
```
Files: `/etc/passwd` (name:x:UID:GID:comment:home:shell) · `/etc/shadow` · `/etc/group` · `/etc/gshadow` · `/etc/login.defs` (UID_MIN, PASS_MAX_DAYS, umask defaults) · `/etc/skel` · `/etc/shells`

### Investigating a suspicious account (week 3)
```bash
awk -F: '$3==0' /etc/passwd                          # UID 0 besides root = backdoor
awk -F: '$3>=1000 {print $1,$3,$6,$7}' /etc/passwd   # human users, home, shell
awk -F: '$3<1000 && $7!~/nologin|false/' /etc/passwd # system user with login shell
sudo awk -F: '$2==""' /etc/shadow                     # empty password
getent group wheel                                   # who has sudo
sudo ls -la /home/*/.ssh/ ; sudo cat /home/X/.ssh/authorized_keys
ls -la /home ; ls -ld /tmp/* /dev/shm/*               # odd homes (in /tmp, hidden dirs, wrong owner)
last; lastlog; sudo lastb; who; w
sudo journalctl _COMM=useradd _COMM=usermod --no-pager
sudo grep -r . /etc/sudoers.d/
```
Remove + verify:
```bash
sudo userdel -r baduser
getent passwd baduser || echo "user gone"
getent group baduser  || echo "group gone"       # else: sudo groupdel baduser
ls -ld /home/baduser 2>&1                          # "No such file"
```

### sudo
```bash
sudo visudo -f /etc/sudoers.d/name       # file mode 0440
```
```
alice   ALL=(ALL)       ALL
%ops    ALL=(ALL)       NOPASSWD: ALL
bob     ALL=(root)      NOPASSWD: /usr/bin/systemctl restart httpd, /usr/bin/journalctl
Cmnd_Alias NETCMD = /usr/bin/nmcli, /usr/sbin/ip
carol   ALL=(ALL)       NETCMD
```
Check: `sudo visudo -c` · `sudo -l -U alice`. Full paths required (`which cmd`). Adding to `wheel` = full sudo on RHEL.

### PAM bits
- Configs: `/etc/pam.d/*` (system-auth, password-auth, sshd, su). Managed by `authselect` (`authselect current`).
- Password quality: `/etc/security/pwquality.conf` → `minlen = 12`, `dcredit = -1`, `ucredit = -1`…
- Lockout: `sudo authselect enable-feature with-faillock`, `/etc/security/faillock.conf` → `deny = 3`, `unlock_time = 600`. `faillock --user X` / `sudo faillock --user X --reset`
- Only wheel may `su`: `/etc/pam.d/su` uncomment `auth required pam_wheel.so use_uid`
- Limits: `/etc/security/limits.conf` / `limits.d/` → `user hard nproc 50`
- Access by origin: `/etc/security/access.conf` (with pam_access)

### Permissions
`r=4 w=2 x=1` · order: user group other · special: setuid `4000`, setgid `2000`, sticky `1000`
```bash
chmod 640 f;  chmod u=rw,g=r,o= f;  chmod g+s dir;  chmod +t dir
sudo chown user:group f;  sudo chown -R user: dir;  sudo chgrp grp f
stat -c '%a %U:%G %n' f       # quick verify
```
| Requirement | mode |
|---|---|
| owner rw, group r, other none | 640 |
| owner rx, group rwx, other none | 570 |
| everyone full | 777 |
| owner rw only | 600 |
Dir: `x` = enter, `r` = list, `w` = create/delete inside (needs x too). Sticky on dir = only owner deletes own files (/tmp).

Week 4 ownership script (re-runnable):
```bash
#!/bin/bash
H=/home/UNI_ID
sudo chown hwuser1:hwgroup1 $H/file1; sudo chmod 640 $H/file1
sudo chown hwuser2:hwgroup2 $H/file2; sudo chmod 570 $H/file2
sudo chown hwuser3:hwgroup3 $H/file3; sudo chmod 777 $H/file3
```

### umask & setgid dirs (week 4 lab)
- umask removes bits: files from 666, dirs from 777. `umask 027` → file 640, dir 750. `umask 007` → file 660, dir 770. `umask 022` → 644/755.
- Persistent per user: `echo 'umask 007' >> ~operator1/.bashrc` → test in a **fresh login shell** `sudo -iu operator1` then `umask`.
- System-wide: `/etc/profile.d/x.sh` or `/etc/login.defs`.
- New files inheriting dir's group: `sudo chgrp operators /tmp/shared && sudo chmod g+s /tmp/shared` (changing group alone doesn't inherit).

### ACLs
```bash
setfacl -m u:alice:rw,u:bob:r,u:carol:--- file   # --- = explicitly no access
setfacl -m g:devs:rx file
setfacl -x u:carol file        # remove entry
setfacl -b file                # remove all ACLs
setfacl -R -m u:alice:rwX dir  # X = exec only on dirs/already-exec files
setfacl -d -m u:alice:rx dir   # DEFAULT ACL → inherited by new files/dirs
getfacl file                   # check "#effective:" — the MASK limits named users/groups!
setfacl -m m::rwx file         # fix mask if effective perms are cut
getfacl a | setfacl --set-file=- b   # copy ACL
```
⚠️ `chmod g=...` on a file with ACL changes the **mask**, not the owning group → can silently cut ACL perms. Set ACLs **after** chmod.

Week 4 ACL script:
```bash
#!/bin/bash
H=/home/UNI_ID
sudo setfacl -m u:hwuser1:r,u:hwuser2:r,u:hwuser3:--- $H/acl-file1
sudo setfacl -m u:hwuser1:rw,u:hwuser3:rw,u:hwuser2:r $H/acl-file2
sudo setfacl -m u:hwuser1:r,u:hwuser2:rx,u:hwuser3:rx $H/acl-file3
```

### find
```bash
find PATH [-maxdepth 1] TESTS -print 2>/dev/null
-type f|d|l   -name '*.log'   -iname   -user U   -group G   -nouser   -nogroup
-perm 0644    # exactly
-perm -u=x    # ALL these bits set  (-perm -4100 = setuid AND u+x)
-perm /111    # ANY of these bits set
! -perm -u=r  # owner cannot read
-size +1M     # ⚠ rounds UP to MiB units: "+1M" means ≥ 2 units → misses exactly 1 MiB
-size +1048575c   # "at least 1 MiB" exactly (c = bytes)
-mmin -60  -mtime -1  -newer ref
-regextype posix-extended -regex '.*/[0-9]{3}[^/]*ID[^/]*\.[A-Za-z]{5}'   # regex matches WHOLE path
-path /var/log -prune -o ... -print          # skip subtree (needs explicit -print)
-exec ls -l {} \;   |  -exec chmod 600 {} +
```
Memory-backed fs: `findmnt -t tmpfs` (e.g. `/dev/shm`, `/run`, maybe `/tmp`).
"Directly under /etc" → `-maxdepth 1 -mindepth 1`. "Under /usr but not /usr/local" → `find /usr -path /usr/local -prune -o ... -print`.
Examples from week 4:
```bash
find /dev/shm -type f -nogroup -perm /111
find /etc -maxdepth 1 -type d -name '*UNI_ID*'
find /usr -path /usr/local -prune -o -type f ! -perm -u=r -print
find /var -maxdepth 1 -type f -regextype posix-extended -regex '/var/[0-9]{3}[^/]*UNI_ID[^/]*\.[A-Za-z0-9]{5}'
find /usr -path /usr/local -prune -o -type f -size +1048575c -print
```

---

## B. Scripting and automation

### Bash template — copy, fill in
```bash
#!/bin/bash
# Usage: script.sh FILE DIRECTORY
set -uo pipefail          # NOT -e when the script must continue after per-item errors

usage() { echo "Usage: $0 FILE DIRECTORY" >&2; exit 1; }
err()   { echo "Error: $*" >&2; }

[[ $# -eq 2 ]] || usage
file=$1
dir=$2
[[ -r $file ]] || { err "cannot read file: $file"; exit 1; }
[[ -d $dir ]]  || { err "not a directory: $dir"; exit 1; }

while read -r name value || [[ -n ${name:-} ]]; do      # || handles missing last newline
    [[ -z ${name:-} || $name == \#* ]] && continue      # skip blank lines / comments
    target="$dir/$name"
    if [[ ! -e $target ]]; then
        err "missing file: $name"
        continue
    fi
    # ... do the work on "$target" with "$value"
done < "$file"

exit 0
```
Make executable: `chmod +x script.sh`. Check: `bash -n script.sh` (syntax), `bash -x script.sh args` (trace), `shellcheck script.sh` (if installed).
Exit codes: `0` ok, non-zero error. `$?` = last status. Test failure paths too (no args, missing file, bad dir).

### Week 5 permissions script (solution shape)
```bash
#!/bin/bash
if [[ $# -ne 2 ]]; then
    echo "Usage: $0 PERMISSIONS_FILE DIRECTORY" >&2
    exit 1
fi
perm_file=$1; dir=$2
[[ -f $perm_file ]] || { echo "Error: no such permissions file: $perm_file" >&2; exit 1; }
[[ -d $dir ]]       || { echo "Error: no such directory: $dir" >&2; exit 1; }

while read -r name mode || [[ -n $name ]]; do
    [[ -z $name ]] && continue
    if [[ ! $mode =~ ^[0-7]{3,4}$ ]]; then
        echo "Error: invalid mode '$mode' for $name" >&2; continue
    fi
    if [[ ! -e "$dir/$name" ]]; then
        echo "Error: missing file: $name" >&2; continue
    fi
    chmod "$mode" "$dir/$name"
done < "$perm_file"
exit 0
```

### Bash cheat sheet
```bash
$0 script  $1..$9 args  ${10}  $# count  "$@" all args (quoted!)  $? status  $$ PID  $! last bg PID
[[ -f f ]] file  -d dir  -e exists  -r -w -x  -s non-empty  -z "$s" empty  -n "$s" non-empty
[[ $a == "x" ]]  [[ $a != x ]]  [[ $a =~ ^[0-9]+$ ]]  (( n > 5 ))  [[ $n -lt 5 ]]
for f in /dir/*.txt; do ...; done
for ((i=0; i<5; i++)); do ...; done
for i in {1..10}; do ...; done
while read -r line; do ...; done < file
cmd | while read -r a b; do ...; done        # runs in subshell: vars don't survive
case $x in start) ...;; stop|halt) ...;; *) ...;; esac
f() { local x=$1; echo "$x"; return 0; }
out=$(cmd)        n=$(( a + b ))      read -rp "Prompt: " var
${v:-default}  ${#v} length  ${v#prefix} ${v##*/} basename  ${v%.txt} ${v%/*} dirname  ${v//a/b}  ${v^^} upper
arr=(a b c); arr+=(d); echo "${arr[@]}" "${#arr[@]}" "${arr[1]}" "${arr[@]:1:2}"
declare -A m; m[key]=val; for k in "${!m[@]}"; do echo "$k=${m[$k]}"; done
mapfile -t lines < file
cmd1 && cmd2 || echo failed
trap 'rm -f "$tmp"' EXIT          trap 'echo bye; exit 130' INT TERM
tmp=$(mktemp)                      source ./lib.sh   (or . ./lib.sh)
```
getopts:
```bash
while getopts ":f:d:vh" opt; do
  case $opt in
    f) file=$OPTARG ;;
    d) dir=$OPTARG ;;
    v) verbose=1 ;;
    h) usage ;;
    :) echo "-$OPTARG needs a value" >&2; exit 2 ;;
    \?) echo "unknown option -$OPTARG" >&2; exit 2 ;;
  esac
done
shift $((OPTIND - 1))
```
Logging: `logger -t myscript -p user.err "message"` or `echo "msg" >&2`.

### Redirection & pipes
```bash
cmd > out   >> append   2> err   &> both   2>&1 (stderr→stdout; put AFTER >file)   < in
cmd | tee file | next     cmd | tee -a file     sudo tee /etc/x <<< "text"   (sudo + redirect!)
cat <<'EOF' > file        # heredoc, 'EOF' = no variable expansion
...
EOF
export VAR=1   # visible to child processes; VAR=1 cmd → only for that command
```

### Text processing
```bash
grep -E 'a|b' -i -v -c -n -o -r -l -w -A2 -B2      grep -oE '[0-9]+(\.[0-9]+){3}'   # IPs
cut -d: -f1,7 /etc/passwd          awk -F: '$3>=1000 {print $1}' /etc/passwd
awk '{s+=$2} END {print s}'        awk 'NR>1 {print $NF}'        awk -v x=5 '$2>x'
sed -n '5,10p'   sed 's/old/new/g'   sed -i.bak 's/^#\(Port\)/\1/' file   sed '/^$/d'   sed -E 's/([0-9]+)/<\1>/'
sort -n -r -k2 -t:   sort -u   uniq -c (needs sorted input)   wc -l   tr 'a-z' 'A-Z'   tr -d '\r'   tr -s ' '
head -n 5  tail -n 5  tail -f  xargs -r -I{} cmd {}  paste -sd+ | bc   column -t   comm   diff -u
# classic: count per value
journalctl -u sshd --no-pager | grep -oE 'from [0-9.]+' | awk '{print $2}' | sort | uniq -c | sort -rn
```

### Python fallback (when "any language" is allowed)
RHEL 9 has `/usr/bin/python3` (dnf depends on it). If the task says **Bash script**, write Bash.
```python
#!/usr/bin/env python3
import os, sys, subprocess

def err(msg):
    print(f"Error: {msg}", file=sys.stderr)

if len(sys.argv) != 3:
    err(f"usage: {sys.argv[0]} FILE DIRECTORY"); sys.exit(1)
path, directory = sys.argv[1], sys.argv[2]
if not os.path.isfile(path): err(f"no such file: {path}"); sys.exit(1)
if not os.path.isdir(directory): err(f"no such directory: {directory}"); sys.exit(1)

with open(path) as fh:
    for line in fh:
        parts = line.split()
        if len(parts) != 2 or parts[0].startswith("#"):
            continue
        name, mode = parts
        target = os.path.join(directory, name)
        if not os.path.exists(target):
            err(f"missing file: {name}"); continue
        os.chmod(target, int(mode, 8))
        # shell command example:
        # r = subprocess.run(["ls", "-l", target], capture_output=True, text=True); print(r.stdout)
sys.exit(0)
```

### Panic-mode script (week 10) — safe version
```bash
#!/bin/bash
# Run as root. Watches sshd journal; on a new failed login → panic for 8 s.
trap 'firewall-cmd --panic-off >/dev/null 2>&1' EXIT      # never leave panic on
journalctl -u sshd -f -n 0 -o cat | while read -r line; do
    if [[ $line =~ (Failed\ password|Invalid\ user|authentication\ failure|Connection\ closed\ by\ (invalid|authenticating)\ user) ]]; then
        firewall-cmd --panic-on
        sleep 8
        firewall-cmd --panic-off
    fi
done
```
Test it **with a safety net**: `sudo timeout 60 ./panic-mode.sh` and trigger a failure from another host. Check `firewall-cmd --query-panic`. Look at real failure lines first: `sudo journalctl -u sshd -n 50 -o cat`.

### cron
Format: `minute hour day-of-month month day-of-week command` (dow 0/7 = Sun, 1 = Mon). `*/n` step, `a-b` range, `a,b` list.
```bash
crontab -e / -l / -r      sudo crontab -u user -e
/etc/crontab and /etc/cron.d/x  → have an extra USER field:  0 3 * * * root /path/cmd
```
⚠ If **both** day-of-month and day-of-week are restricted, it runs when EITHER matches.

Week 5 lab exercise number: `echo $(( 0x$(printf '%s' "$USER" | sha256sum | cut -c1-15) % 15 + 1 ))`
| # | Schedule | Line |
|---|---|---|
| 1 | every day 08:00 | `0 8 * * *` |
| 2 | Mon 18:30 | `30 18 * * 1` |
| 3 | every 15 min | `*/15 * * * *` |
| 4 | minute 10 of every hour | `10 * * * *` |
| 5 | 1st of month midnight | `0 0 1 * *` |
| 6 | Fri & Sat 23:45 | `45 23 * * 5,6` |
| 7 | weekdays 09:00 | `0 9 * * 1-5` |
| 8 | every 5 min, 09–17 | `*/5 9-17 * * *` |
| 9 | noon in Jun–Aug | `0 12 * 6-8 *` |
| 10 | 1st & 15th 07:30 | `30 7 1,15 * *` |
| 11 | every 20 min 08–12 weekdays | `*/20 8-12 * * 1-5` |
| 12 | Sundays Jan & Feb 05:10 | `10 5 * 1,2 0` |
| 13 | every minute in 03:00 hour | `* 3 * * *` |
| 14 | 00:05 every 3rd day from day 1 | `5 0 */3 * *` |
| 15 | every 7 min in 9,13,17 h Mon/Wed/Fri | `*/7 9,13,17 * * 1,3,5` |

### anacron
`/etc/anacrontab`: `period(days|@daily|@weekly|@monthly)  delay(min)  job-id  command`
```
1   5   ics0021.permissions   /home/UNI_ID/ics0021/05/homework-permissions.sh /home/UNI_ID/ics0021/05/sample.txt /home/UNI_ID/ics0021/05/files
```
Check syntax `sudo anacron -T`; force-run now `sudo anacron -f -n -d`. Timestamps: `/var/spool/anacron/`.

### systemd timer + oneshot service
`/etc/systemd/system/x.service`
```ini
[Unit]
Description=Do the thing

[Service]
Type=oneshot
ExecStart=/usr/local/bin/thing.sh /etc/thing.conf /var/lib/thing
```
`/etc/systemd/system/x.timer`
```ini
[Unit]
Description=Run x every minute

[Timer]
OnCalendar=*-*-* *:*:00
AccuracySec=1s
Persistent=true
Unit=x.service

[Install]
WantedBy=timers.target
```
```bash
sudo systemd-analyze verify /etc/systemd/system/x.{service,timer}
systemd-analyze calendar 'Mon..Fri 09:00'      # test OnCalendar expressions
sudo systemctl daemon-reload && sudo systemctl enable --now x.timer
systemctl list-timers ; journalctl -u x.service
```
OnCalendar examples: `daily`, `hourly`, `minutely`, `*:0/15` (every 15 min), `Mon *-*-* 18:30`, `*-*-01 00:00`. Relative: `OnBootSec=5min`, `OnUnitActiveSec=1h`.

---

## C. System maintenance and monitoring

### Processes (week 6)
```bash
ps aux;  ps -ef;  ps -eo pid,ppid,ni,stat,%cpu,%mem,rss,etime,cmd --sort=-%cpu | head
ps -o pid,ppid,ni,stat,cmd -p PID       pgrep -a sleep     pstree -p      top / htop
sleep 600 &          # background, prints [job] PID      echo $!
Ctrl+Z → jobs → bg %1 → fg %1 → Ctrl+C
kill -l              kill PID (TERM)   kill -STOP PID   kill -CONT PID   kill -9 PID   kill -HUP PID
pkill -f pattern     killall sleep
nice -n 10 sleep 7h &       renice -n 15 -p PID      # lowering priority = ok as user; raising needs root
nohup cmd &   disown        # survive logout (or tmux)
```
STAT codes: `R` running · `S` sleeping (interruptible) · `D` uninterruptible (I/O) · `T` stopped · `t` traced · `Z` zombie · `I` idle kernel thread · extra: `s` session leader, `+` foreground, `<` high prio, `N` low prio, `l` multithreaded.

Inspect a process:
```bash
PID=$(systemctl show -p MainPID --value X.service)
cat /proc/$PID/status          # State, PPid, Uid, VmRSS, Threads
sudo ls -l /proc/$PID/fd       # 0 stdin 1 stdout 2 stderr, sockets, files
sudo readlink /proc/$PID/cwd   # working dir      sudo readlink /proc/$PID/exe   # ELF binary
sudo cat /proc/$PID/io         # rchar/wchar (all I/O syscalls), read_bytes/write_bytes (actual storage)
tr '\0' ' ' < /proc/$PID/cmdline; sudo tr '\0' '\n' < /proc/$PID/environ
sudo lsof -p $PID;  ss -tlnp | grep $PID
ps -o %cpu,%mem,rss -p $PID; sleep 10; ps -o %cpu,%mem,rss -p $PID   # two samples
```

### systemd services
```bash
systemctl status X; systemctl start|stop|restart|reload X; systemctl enable --now X; disable --now
systemctl is-active X; is-enabled X; systemctl --failed; systemctl cat X; systemctl show -p ExecStart X
sudo systemctl edit X            # drop-in override   (--full = edit whole unit copy)
sudo systemctl daemon-reload     # after ANY unit file change
sudo systemctl mask/unmask X     systemctl get-default / set-default multi-user.target
```
Custom long-running service `/etc/systemd/system/myapp.service`:
```ini
[Unit]
Description=My app
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/bin/python3 -m http.server 8080 --directory /srv/myapp
User=nobody
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
Broken service troubleshooting: `systemctl status X` → `journalctl -xeu X` → `systemctl cat X` → check ExecStart path exists & is executable, User exists, config syntax (`nginx -t`, `httpd -t`, `sshd -t`, `rsyslogd -N1`), ports in use (`ss -tlnp`), SELinux denials (`ausearch -m AVC -ts recent`) → fix → `daemon-reload` → `restart` → `status`.

### journald
```bash
journalctl -u X -f            -b / -b -1 / --list-boots      --since "10 min ago" --until "..."
journalctl -p err             -t TAG        _COMM=sshd        -k (kernel)     -o cat / -o verbose
journalctl --facility=authpriv   --disk-usage   --no-pager
```
Persistent journal (week 7):
```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\n' | sudo tee /etc/systemd/journald.conf.d/10-persistent.conf
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald && sudo journalctl --flush
```
Failed SSH logins: `sudo journalctl -u sshd | grep -E 'Failed|Invalid'` · `sudo lastb` · `sudo faillock`

### logger & rsyslog
```bash
logger -p local0.err -t mytag "message"       # facility.severity; default tag = username
```
Severities: emerg 0, alert 1, crit 2, err 3, warning 4, notice 5, info 6, debug 7. `facility.info` = info **and higher**; `facility.=info` = only info; `*.*`.
`/etc/rsyslog.d/10-x.conf`:
```
local0.*            /var/log/x.log
authpriv.info       @@ics0021-logs:601        # @@ = TCP, @ = UDP
```
```bash
sudo rsyslogd -N1 && sudo systemctl restart rsyslog
logger -p authpriv.err "test"; sudo tail /var/log/x.log
```
Remote shipping denied? check `sudo ausearch -m AVC -ts recent -c rsyslogd` and `semanage port -l | grep syslog`.

### logrotate (week 7)
`/etc/logrotate.d/firewalld`:
```
/var/log/firewalld/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    mail admin@example.com
    mailfirst
}
```
(`mailfirst` = mail the just-rotated log; default `maillast` mails the one about to expire. Don't use a bare `*` glob — it would re-rotate the `.gz` files.)
```bash
sudo mkdir -p /var/log/firewalld
sudo logrotate -d /etc/logrotate.d/firewalld     # dry-run/debug, shows syntax errors
sudo logrotate -f /etc/logrotate.d/firewalld     # force run
```
Other options: `weekly`, `size 10M`, `create 0640 root root`, `copytruncate`, `dateext`, `delaycompress`, `postrotate ... endscript`, `su root root`.

### Time / NTP (chrony)
`/etc/chrony.conf` — remove/comment broken `server`/`pool` lines (and check for weird lines like `port 0`, bogus `cmdport`, `local stratum`):
```
pool 0.pool.ntp.org iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
```
```bash
sudo systemctl enable --now chronyd && sudo systemctl restart chronyd
chronyc sources -v        # '^*' = currently synced source
chronyc tracking          # Leap status: Normal
timedatectl               # "System clock synchronized: yes", "NTP service: active"
sudo chronyc makestep     sudo timedatectl set-ntp true     timedatectl set-timezone Europe/Tallinn
```
Also check `/etc/sysconfig/chronyd` (OPTIONS) and `journalctl -u chronyd` if it won't start.

### Packages (week 11)
```bash
dnf search X; dnf info X; dnf install X; dnf remove X; dnf reinstall X; dnf provides /path/or/'lib.so.4()(64bit)'
dnf list installed | grep X; dnf repolist --all; ls /etc/yum.repos.d/
dnf history; dnf history list sl; dnf history info ID; sudo dnf history undo ID
sudo dnf install ./pkg.rpm          # resolves deps (rpm -i does NOT)
rpm -qa | grep X; rpm -qi X; rpm -ql X; rpm -qc X (configs); rpm -qf /usr/bin/figlet (owner)
rpm -V X  /  rpm -Va                # verify: S size 5 digest M mode U user G group T mtime, "missing"
rpm -qip f.rpm; rpm -qlp f.rpm; rpm -qp --requires f.rpm; rpm -qp --scripts f.rpm; rpm -K f.rpm
rpm2cpio f.rpm | cpio -idmv --no-absolute-filenames      # extract payload
readelf -d bin | grep NEEDED        # needed shared libs
```
- Damaged file → `rpm -qf FILE` → `rpm -V PKG` → `sudo dnf reinstall PKG` → re-verify.
- `rpm -i` dependency error → read the missing capability → `dnf provides 'libX.so.N()(64bit)'` → install it (or `dnf install ./file.rpm`).
- Undo someone's install → `dnf history list PKG` → `dnf history info ID` → `dnf history undo ID`.

#### Building a noarch RPM (week 11)
```bash
sudo dnf install -y rpm-build rpmdevtools systemd-rpm-macros
rpmdev-setuptree                        # ~/rpmbuild/{SOURCES,SPECS,RPMS,...}
cp script.sh x.conf x.service x.timer ~/rpmbuild/SOURCES/
```
`~/rpmbuild/SPECS/ics0021-permissions.spec`:
```spec
Name:           ics0021-permissions
Version:        1.0
Release:        1%{?dist}
Summary:        Apply file permissions from a config file
License:        MIT
BuildArch:      noarch
Source0:        ics0021-permissions.sh
Source1:        ics0021-permissions.conf
Source2:        ics0021-permissions.service
Source3:        ics0021-permissions.timer
BuildRequires:  systemd-rpm-macros
Requires:       bash, coreutils
%{?systemd_requires}

%description
Applies permissions listed in /etc/ics0021-permissions.conf.

%prep

%build

%install
install -D -m 0755 %{SOURCE0} %{buildroot}%{_libexecdir}/ics0021-permissions.sh
install -D -m 0644 %{SOURCE1} %{buildroot}%{_sysconfdir}/ics0021-permissions.conf
install -D -m 0644 %{SOURCE2} %{buildroot}%{_unitdir}/ics0021-permissions.service
install -D -m 0644 %{SOURCE3} %{buildroot}%{_unitdir}/ics0021-permissions.timer

%post
%systemd_post ics0021-permissions.timer

%preun
%systemd_preun ics0021-permissions.timer

%postun
%systemd_postun_with_restart ics0021-permissions.timer

%files
%{_libexecdir}/ics0021-permissions.sh
%config(noreplace) %{_sysconfdir}/ics0021-permissions.conf
%{_unitdir}/ics0021-permissions.service
%{_unitdir}/ics0021-permissions.timer

%changelog
* Mon Dec 14 2026 Name <email> - 1.0-1
- Initial package
```
```bash
rpmbuild -bb ~/rpmbuild/SPECS/ics0021-permissions.spec
ls ~/rpmbuild/RPMS/noarch/
rpm -qlp --dump ~/rpmbuild/RPMS/noarch/*.rpm ; rpm -qcp ...   # check paths, modes, config flag
```
Macros: `%{_libexecdir}`=/usr/libexec · `%{_sysconfdir}`=/etc · `%{_unitdir}`=/usr/lib/systemd/system · `%{_bindir}`=/usr/bin.

### Boot (week 14)
```bash
sudo grubby --info DEFAULT
sudo grubby --update-kernel ALL --args="ipv6.disable=1"      # --remove-args="..." to undo
sudo reboot
cat /proc/cmdline; cat /sys/module/ipv6/parameters/disable; ip -6 addr
```
Unpack initramfs for running kernel:
```bash
mkdir -p ~/ics0021/14/initramfs-unpacked && cd ~/ics0021/14/initramfs-unpacked
sudo lsinitrd --unpack /boot/initramfs-$(uname -r).img     # unpacks into current dir
sudo chown -R "$USER": .  ; ls usr
lsinitrd /boot/initramfs-$(uname -r).img | less            # just list
sudo dracut -f                                              # regenerate
```
Recovery (console only): GRUB `e` → append to `linux` line `systemd.unit=emergency.target` or `rd.break` → Ctrl+X. In rd.break: `mount -o remount,rw /sysroot; chroot /sysroot; ...; touch /.autorelabel; exit; exit`. Emergency target: `mount -o remount,rw /`.

### Quick health/monitoring
`df -h` · `df -i` · `du -sh /var/* | sort -h` · `du -xh / --max-depth=1 | sort -h` · `find / -xdev -size +100M` · `free -h` · `uptime` · `vmstat 1 5` · `top` · `w` · `dmesg -T | tail` · `journalctl -p err -b` · `systemctl --failed` · `lsblk`

---

## D. Networking and data transfer

### Inspect
```bash
ip -br a; ip a; ip r; ip r get 1.1.1.1; ip -6 addr; ip link
nmcli dev show; nmcli con show; nmcli con show "NAME"
ss -tulpn (listening + process)   ss -tan (all TCP)   ss -tlnp 'sport = :8080'
hostnamectl; sudo hostnamectl set-hostname x;  cat /etc/hosts /etc/resolv.conf
getent hosts name; dig name; host name; ping -c3 h; tracepath h; curl -v http://h:port/
echo "$SSH_CONNECTION"      # client_ip client_port server_ip server_port
```
nmcli (don't touch main interface!): `nmcli con mod NAME ipv4.addresses 10.0.0.5/24 ipv4.gateway 10.0.0.1 ipv4.dns 1.1.1.1 ipv4.method manual && nmcli con up NAME` · add secondary IP: `+ipv4.addresses`.
Wrong mask = wrong "connected" route → hosts thought to be on-link (or not) → traffic goes wrong way. Check with `ip r get`.

### netcat (RHEL `nc` = ncat)
```bash
nc -l 9000             # one connection          nc -lk 9000        # keep open, many connections
nc host 9000           # client                  nc -zv host 9000    # port check
ncat -lk 8080 --sh-exec "echo hello"             # replies to every connection
```

### SSH
```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host
chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys ~/.ssh/id_*; chmod 644 ~/.ssh/*.pub   # home not g/o-writable
ssh -v user@host        # debug
```
**Server hardening** — RHEL 9: first value wins, and `/etc/ssh/sshd_config.d/*.conf` is included at the top in name order. Name yours `00-hardening.conf` so it beats `50-redhat.conf` / `01-permitrootlogin.conf`:
```
PermitRootLogin no
PasswordAuthentication no        # only if key login is confirmed working!
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowUsers UNI_ID teacheruser    # careful: don't lock out teacher/grader accounts
```
```bash
sudo sshd -t && sudo systemctl reload sshd
sudo sshd -T | grep -iE 'passwordauth|permitroot|maxauth'   # effective config
```
Keep the old session open; test from a new terminal before closing. Don't change Port / ListenAddress.

**Client config** `~/.ssh/config` (mode 600):
```
Host course-vm
    HostName 192.168.42.X
    User UNI_ID
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    PreferredAuthentications publickey
    HostKeyAlgorithms ssh-ed25519
    ProxyJump gwuser@gateway.host

Host old-router
    HostName 192.0.2.10
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
    KexAlgorithms +diffie-hellman-group1-sha1
```
`ssh -Q key|kex|cipher` lists supported algorithms. `ssh -G host` prints effective client config.

**Forwarding**
| | Listener on | Example | Effect |
|---|---|---|---|
| `-L` | local | `ssh -L 8080:internal-web:80 server` | localhost:8080 → internal-web:80 via server |
| `-R` | remote | `ssh -R 8080:localhost:3000 server` | server:8080 → my localhost:3000 |
| `-D` | local | `ssh -D 1080 server` | SOCKS proxy on localhost:1080 |
Add `-N` (no shell), `-f` (background). Config equivalents: `LocalForward 8080 internal-web:80`, `RemoteForward`, `DynamicForward 1080`.

### Copy / transfer
```bash
scp -r dir user@host:/path/        scp host:/f .
rsync -av src/ dst/                # trailing slash on src = copy CONTENTS
rsync -av --progress f course-vm:/tmp/    rsync -av -e 'ssh -p 2222' ...   rsync -avz (compress)  --delete
time cp kaev.tar /tmp/             # benchmarking: time <cmd>
findmnt -T /path ; df -h /path ; stat -c %d /path     # which filesystem? mv within same fs = instant rename
```

### Archives (week 9)
```bash
unzip kaev.zip -d kaev            unzip -l kaev.zip
tar -cf kaev.tar kaev/            # create (uncompressed)
tar -czf kaev.tar.gz kaev/        # gzip   (-j bzip2 .tar.bz2, -J xz .tar.xz)
tar -tf kaev.tar | wc -l          # list   (compare: find kaev | wc -l)
tar -xf x.tar -C /dest            # extract into dir
tar -cf out.tar -C /parent dirname --exclude='*.tmp'
gzip -t kaev.tar.gz && echo OK    ls -l kaev.tar kaev.tar.gz (gz must be smaller)
```
⚠ Never create the archive **inside** the directory you're archiving (it tries to include itself). Create it in the parent.

### firewalld (week 10)
```bash
sudo firewall-cmd --state; --get-default-zone; --get-active-zones
sudo firewall-cmd --list-all [--zone=public]; --list-rich-rules; --list-forward-ports
sudo firewall-cmd --add-service=http;  --add-port=8080/tcp;  --remove-service=X
sudo firewall-cmd --add-service=ssh --timeout 15m          # auto-reverting (runtime only)
sudo firewall-cmd --runtime-to-permanent                     # save working runtime config
sudo firewall-cmd --permanent --add-...  &&  sudo firewall-cmd --reload
sudo firewall-cmd --get-services ; --info-service=http
```
**Rich rules** (`man 5 firewalld.richlanguage`) — lower `priority` number = evaluated first; negative priorities run before normal rules:
```bash
sudo firewall-cmd --permanent --add-rich-rule='rule priority="-10" family="ipv4" source address="192.168.42.166" port port="4242" protocol="tcp" drop'
sudo firewall-cmd --permanent --add-rich-rule='rule priority="0" family="ipv4" source address="192.168.42.0/24" port port="4242" protocol="tcp" reject'
sudo firewall-cmd --reload
# block ping from subnet, explicitly:
--add-rich-rule='rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject'
# allow service only from one host:
--add-rich-rule='rule family="ipv4" source address="10.0.0.5" service name="http" accept'
# log:  ... log prefix="X: " level="info" limit value="1/m" accept
```
drop = silent (client times out) · reject = immediate "connection refused / unreachable" (`reject type="tcp-reset"` optional).
Test from another host: `nc -zv -w3 VM_IP 4242` (refused vs timeout). Rules match by source, so you can't test them from the VM itself.

**Port forward 80 → 8080 on same host**
```bash
sudo firewall-cmd --permanent --add-forward-port=port=80:proto=tcp:toport=8080
sudo firewall-cmd --reload ; sudo firewall-cmd --list-forward-ports
```
Only affects **incoming** traffic. `curl localhost:80` from the VM itself is NOT redirected, so test from another machine. If it fails, also `--add-port=8080/tcp`.
Persistent listener on 8080: a systemd service (see C) with `ExecStart=/usr/bin/ncat -lk 8080 --sh-exec "echo hello"` or `python3 -m http.server 8080`. Check `ss -tlnp | grep 8080`, nothing on `:80`.

**Panic**: `--panic-on`, `--panic-off`, `--query-panic` (drops ALL traffic incl. your SSH).
**IP sets**: `--permanent --new-ipset=bad --type=hash:ip` → `--permanent --ipset=bad --add-entry=1.2.3.4` → `--permanent --add-rich-rule='rule source ipset="bad" drop'` (or `--zone=drop --add-source=ipset:bad`).

---

## E. Miscellaneous — SELinux, storage, services, containers

### SELinux (week 12)
```bash
getenforce; sestatus; cat /etc/selinux/config          # SELINUX=enforcing
ls -Z f; ps -eZ | grep x; id -Z; semanage port -l | grep http; semanage login -l; seinfo -r
```
**File contexts (persistent)**:
```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/web(/.*)?"
sudo restorecon -Rv /srv/web
matchpathcon /srv/web/index.html          # what policy says it should be
sudo semanage fcontext -l -C              # local customizations
sudo semanage fcontext -d "/srv/web(/.*)?"
sudo semanage fcontext -a -e /var/www /srv/web    # "label like /var/www"
sudo chcon -R -t httpd_sys_content_t /srv/web     # TEMPORARY (lost on restorecon)
```
`mv` keeps the old label → fix with restorecon. `cp` gets the destination's label (`cp --preserve=context` keeps it).
Common types: `httpd_sys_content_t` (web read), `httpd_sys_rw_content_t` (web write), `httpd_log_t`, `public_content_t`, `user_home_t`, `var_log_t`, `etc_t`.

**Ports**: `sudo semanage port -a -t http_port_t -p tcp 8081` (use `-m` if the port is already defined).
**Booleans**: `getsebool -a | grep httpd` · `sudo semanage boolean -l | grep X` · `sudo setsebool -P httpd_can_network_connect on` (needed for an nginx reverse proxy) · `httpd_enable_homedirs`, `httpd_can_network_connect_db`.

**Troubleshooting**
```bash
sudo ausearch -m AVC,USER_AVC -ts recent [-c comm]          # -ts today / boot
sudo ausearch -m AVC -ts recent --raw | audit2why
sudo sealert -a /var/log/audit/audit.log                    # readable advice (setroubleshoot)
sudo semodule -DB      # disable dontaudit (see hidden denials)   sudo semodule -B  # restore
```
**Custom module from denials (quick)**
```bash
sudo ausearch -m AVC,USER_AVC -ts recent -c myapp --raw | audit2allow -M myfix
cat myfix.te            # READ IT — make sure it only allows what's needed
sudo semodule -i myfix.pp ; semodule -l | grep myfix ; sudo semodule -r myfix (remove)
```
**Hand-written module referencing existing types** (week 12 homework style). First get the real type names from the supplied policy: `ls /usr/local/src/ics0021-week12/; grep -E 'type |port' *.te; cat *.fc`
```
module ics0021_week12_fix 1.0;

require {
    type APP_DOMAIN_t;          # replace with names from the base .te
    type CONF_t;
    type LOG_t;
    type STATE_t;
    type PORT_t;
    class file { getattr open read write append create };
    class dir { getattr search write add_name };
    class tcp_socket { name_bind listen accept };
}

allow APP_DOMAIN_t CONF_t:file { getattr open read };
allow APP_DOMAIN_t LOG_t:dir { getattr search write add_name };
allow APP_DOMAIN_t LOG_t:file { getattr open append create };
allow APP_DOMAIN_t STATE_t:dir { getattr search write add_name };
allow APP_DOMAIN_t STATE_t:file { getattr open read write create };
```
```bash
checkmodule -M -m -o fix.mod fix.te
semodule_package -o fix.pp -m fix.mod          # add -f fix.fc if you have file contexts
sudo semodule -i fix.pp
```
Loop: `restorecon -Rv` paths → `systemctl restart app` → exercise it (`echo "STATE" | nc 127.0.0.1 8123`) → `ausearch -ts recent` → add missing perms → rebuild → repeat until no AVCs. Must survive `restorecon` + restart. Don't make it permissive/unconfined.
With macros (`gen_require`, `files_type`, …): `make -f /usr/share/selinux/devel/Makefile name.pp` (pkg `selinux-policy-devel`).

**New file type so httpd can't read a file** (week 12 practice):
```
# secret.te
policy_module(week12_secret, 1.0)
type week12_secret_t;
files_type(week12_secret_t)
```
```bash
make -f /usr/share/selinux/devel/Makefile week12_secret.pp && sudo semodule -i week12_secret.pp
sudo semanage fcontext -a -t week12_secret_t /srv/week12-web/policy.txt && sudo restorecon -v /srv/week12-web/policy.txt
curl -o /dev/null -w '%{http_code}\n' http://127.0.0.1:18081/policy.txt   # 403
```
No allow rule needed: no rule = denied. Make sure httpd_t isn't permissive (`semanage permissive -l`).

### Storage (week 13)
```bash
lsblk -f; lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS; blkid; findmnt; cat /etc/fstab; swapon --show
```
**Partitions + LVM + swap on /dev/vdb** (NEVER vda):
```bash
sudo parted -s /dev/vdb mklabel gpt
sudo parted -s /dev/vdb mkpart data 1MiB 7GiB
sudo parted -s /dev/vdb set 1 lvm on
sudo parted -s /dev/vdb mkpart swap linux-swap 7GiB 9GiB
sudo parted /dev/vdb print ; sudo udevadm settle
sudo pvcreate /dev/vdb1
sudo vgcreate datavg /dev/vdb1
sudo lvcreate -n data -L 5G datavg            # or -l 100%FREE
sudo mkfs.ext4 /dev/datavg/data
sudo mkdir -p /mnt/ics0021-data
sudo mkswap /dev/vdb2
sudo blkid /dev/datavg/data /dev/vdb2         # UUIDs
```
`/etc/fstab`:
```
UUID=<lv-uuid>     /mnt/ics0021-data  ext4  defaults  0 2
UUID=<swap-uuid>   none               swap  defaults  0 0
```
```bash
sudo findmnt --verify && sudo systemctl daemon-reload
sudo mount -a && findmnt /mnt/ics0021-data
sudo swapon -a && swapon --show && free -h
```
`pvs vgs lvs` / `pvdisplay vgdisplay lvdisplay` to verify.
Resize: grow `sudo lvextend -r -L +1G /dev/datavg/data` (-r also grows fs). Shrink ext4 (umount first; XFS cannot shrink): `sudo umount /mnt/x; sudo lvreduce -r -L 1G /dev/datavg/data` (or manually `e2fsck -f` → `resize2fs DEV 1G` → `lvreduce -L 1G`, **fs before LV**).
Other: `mkfs.xfs`, `xfs_growfs /mnt`, `pvmove`, `vgextend vg /dev/vdc1`.
fstab options: `nofail,x-systemd.device-timeout=5s` for optional disks. Mount unit name: `systemd-escape --path --suffix=mount /mnt/x`.
**LUKS**: `sudo cryptsetup luksFormat /dev/vdb1` → `sudo cryptsetup open /dev/vdb1 secret` → `mkfs.ext4 /dev/mapper/secret` → `/etc/crypttab`: `secret UUID=<luks-uuid> none` → fstab `/dev/mapper/secret /mnt/s ext4 defaults 0 2`.

### Web server — nginx (week 15)
```bash
sudo dnf install -y nginx && sudo systemctl enable --now nginx
sudo firewall-cmd --permanent --add-service=http && sudo firewall-cmd --reload
```
`/etc/nginx/conf.d/site.conf` (RHEL's nginx.conf already has a default server on :80; either edit that block or remove its `default_server` and put yours):
```nginx
server {
    listen 80 default_server;
    server_name _;
    root /srv/site;
    index index.html;

    location = /secret.txt { return 403; }      # or: deny all;

    location /hedgedoc/ {
        proxy_pass http://127.0.0.1:3000/;      # trailing / strips the /hedgedoc/ prefix
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```
```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/site(/.*)?" && sudo restorecon -Rv /srv/site
sudo setsebool -P httpd_can_network_connect on      # for proxy_pass
sudo nginx -t && sudo systemctl reload nginx
curl -i http://127.0.0.1/ ; curl -i http://127.0.0.1/hedgedoc/
```
Logs: `/var/log/nginx/error.log`. Apache alternative: `/etc/httpd/conf.d/*.conf`, `httpd -t`, `<Directory "/srv/site"> Require all granted </Directory>`, `<Files "secret.txt"> Require all denied </Files>`.
HedgeDoc under a sub-path also wants env `CMD_DOMAIN=<host>`, `CMD_URL_PATH=hedgedoc`, `CMD_PROTOCOL_USESSL=false`.
"Port 3000 only reachable locally": publish as `127.0.0.1:3000:3000` and don't open 3000 in the firewall. Check `ss -tlnp | grep 3000` shows `127.0.0.1:3000`.

### Containers — podman
```bash
podman search nginx; podman pull docker.io/library/nginx:alpine; podman images
podman run -d --name web -p 127.0.0.1:8080:80 -v /srv/data:/usr/share/nginx/html:Z -e KEY=val IMAGE
podman ps -a; podman logs -f web; podman exec -it web sh; podman inspect web
podman stop web; podman rm web; podman rmi IMAGE; podman system prune -a [--volumes]
podman build -t myimg:1 -f Containerfile .
```
`Containerfile`:
```dockerfile
FROM docker.io/library/alpine:3.20
RUN apk add --no-cache python3
COPY app/ /app/
WORKDIR /app
EXPOSE 8000
CMD ["python3", "-m", "http.server", "8000"]
```
`:Z` on volumes = SELinux relabel (otherwise permission denied). Rootless can't bind ports < 1024.
**Persistent (quadlet)** — root: `/etc/containers/systemd/web.container`, rootless: `~/.config/containers/systemd/web.container`
```ini
[Container]
Image=docker.io/library/nginx:alpine
ContainerName=web
PublishPort=127.0.0.1:8080:80

[Service]
Restart=always

[Install]
WantedBy=multi-user.target default.target
```
```bash
sudo systemctl daemon-reload && sudo systemctl start web.service     # (--user for rootless)
loginctl enable-linger $USER          # rootless: keep running after logout
```
Older way: `podman generate systemd --new --files --name web`.

---

## Appendix — shell basics (weeks 1–2)
- `export a=1` → visible in child processes (`printenv | grep a`); `a=1 cmd` → only for that command.
- PS1 with time in `~/.bashrc`: `PS1='[\t \u@\h \W]\$ '`
- Vim: `i` insert · `Esc` · `:w` `:q!` `:wq` · `dd` `yy` `p` · `u` undo, `Ctrl+r` redo · `/text` `n` · `gg` `G` · `:%s/a/b/g` · `:set nu` · `vimtutor`. (`nano` exists too: Ctrl+O save, Ctrl+X exit.)
- Help: `man X`, `man -k word`, `X --help`, `info X`, `/usr/share/doc/X/`.
- tmux: `tmux new -s s` · detach `Ctrl+b d` · `tmux a -t s` · split `Ctrl+b %` / `Ctrl+b "` · move `Ctrl+b arrow`.
