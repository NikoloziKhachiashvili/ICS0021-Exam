# C — System maintenance and monitoring (in depth)

Weeks 6, 7, 11, 14: processes and signals, systemd, journald, rsyslog, logrotate, NTP, packages, boot.

[[_TOC_]]

---

## 0. How C tasks usually look

"Service X is broken, fix it", "make logs persistent / rotate / ship them", "something is running/writing — find it and stop it", "fix the time sync", "a package is broken / dependency missing / undo an install", "change a kernel argument".
Most of them are **troubleshooting**: read the error first, then fix exactly that.

---

## 1. Processes and signals

```bash
ps aux                                   # all processes, BSD style
ps -ef --forest                          # with parent/child tree
ps -eo pid,ppid,user,ni,stat,%cpu,%mem,rss,etime,cmd --sort=-%cpu | head
ps -o pid,ppid,ni,stat,unit,cmd -p PID   # 'unit' column = which systemd unit owns it
pgrep -a name; pgrep -u alice; pstree -p; top; htop
```
**STAT:** `R` running · `S` sleeping (interruptible, waiting for event) · `D` uninterruptible sleep (I/O) · `T` stopped (SIGSTOP/Ctrl+Z) · `Z` zombie (dead, parent hasn't reaped) · `I` idle kernel thread. Extra: `s` session leader, `+` foreground group, `<` high priority, `N` low priority, `l` multi-threaded.

**Signals**
| Signal | No | Meaning |
|---|---|---|
| SIGHUP | 1 | hang-up; daemons often reload config |
| SIGINT | 2 | Ctrl+C |
| SIGKILL | 9 | kill now, can't be caught (last resort) |
| SIGTERM | 15 | polite stop (default of `kill`) |
| SIGSTOP | 19 | pause, can't be caught (Ctrl+Z sends SIGTSTP) |
| SIGCONT | 18 | resume |
```bash
kill PID; kill -TERM PID; kill -9 PID; kill -STOP PID; kill -CONT PID; kill -HUP PID; kill -l
pkill -u alice sleep; pkill -f 'python3 -m http.server'; killall sleep
```
**Jobs:** `cmd &` background · `Ctrl+Z` stop · `jobs` · `bg %1` · `fg %1` · `kill %1` · `nohup cmd &` / `disown` / tmux to survive logout.
**Priority:** nice −20 (highest) … 19 (lowest), default 0. `nice -n 10 cmd` · `renice -n 15 -p PID` · users can only raise niceness (lower priority); root can lower it.

### Inspecting one process (week 6)
```bash
PID=$(systemctl show -p MainPID --value X.service)
cat /proc/$PID/status          # Name, State, PPid, Uid, VmRSS (memory), Threads
sudo ls -l /proc/$PID/fd       # open files: 0 stdin, 1 stdout, 2 stderr, sockets, log files
sudo readlink /proc/$PID/cwd   # current working directory
sudo readlink /proc/$PID/exe   # the ELF binary actually running
tr '\0' ' ' < /proc/$PID/cmdline; echo
sudo cat /proc/$PID/io         # rchar/wchar = bytes via read/write syscalls; read_bytes/write_bytes = real disk I/O
cat /proc/$PID/limits; cat /proc/$PID/cgroup
sudo lsof -p $PID; sudo ss -tlnp | grep "pid=$PID"
ps -o %cpu,%mem,rss -p $PID; sleep 10; ps -o %cpu,%mem,rss -p $PID     # two samples
```

### "Something is writing to file X / listening on port Y — find it"
```bash
sudo lsof /path/to/file          # or: sudo fuser -v /path/to/file
sudo ss -tlnp 'sport = :8080'    # or: sudo lsof -i :8080
systemctl status PID             # shows the unit that owns the PID
ps -o unit= -p PID
sudo grep -rl 'pathname' /etc/systemd/system /usr/lib/systemd/system   # unit files mentioning it
```
Stop **permanently, even manually**: `sudo systemctl mask --now UNIT` (mask refuses if the unit file itself lives in `/etc/systemd/system`; then move that file aside first).
Stop at boot only: `disable --now`. Stop now only: `stop`.

---

## 2. systemd services

### Unit anatomy
```ini
# /etc/systemd/system/myapp.service     (your units; /usr/lib/systemd/system = package units)
[Unit]
Description=My application
After=network-online.target           # ordering only
Wants=network-online.target           # weak dependency
# Requires=postgresql.service         # strong dependency

[Service]
Type=simple                           # simple (default), exec, oneshot (runs and exits), forking (daemonises), notify
ExecStart=/usr/local/bin/myapp --port 8080      # absolute path; no shell features unless /bin/bash -c '...'
ExecStartPre=/usr/bin/mkdir -p /var/log/myapp
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
Environment=MODE=prod
EnvironmentFile=-/etc/sysconfig/myapp           # '-' = OK if missing
Restart=on-failure                    # always / on-failure / no
RestartSec=5

[Install]
WantedBy=multi-user.target            # what "enable" hooks it into
```
```bash
sudo systemctl daemon-reload              # after creating/editing ANY unit file
sudo systemctl enable --now myapp         # start now + at boot
systemctl status myapp; systemctl is-active myapp; systemctl is-enabled myapp
sudo systemctl edit myapp                 # drop-in override in /etc/systemd/system/myapp.service.d/override.conf
sudo systemctl edit --full myapp          # edit a full copy
systemctl cat myapp                       # what systemd actually uses (unit + drop-ins)
systemctl show -p ExecStart,User,MainPID myapp
systemctl list-units --type=service --state=failed;  systemctl --failed
systemctl list-unit-files | grep enabled
sudo systemctl reset-failed myapp         # clear "start request repeated too quickly"
sudo systemd-analyze verify /etc/systemd/system/myapp.service
```
In a drop-in, to **replace** `ExecStart` you must clear it first:
```ini
[Service]
ExecStart=
ExecStart=/usr/local/bin/myapp --new-flag
```

### Troubleshooting a broken service — procedure
1. `systemctl status X` → read `Active:` and the `code=exited, status=...` line + last log lines.
2. `journalctl -xeu X` (or `-u X -n 50 --no-pager`).
3. `systemctl cat X` → read `ExecStart`, `User`, `WorkingDirectory`, `EnvironmentFile`.
4. Match the error:

| Error / status | Usual cause | Fix |
|---|---|---|
| `203/EXEC` | ExecStart path wrong/typo, file not executable, no shebang, wrong arch | fix path, `chmod +x`, add `#!/bin/bash` |
| `217/USER` | `User=` doesn't exist | create user or fix name |
| `200/CHDIR` | WorkingDirectory missing | create it |
| `status=1/FAILURE` | the program itself failed | read its log line (missing dir/file/config error) |
| `Address already in use` | port taken | `ss -tlnp`, stop the other thing or change port |
| `Permission denied` with correct modes | SELinux (on RHEL) | `ausearch -m AVC -ts recent` |
| config syntax error | typo | the daemon's own checker: `nginx -t`, `sshd -t`, `httpd -t`, `rsyslogd -N1`, `visudo -c` |
| `start request repeated too quickly` | crash loop | fix cause, `reset-failed` |
| unit file changes ignored | forgot reload | `daemon-reload` |
5. Fix → `daemon-reload` (if unit changed) → `restart` → `status` → check the service's actual effect (log written, port open, curl).
6. **Enable** it if it must survive a reboot.

Several bugs at once are common (e.g. typo in ExecStart + script not executable + missing log dir). After each fix, restart and read the new error.

### Targets and boot
`systemctl get-default` · `sudo systemctl set-default multi-user.target` · `sudo systemctl isolate rescue.target` · `systemctl list-dependencies multi-user.target`.

---

## 3. Logging

### journald
```bash
journalctl -u sshd                      # one unit       -f follow     -n 50 last 50     --no-pager
journalctl -b; journalctl -b -1; journalctl --list-boots
journalctl --since "2026-12-15 09:00" --until "1 hour ago"; journalctl --since today
journalctl -p err                       # priority err and above (emerg..err)
journalctl -t TAG; journalctl _COMM=sshd; journalctl _PID=1234; journalctl _UID=1000
journalctl -k                           # kernel
journalctl --facility=authpriv          # (older: SYSLOG_FACILITY=10)
journalctl -o cat / -o verbose / -o json-pretty
journalctl --disk-usage; sudo journalctl --vacuum-time=7d
```
**Persistent journal**
```bash
systemd-analyze cat-config systemd/journald.conf | grep -n Storage    # see EVERY Storage= line, last wins
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\n' | sudo tee /etc/systemd/journald.conf.d/90-persistent.conf
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald && sudo journalctl --flush
journalctl --list-boots      # after a reboot: more than one boot listed
```
Drop-ins are read **in name order, the last setting wins**: a planted `50-x.conf` with `Storage=volatile` beats your `10-persistent.conf`. `Storage=auto` (default) is persistent only if `/var/log/journal` exists.

### logger and rsyslog
Facilities: `kern user mail daemon auth authpriv syslog cron local0`…`local7`. Severities (high→low): `emerg alert crit err warning notice info debug`.
```bash
logger "hello"; logger -t myapp -p local0.err "something broke"
```
Rules in `/etc/rsyslog.d/NAME.conf` (`selector  action`):
```
local0.*                 /var/log/myapp.log         # everything from local0
authpriv.info            /var/log/auth-info.log     # info AND higher
mail.=err                /var/log/mail-err.log      # exactly err
*.crit;authpriv.none     /var/log/critical.log
authpriv.info            @@logserver:601            # @@ TCP, @ UDP (remote shipping)
local0.*                 stop                        # don't process further
```
```bash
sudo rsyslogd -N1 && sudo systemctl restart rsyslog
logger -p local0.info test && sudo tail -n 3 /var/log/myapp.log
```
Remote shipping not arriving? `ss -tnp | grep 601` (connection?), `journalctl -u rsyslog`, SELinux port label (`semanage port -l | grep syslog`), firewall on the receiver.

### logrotate
```
/var/log/myapp/*.log {
    daily                 # or weekly / monthly / size 10M
    rotate 7              # keep 7 old logs
    compress              # gzip old logs
    delaycompress         # ...but leave the most recent rotated one uncompressed
    missingok             # no error if the log is missing
    notifempty            # don't rotate empty logs
    create 0640 root root # recreate the log with this mode/owner
    dateext               # name rotated files by date
    copytruncate          # for apps that keep the file open and can't reopen
    mail admin@example.com
    mailfirst             # mail the just-rotated log (default maillast = the one being deleted)
    sharedscripts
    postrotate
        systemctl reload myapp >/dev/null 2>&1 || true
    endscript
}
```
```bash
sudo logrotate -d /etc/logrotate.d/myapp       # dry run: syntax + what it would do
sudo logrotate -f /etc/logrotate.d/myapp       # force a rotation now
sudo logrotate -v ...                          # verbose real run
cat /var/lib/logrotate/logrotate.status        # last rotation times
```
Traps: glob `*` (not `*.log`) also matches the `.gz` files; directory must not be group/world-writable (or add `su root root`); every `{` needs its `}`.

---

## 4. Time and NTP (chrony)

```bash
timedatectl                        # time, zone, "System clock synchronized", "NTP service"
sudo timedatectl set-timezone Europe/Tallinn; timedatectl list-timezones | grep Tallinn
sudo timedatectl set-ntp true
```
`/etc/chrony.conf`:
```
pool 0.pool.ntp.org iburst          # or: server ntp.example.com iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
```
```bash
sudo systemctl enable --now chronyd; sudo systemctl restart chronyd
chronyc sources -v        # ^* = selected source, ^+ = acceptable, ^? = unreachable
chronyc tracking          # Leap status : Normal
sudo chronyc makestep     # jump the clock now
```
"Damaged" config: look for bogus `server` names, `port 0`, `local stratum`, commented-out pools, wrong `OPTIONS` in `/etc/sysconfig/chronyd`, the service disabled/masked. UDP 123 outbound must be allowed.

---

## 5. Packages (week 11)

```bash
dnf search X; dnf info X; dnf list installed | grep X; dnf provides /usr/bin/figlet
sudo dnf install X; sudo dnf remove X; sudo dnf reinstall X; sudo dnf update X
sudo dnf install ./local.rpm               # local file, resolves dependencies
dnf repolist --all; dnf repoinfo X
sudo dnf config-manager --set-enabled crb  /  --set-disabled X  /  --add-repo URL
dnf history; dnf history list X; dnf history info ID; sudo dnf history undo ID
sudo dnf clean all; dnf makecache
```
Repo file `/etc/yum.repos.d/myrepo.repo`:
```
[myrepo]
name=My repo
baseurl=http://repo.example.com/el9/x86_64/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-myrepo
```
rpm (low level):
```bash
rpm -qa | grep X; rpm -qi X; rpm -ql X; rpm -qc X; rpm -qd X
rpm -qf /path/file            # which package owns this file
rpm -V X  /  sudo rpm -Va     # verify: S size, 5 digest, M mode, U user, G group, T mtime, c = config file, "missing"
rpm -qip f.rpm; rpm -qlp f.rpm; rpm -qp --requires f.rpm; rpm -qp --scripts f.rpm; rpm -K f.rpm
sudo rpm -ivh f.rpm; sudo rpm -Uvh f.rpm; sudo rpm -e X
rpm2cpio f.rpm | cpio -idmv --no-absolute-filenames
```
| Problem | Steps |
|---|---|
| a command is broken / a file corrupted | `rpm -qf FILE` → `rpm -V PKG` → `sudo dnf reinstall PKG` → `rpm -V PKG` clean |
| `rpm -i` says "X is needed" | `dnf provides 'X'` → install that, or just `sudo dnf install ./file.rpm` |
| undo someone's install | `dnf history list PKG` → `dnf history info ID` → `sudo dnf history undo ID` |
| package not found | wrong/disabled repo: `dnf repolist --all`, enable it |

RPM building is in the main notes (spec template, `rpmbuild -bb`).

---

## 6. Boot (week 14)

```bash
sudo grubby --info DEFAULT                         # current kernel + args
sudo grubby --update-kernel ALL --args="ipv6.disable=1"
sudo grubby --update-kernel ALL --remove-args="ipv6.disable=1"
cat /proc/cmdline                                  # args of the CURRENT boot (after reboot)
lsinitrd /boot/initramfs-$(uname -r).img | head    # list
mkdir -p dir && cd dir && sudo lsinitrd --unpack /boot/initramfs-$(uname -r).img
sudo dracut -f                                     # rebuild initramfs
systemctl get-default; sudo systemctl set-default multi-user.target
```
Rescue (console only): GRUB `e` → end of `linux` line: `systemd.unit=emergency.target` / `rescue.target` / `rd.break` → Ctrl+X.
Root password reset: `rd.break` → `mount -o remount,rw /sysroot` → `chroot /sysroot` → `passwd root` → `touch /.autorelabel` → `exit` → `exit`.
Never reboot with untested fstab / grubby args / sshd config on the exam: there's no VM reset.

---

## 7. Monitoring quick reference

| Question | Command |
|---|---|
| disk full? | `df -h`, `df -i` (inodes) |
| what fills it? | `sudo du -xh /var --max-depth=1 \| sort -h`, `sudo find / -xdev -size +100M -exec ls -lh {} \;` |
| deleted but still open files | `sudo lsof +L1` |
| memory | `free -h`, `vmstat 1 5` |
| load / CPU hogs | `uptime`, `top` (press `P`/`M`), `ps --sort=-%cpu` |
| who's logged in | `w`, `who`, `last` |
| recent errors | `journalctl -p err -b`, `dmesg -T \| tail` |
| failed units | `systemctl --failed` |
| open ports | `ss -tulpn` |

---

## 8. Traps checklist
- Edited a unit? `daemon-reload`. Must survive reboot? `enable`.
- `stop` ≠ `disable` ≠ `mask`.
- Fix one bug → restart → read the **next** error.
- journald/sshd/sudoers drop-ins: file order matters (journald: last wins; sshd: first wins).
- logrotate: `-d` first, braces balanced, `*.log` not `*`.
- Don't kill a process the task says must keep running (e.g. "do not stop the service while investigating").
- `rpm -V` before and after a repair.

Man pages: `systemd.service(5)`, `systemd.unit(5)`, `systemd.exec(5)`, `journalctl(1)`, `journald.conf(5)`, `rsyslog.conf(5)`, `logrotate(8)`, `chrony.conf(5)`, `dnf(8)`, `rpm(8)`, `grubby(8)`, `proc(5)`, `signal(7)`.
