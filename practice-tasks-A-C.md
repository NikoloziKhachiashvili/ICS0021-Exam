# Practice tasks: A and C (exam style)

Exam-style tasks for the A and C topics the mock didn't cover. Each task: a **setup** to run first (plants the scenario), the **task** (pass/fail: every point must hold), and a hidden **answer**. Click to open it only after you've tried.
Works on the AlmaLinux WSL unless a task says otherwise. Replace `nikolo` with your user if different.

[[_TOC_]]

---

# A — Users and access control

## A1. Lost files (find)

**Setup**
```bash
sudo mkdir -p /opt/audit/{logs,cache,skip}
sudo truncate -s 1M /opt/audit/logs/exactly.bin; sudo truncate -s 3M /opt/audit/logs/big.bin
sudo truncate -s 900K /opt/audit/logs/small.bin; sudo truncate -s 5M /opt/audit/skip/ignored.bin
sudo touch /opt/audit/noread.txt && sudo chmod 044 /opt/audit/noread.txt
sudo touch /opt/audit/orphan.cfg && sudo chown :4242 /opt/audit/orphan.cfg
sudo touch /opt/audit/cache/123-nikolo.dumps /opt/audit/cache/12-nikolo.dumps /opt/audit/cache/456-other.dumps
sudo touch /opt/audit/tool && sudo chmod 4755 /opt/audit/tool
```
**Task**
Write to `~/found.txt` exactly these absolute paths, one per line, no other lines:
1. every regular file under `/opt/audit` of **at least 1 MiB**, excluding anything under `/opt/audit/skip`;
2. the file under `/opt/audit` whose numeric group has no group name;
3. the file under `/opt/audit` its owner cannot read;
4. the file under `/opt/audit` whose name starts with three digits, contains `nikolo` and has a five-letter extension;
5. the setuid file under `/opt/audit`.

Save the `find` commands you used, one per line in the same order, to `~/found.sh`.

<details><summary>Answer</summary>

```bash
find /opt/audit -path /opt/audit/skip -prune -o -type f -size +1048575c -print > ~/found.txt
find /opt/audit -nogroup >> ~/found.txt
find /opt/audit -type f ! -perm -u=r >> ~/found.txt
find /opt/audit -regextype posix-extended -regex '.*/[0-9]{3}[^/]*nikolo[^/]*\.[A-Za-z]{5}' >> ~/found.txt
find /opt/audit -type f -perm -4000 >> ~/found.txt
cat -A ~/found.txt      # check: 6 lines (exactly.bin, big.bin, orphan.cfg, noread.txt, 123-nikolo.dumps, tool)
```
- `-size +1M` would miss `exactly.bin`: find rounds sizes up to whole MiB, so use bytes (`c`).
- `-prune` needs an explicit `-print`.
- `-regex` matches the whole path, hence `.*/`.
- `-perm -4000` = "has the setuid bit" (the `-` means "at least these bits").
</details>

---

## A2. Shared folder for operators (umask + setgid)

**Setup:** none.

**Task**
1. Create group `operators` and user `operator1` (home directory) with `operators` as a supplementary group.
2. Create `/srv/opsdrop` owned by `root`, group `operators`, so that operators can create files there, others have no access, and every new file inside automatically belongs to group `operators`.
3. `operator1`'s default umask must be `007` in every new login shell.
4. A file that `operator1` creates in `/srv/opsdrop` from a fresh login shell must end up with mode `660` and group `operators`.

<details><summary>Answer</summary>

```bash
sudo groupadd operators
sudo useradd -m -G operators operator1
sudo mkdir /srv/opsdrop
sudo chown root:operators /srv/opsdrop
sudo chmod 2770 /srv/opsdrop
echo 'umask 007' | sudo tee -a /home/operator1/.bashrc
# verify
sudo -iu operator1 bash -c 'umask; touch /srv/opsdrop/test.txt'
ls -l /srv/opsdrop/test.txt          # -rw-rw---- operator1 operators
```
- umask 007 removes "other" bits: 666 → 660 for files.
- setgid (the `2` in 2770) is what makes the group `operators`.
- Always test in a **fresh login shell** (`sudo -iu`). The old shell keeps the old umask.
</details>

---

## A3. Who is this? (account investigation)

**Setup**
```bash
sudo useradd -o -u 0 -g 0 -M -d /dev/shm/.cache -s /bin/bash -c "backup" sysbackup
sudo useradd -m -s /bin/bash maria
```
**Task**
A suspicious account was planted. Before changing anything, write to `~/investigation.md`:
- the account name, UID and home directory;
- at least one finding explaining why it's suspicious, with the command and its relevant output.

Then remove the account. `maria` and `root` must stay untouched. Add to the report how you verified it's gone.

<details><summary>Answer</summary>

```bash
awk -F: '$3==0 {print $1}' /etc/passwd        # root, sysbackup → second UID 0 = hidden root account
getent passwd sysbackup                         # sysbackup:x:0:0:backup:/dev/shm/.cache:/bin/bash
```
Report:
```
Account name: sysbackup
UID: 0
Home directory: /dev/shm/.cache
Finding: a second account with UID 0 has full root rights under another name; its home is in RAM-backed /dev/shm (leaves no trace on disk) and doesn't exist.
Command: awk -F: '$3==0 {print $1}' /etc/passwd
Output: root
        sysbackup
```
```bash
sudo userdel -f sysbackup                       # -f: UID 0 is "in use" by root's processes
getent passwd sysbackup || echo "sysbackup gone"
id root; id maria                               # still fine
```
Other red flags to check on the exam: system UID (<1000) with a login shell, empty password field in `/etc/shadow`, member of `wheel`, `authorized_keys` present, recent creation in `journalctl _COMM=useradd`.
</details>

---

## A4. Password policy for a contractor

**Setup**
```bash
sudo useradd -m tester && echo 'tester:Passw0rd!' | sudo chpasswd
```
**Task**
1. `tester` must change their password at least every **60 days**, can't change it more than once per day, and gets a **10-day** warning.
2. The `tester` account expires on **2027-12-31**.
3. `tester` must set a new password at the next login.
4. Every user created **from now on** must get a 90-day maximum password age by default.

<details><summary>Answer</summary>

```bash
sudo chage -M 60 -m 1 -W 10 tester
sudo chage -E 2027-12-31 tester
sudo chage -d 0 tester
sudo sed -i 's/^PASS_MAX_DAYS.*/PASS_MAX_DAYS   90/' /etc/login.defs
sudo chage -l tester                       # verify every line
grep ^PASS_MAX_DAYS /etc/login.defs
```
- `chage -d 0` sets "last change" to 1970, which forces a change.
- `login.defs` only affects users created **after** the change.
</details>

---

## A5. Project folder with inherited rights (default ACLs)

**Setup**
```bash
sudo groupadd -f devs; sudo useradd -m -G devs dev1 2>/dev/null; sudo useradd -m auditor 2>/dev/null
sudo mkdir -p /srv/project && sudo touch /srv/project/existing.txt
```
**Task**
1. `/srv/project` is owned by `root:devs`, mode `2770`.
2. `auditor` (not in devs) can list `/srv/project` and read every file in it, **including files created in the future**, but can't modify or create anything.
3. `existing.txt` must also be readable by `auditor`.

<details><summary>Answer</summary>

```bash
sudo chown -R root:devs /srv/project && sudo chmod 2770 /srv/project
sudo setfacl -m u:auditor:rx /srv/project               # enter + list the dir
sudo setfacl -d -m u:auditor:r /srv/project             # DEFAULT ACL → new files get u:auditor:r
sudo setfacl -m u:auditor:r /srv/project/existing.txt   # existing files aren't covered by the default ACL
# verify
sudo -u dev1 touch /srv/project/new.txt
getfacl /srv/project/new.txt                             # user:auditor:r--
sudo -u auditor cat /srv/project/new.txt /srv/project/existing.txt
sudo -u auditor touch /srv/project/x.txt                 # Permission denied ✓
```
For many existing files at once: `sudo setfacl -R -m u:auditor:rX /srv/project`.
</details>

---

## A6. Tighten logins (PAM)

**Setup:** none. On WSL you can make the changes, but lockout testing needs a real login, so verify on config level.

**Task**
1. Accounts are locked after **3** failed login attempts, for **10 minutes**.
2. New passwords must be at least **12** characters and contain at least one digit.
3. Only members of `wheel` may use `su`.

<details><summary>Answer</summary>

```bash
sudo authselect current
sudo authselect enable-feature with-faillock
sudo vi /etc/security/faillock.conf          # deny = 3      unlock_time = 600
sudo vi /etc/security/pwquality.conf         # minlen = 12   dcredit = -1
sudo vi /etc/pam.d/su                         # uncomment:  auth  required  pam_wheel.so use_uid
grep -E '^(deny|unlock_time)' /etc/security/faillock.conf
grep -E '^(minlen|dcredit)' /etc/security/pwquality.conf
grep pam_wheel /etc/pam.d/su
```
- `dcredit = -1` means "at least 1 digit" (negative = minimum required).
- Check lockouts with `faillock --user X`; reset with `sudo faillock --user X --reset`.
- Don't hand-edit `system-auth`/`password-auth`; authselect owns them.
</details>

---

## A7. Delegated admin rights (sudo)

**Setup**
```bash
sudo groupadd -f helpdesk; sudo useradd -m -G helpdesk hd1 2>/dev/null; sudo useradd -m webdev 2>/dev/null
```
**Task**
1. Members of `helpdesk` may run `/usr/bin/systemctl restart sshd` and `/usr/bin/journalctl` (any arguments) as root **without a password**, and nothing else.
2. `webdev` may run any command **as user `nobody`** (not as root), with a password.

<details><summary>Answer</summary>

`sudo visudo -f /etc/sudoers.d/delegation`:
```
%helpdesk  ALL=(root)    NOPASSWD: /usr/bin/systemctl restart sshd, /usr/bin/journalctl
webdev     ALL=(nobody)  ALL
```
```bash
sudo chmod 440 /etc/sudoers.d/delegation && sudo visudo -c
sudo -l -U hd1; sudo -l -U webdev
sudo -l -U hd1 /usr/bin/journalctl -u sshd; echo $?        # 0 = allowed
sudo -l -U webdev /usr/bin/id; echo $?                      # 1: not as root
sudo -l -U webdev -u nobody /usr/bin/id; echo $?            # 0
```
`%name` = a group. `/usr/bin/journalctl` with no arguments listed = any arguments allowed.
</details>

---

# C — System maintenance and monitoring

## C1. Misbehaving processes

**Setup**
```bash
sudo -u nobody nohup sleep 9000 >/dev/null 2>&1 &
sleep 8000 &
```
**Task**
1. Find the `sleep 9000` process owned by `nobody`, write its PID to `~/pid.txt`, and **pause** it (not kill it): its state must be "stopped".
2. Start `sleep 7h` in the background with nice value **10**, then change it to **15**. Leave it running.
3. Terminate the `sleep 8000` process politely (SIGTERM).

<details><summary>Answer</summary>

```bash
pgrep -u nobody -f 'sleep 9000' | tee ~/pid.txt
sudo kill -STOP $(cat ~/pid.txt)
ps -o pid,user,stat,cmd -p $(cat ~/pid.txt)     # STAT T = stopped
nice -n 10 sleep 7h &
renice -n 15 -p $!
ps -o pid,ni,cmd -p $!                           # NI 15
pkill -TERM -f 'sleep 8000'                      # or: kill $(pgrep -f 'sleep 8000')
pgrep -f 'sleep 8000' || echo gone
```
`sudo` is needed for the STOP because the process belongs to `nobody`. `SIGCONT` resumes it.
</details>

---

## C2. Process report

**Setup**
```bash
sudo tee /etc/systemd/system/lab.service >/dev/null <<'EOF'
[Service]
WorkingDirectory=/var/tmp
ExecStart=/bin/bash -c 'exec 3>>/var/tmp/lab.log; while :; do date >&3; sleep 5; done'
EOF
sudo systemctl daemon-reload && sudo systemctl start lab
```
**Task**
Without stopping or restarting `lab.service`, write to `~/process-report.md` short answers (each with the command and relevant output):
1. the process state and what it means;
2. two of its file descriptors and what they're for;
3. memory use (RSS) in two samples 10 s apart: stable or not?;
4. one I/O statistic and what it means;
5. its current working directory;
6. the path of the ELF executable it runs.

<details><summary>Answer</summary>

```bash
P=$(systemctl show -p MainPID --value lab.service)
grep State /proc/$P/status                       # S (sleeping): waiting (inside `sleep`) for an event
sudo ls -l /proc/$P/fd                           # 0 -> /dev/null (stdin), 3 -> /var/tmp/lab.log (log it appends to), 1/2 -> socket (journal)
ps -o rss= -p $P; sleep 10; ps -o rss= -p $P     # same value → stable
sudo cat /proc/$P/io                             # wchar = bytes passed to write() calls; grows ~30 bytes every 5 s
sudo readlink /proc/$P/cwd                       # /var/tmp
sudo readlink /proc/$P/exe                       # /usr/bin/bash: the loop is run BY bash, the ELF is bash
```
Cleanup: `sudo systemctl stop lab; sudo rm /etc/systemd/system/lab.service; sudo systemctl daemon-reload`
</details>

---

## C3. Disk-space reporter (service + timer)

**Setup:** none.

**Task**
1. Create `/usr/local/bin/diskreport.sh` that appends one line `<ISO date> <use% of />` to `/var/log/diskreport.log`.
2. Create `diskreport.service` that runs it once (oneshot).
3. Create `diskreport.timer` that runs the service **every 5 minutes**, active now and after every boot.

<details><summary>Answer</summary>

```bash
sudo tee /usr/local/bin/diskreport.sh >/dev/null <<'EOF'
#!/bin/bash
echo "$(date -Is) $(df --output=pcent / | tail -1 | tr -d ' ')" >> /var/log/diskreport.log
EOF
sudo chmod 755 /usr/local/bin/diskreport.sh

sudo tee /etc/systemd/system/diskreport.service >/dev/null <<'EOF'
[Unit]
Description=Disk usage report

[Service]
Type=oneshot
ExecStart=/usr/local/bin/diskreport.sh
EOF

sudo tee /etc/systemd/system/diskreport.timer >/dev/null <<'EOF'
[Unit]
Description=Disk usage report every 5 minutes

[Timer]
OnCalendar=*:0/5
AccuracySec=1s
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now diskreport.timer
systemctl list-timers | grep diskreport
sudo systemctl start diskreport.service && tail -1 /var/log/diskreport.log    # test it right away
```
Enable the **timer**, not the service. `systemd-analyze calendar '*:0/5'` shows when it fires next.
</details>

---

## C4. Application logging

**Setup**
```bash
sudo dnf install -y rsyslog && sudo systemctl enable --now rsyslog
```
**Task**
1. All messages of facility `local3` must go to `/var/log/billing.log`.
2. Only messages of facility `local3` with severity **err or higher** must *also* go to `/var/log/billing-errors.log`.
3. Generate one `info` and one `err` message on `local3` with tag `billing`, and prove the routing works.
4. Find all journal messages with tag `billing` from the last 10 minutes.

<details><summary>Answer</summary>

`/etc/rsyslog.d/20-billing.conf`:
```
local3.*      /var/log/billing.log
local3.err    /var/log/billing-errors.log
```
```bash
sudo rsyslogd -N1 && sudo systemctl restart rsyslog
logger -p local3.info -t billing "invoice created"
logger -p local3.err  -t billing "payment failed"
sudo tail -n 2 /var/log/billing.log           # both
sudo tail -n 2 /var/log/billing-errors.log    # only "payment failed"
journalctl -t billing --since "10 min ago"
```
`local3.err` = err **and higher** (crit, alert, emerg). Use `local3.=err` for exactly err.
</details>

---

## C5. Time is wrong (chrony)

**Setup**
```bash
sudo dnf install -y chrony
sudo cp -a /etc/chrony.conf /etc/chrony.conf.orig
sudo sed -i 's/^pool/#pool/; s/^server/#server/' /etc/chrony.conf
echo 'server time.invalid iburst' | sudo tee -a /etc/chrony.conf
sudo systemctl disable --now chronyd
```
**Task**
`chronyd` must use the `0.pool.ntp.org` pool, run, start at boot, and have a selected time source. Remove the broken source.

<details><summary>Answer</summary>

```bash
sudo vi /etc/chrony.conf          # delete "server time.invalid iburst", add: pool 0.pool.ntp.org iburst
grep -E '^(pool|server)' /etc/chrony.conf
sudo systemctl enable --now chronyd
sudo systemctl restart chronyd
chronyc sources -v                # a line starting with ^* = selected source
chronyc tracking; timedatectl     # Leap status: Normal / System clock synchronized: yes
```
On WSL, Windows controls the clock, so the sync state may look odd; the config and service state are what you're practising.
</details>

---

## C6. Package trouble

**Setup**
```bash
sudo dnf install -y tree dnf-plugins-core
echo garbage | sudo tee /usr/bin/tree >/dev/null
sudo dnf install -y sl 2>/dev/null || true          # (EPEL) someone installed this
```
**Task**
1. The `tree` command is broken. Identify the package that owns it, prove it's damaged, and repair it.
2. Someone installed the `sl` package. Undo **that transaction**.
3. Download the `qrencode` RPM (only that file) into `~/rpms`, explain why `rpm -i` on it fails (if it does), and install it so that `qrencode -t ANSIUTF8 hi` works.

<details><summary>Answer</summary>

```bash
rpm -qf /usr/bin/tree                 # tree-...
rpm -V tree                           # S.5....T.  /usr/bin/tree  → size, digest, mtime differ = damaged
sudo dnf reinstall -y tree
rpm -V tree && echo intact; tree -L 1 /

dnf history list sl                   # note the ID
dnf history info <ID>
sudo dnf history undo <ID>
rpm -q sl                             # not installed

mkdir -p ~/rpms && cd ~/rpms && dnf download qrencode
sudo rpm -i qrencode-*.rpm            # may fail: "libqrencode.so.4()(64bit) is needed by …" (if qrencode-libs isn't installed)
dnf provides 'libqrencode.so.4()(64bit)'    # → qrencode-libs
sudo dnf install -y ./qrencode-*.rpm  # dnf resolves the dependency itself
qrencode -t ANSIUTF8 hi
```
`rpm` installs exactly the file you give it and only checks dependencies; `dnf` also fetches what's missing.
</details>

---

## C7. Kernel argument (real VM only, not WSL)

**Task**
Disable IPv6 at boot with a kernel argument, reboot, and verify. (Week 14 homework.)

<details><summary>Answer</summary>

```bash
sudo grubby --info DEFAULT
sudo grubby --update-kernel ALL --args="ipv6.disable=1"
sudo grubby --info DEFAULT | grep args          # check BEFORE rebooting
sudo reboot
cat /proc/cmdline                                # contains ipv6.disable=1
cat /sys/module/ipv6/parameters/disable          # 1
ip -6 addr                                       # empty
```
Undo: `sudo grubby --update-kernel ALL --remove-args="ipv6.disable=1"`. Never edit `grub.cfg` by hand.
</details>

---

## C8. Disk full

**Setup**
```bash
sudo mkdir -p /var/lib/appcache && sudo fallocate -l 800M /var/lib/appcache/blob.tmp
```
**Task**
Find the single largest file on the root filesystem created by this setup, write its path to `~/biggest.txt`, and delete it to free the space.

<details><summary>Answer</summary>

```bash
df -h /
sudo du -xh /var --max-depth=2 2>/dev/null | sort -h | tail -5     # /var/lib/appcache stands out
sudo find / -xdev -type f -size +500M -exec ls -lh {} \; 2>/dev/null
echo /var/lib/appcache/blob.tmp > ~/biggest.txt
sudo rm /var/lib/appcache/blob.tmp; df -h /
```
If `df` still shows the space as used after deleting, a process still has the file open: `sudo lsof +L1`, then restart that process.
</details>
