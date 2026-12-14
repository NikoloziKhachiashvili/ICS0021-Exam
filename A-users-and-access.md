# A — Users and access control (in depth)

Weeks 3–4: users, groups, sudo/su, PAM, permissions, special bits, umask, ACLs, `find`.

[[_TOC_]]

---

## 0. How A tasks usually look

"Create users/groups with X", "give Y the right to do Z", "only these people may read this file", "investigate/disable this account", "find files that…". Each sentence is a criterion, so make a checklist and **test as the user** (`sudo -u bob ...`) at the end.

Universal check commands:
```bash
id USER                      # uid, primary group, supplementary groups
getent passwd USER           # name:x:UID:GID:comment:home:shell
getent group GROUP           # name:x:GID:members
sudo -l -U USER              # what USER may run with sudo
stat -c '%a %U:%G %n' PATH   # exact mode / owner / group
getfacl PATH                 # ACLs incl. mask and effective rights
sudo -u USER cat FILE        # the real test: can USER actually do it?
sudo -u USER test -w FILE && echo writable
```

---

## 1. Users and groups

### The files
| File | Format | Notes |
|---|---|---|
| `/etc/passwd` | `name:x:UID:GID:comment:home:shell` | world-readable; GID = **primary** group |
| `/etc/shadow` | `name:hash:lastchg:min:max:warn:inactive:expire:` | root only; `!` or `*` before hash = locked |
| `/etc/group` | `name:x:GID:member1,member2` | lists **supplementary** members only |
| `/etc/login.defs` | defaults | `UID_MIN 1000`, `PASS_MAX_DAYS`, `UMASK`, `CREATE_HOME` |
| `/etc/skel/` | template | copied into every new home dir |
| `/etc/default/useradd` | defaults | default shell, home base |

**Primary vs supplementary group:** every user has exactly one primary group (new files get it) and any number of supplementary ones (extra access). On RHEL each user gets a private primary group with the same name.

### useradd / usermod / userdel
```bash
sudo useradd -m -s /bin/bash -c "Alice Tamm" -G devteam,wheel alice
#   -m  create home     -s shell     -c comment     -G supplementary groups (comma list)
#   -u 1500  UID        -g GRP  PRIMARY group       -d /path  home dir     -e 2026-12-31  expiry
#   -r  system account (UID < 1000, no home by default)     -M  don't create home
sudo passwd alice                         # interactive
echo 'alice:S3cret!pw' | sudo chpasswd    # scriptable

sudo usermod -aG devteam bob     # ADD to group. Without -a, -G REPLACES all supplementary groups!
sudo usermod -g devteam bob      # change PRIMARY group
sudo usermod -s /sbin/nologin bob
sudo usermod -d /new/home -m bob # move home
sudo usermod -l newname oldname  # rename login
sudo usermod -c "comment" bob
sudo gpasswd -d bob devteam      # remove from one group
sudo gpasswd -a bob devteam      # add (alternative)
sudo userdel bob                 # keep home      sudo userdel -r bob   # remove home + mail
sudo groupadd -g 3000 devteam;  sudo groupmod -n newname oldname;  sudo groupdel devteam
```
A user is only "in" a new group in **new** sessions (`id` in an old shell won't show it; `id bob` from root will).

### Passwords, locking, expiry
| Goal | Command | Effect |
|---|---|---|
| lock password | `usermod -L user` / `passwd -l user` | `!` prefix in shadow; **SSH keys still work** |
| unlock | `usermod -U` / `passwd -u` | |
| no interactive shell | `usermod -s /sbin/nologin user` | login refused, `su` refused |
| expire whole account | `usermod -e 1 user` or `chage -E 0 user` | no login at all, any method |
| expire on a date | `chage -E 2026-12-31 user` | |
| force password change at next login | `chage -d 0 user` | |
| max password age 90 days, warn 7 | `chage -M 90 -W 7 user` | |
| min days between changes | `chage -m 1 user` | |
| show | `chage -l user`, `passwd -S user` | `LK` = locked, `PS` = set, `NP` = none |

"Disable an account completely" = lock + nologin + expire + remove `~/.ssh/authorized_keys` (+ remove from wheel/sudoers).
Defaults for **new** users: `/etc/login.defs` (`PASS_MAX_DAYS 90` etc.); existing users need `chage`.

### Investigating accounts (week 3)
```bash
awk -F: '$3==0 {print $1}' /etc/passwd                     # anything besides root with UID 0 = backdoor
awk -F: '$3>=1000 && $3<65534 {print $1,$3,$6,$7}' /etc/passwd
awk -F: '$3<1000 && $7 !~ /nologin|false|sync|shutdown|halt/ {print}' /etc/passwd   # system account with shell
sudo awk -F: '$2=="" {print $1}' /etc/shadow               # no password at all
getent group wheel                                         # sudo-capable users
sudo grep -rv '^#' /etc/sudoers.d/ ; sudo grep -v '^#' /etc/sudoers | grep -v '^$'
sudo find /home /root -name authorized_keys -exec ls -l {} \; -exec cat {} \;
ls -la /home; awk -F: '{print $1, $6}' /etc/passwd | grep -vE ' /home/| /root$| /$| /var| /usr| /run| /proc| /dev/null'
last -n 20; lastlog | grep -v Never; sudo lastb | head; who
sudo journalctl _COMM=useradd --no-pager; sudo journalctl -t sudo --no-pager | tail
```
Red flags: UID 0 duplicate, odd home (`/tmp`, `/dev/shm`, hidden dir), system UID with bash, member of wheel, recent creation, keys in authorized_keys, name mimicking a system account (`systemd-netwrk`).
Removing a UID-0 duplicate: `userdel` may complain the user is "used by process 1" (root's processes share UID 0) → `sudo userdel -f baduser`.

---

## 2. sudo and su

### sudoers syntax
```
WHO     WHERE=(AS_WHOM)   [NOPASSWD:] COMMANDS
alice   ALL=(ALL)         ALL                          # full sudo
%ops    ALL=(ALL)         NOPASSWD: ALL                # whole group (%), no password
bob     ALL=(root)        /usr/bin/systemctl restart httpd, /usr/bin/journalctl -u httpd
carol   ALL=(apache)      NOPASSWD: /usr/bin/php       # run as user apache: sudo -u apache php
User_Alias  ADMINS = alice, bob
Cmnd_Alias  SVC = /usr/bin/systemctl start nginx, /usr/bin/systemctl stop nginx
ADMINS  ALL=(root) SVC
Defaults:bob  !requiretty
Defaults  timestamp_timeout=5
```
- Commands need **full paths** (`command -v systemctl`). Arguments listed = only exactly those arguments. No arguments listed = any arguments. `""` as args = no arguments allowed.
- **Last matching rule wins** when several match.
- Always edit with `sudo visudo` (main) or `sudo visudo -f /etc/sudoers.d/NAME` (preferred). File mode **0440**, name without `.` or `~` (files with a dot in the name are ignored!).
- Check: `sudo visudo -c` · `sudo -l -U alice` · `sudo -l -U alice /usr/bin/cat /etc/shadow` (exit 0 = allowed).
- On RHEL `%wheel ALL=(ALL) ALL` is in `/etc/sudoers`, so wheel membership = full sudo.

### su
`su -` / `su - user` = login shell (full environment). Plain `su` keeps your environment.
Restrict `su` to wheel: in `/etc/pam.d/su` uncomment `auth required pam_wheel.so use_uid`.

---

## 3. PAM (week 3)

PAM = pluggable modules that decide authentication for each service. Config per service in `/etc/pam.d/<service>` (`sshd`, `su`, `sudo`, `login`, `system-auth`, `password-auth`). Line format: `type control module args` (types: `auth`, `account`, `password`, `session`; control: `required`, `requisite`, `sufficient`, `optional`, `include`).

On RHEL `system-auth`/`password-auth` are generated by **authselect**, so don't hand-edit them; use features:
```bash
authselect current
sudo authselect enable-feature with-faillock     # lockout after failures
sudo authselect enable-feature with-pamaccess    # /etc/security/access.conf rules
sudo authselect apply-changes
```
| Need | File | Example |
|---|---|---|
| lock after 3 failures for 10 min | `/etc/security/faillock.conf` | `deny = 3`, `unlock_time = 600`, `even_deny_root` |
| inspect/reset lockout | — | `faillock --user bob`, `sudo faillock --user bob --reset` |
| password complexity | `/etc/security/pwquality.conf` | `minlen = 12`, `dcredit = -1`, `ucredit = -1`, `lcredit = -1`, `ocredit = -1`, `minclass = 3` |
| password history | `/etc/security/pwhistory.conf` (with-pwhistory) | `remember = 5` |
| limits (procs, files) | `/etc/security/limits.d/x.conf` | `bob hard nproc 50`, `@devs soft nofile 4096` |
| who may log in from where | `/etc/security/access.conf` | `-:ALL EXCEPT root (wheel):ALL` (groups in parentheses) |
| only wheel can su | `/etc/pam.d/su` | `auth required pam_wheel.so use_uid` |
Test password policy: `echo 'abc' | pwscore` (package libpwquality) or try `passwd` as the user.

---

## 4. Permissions

### Meaning
| | file | directory |
|---|---|---|
| `r` (4) | read content | list names (`ls`) |
| `w` (2) | modify content | create / delete / rename entries (needs `x` too) |
| `x` (1) | execute | enter / traverse (`cd`, reach files inside) |

Deleting a file depends on the **directory's** `w`, not the file's. Reaching `/a/b/file` needs `x` on `/a` and `/a/b`. Check a whole path with `namei -l /a/b/file`.

### Special bits
| Bit | Number | On file | On directory | ls shows |
|---|---|---|---|---|
| setuid | 4000 | runs as file's owner (e.g. `passwd`) | — | `rws------` (`S` if no x) |
| setgid | 2000 | runs as file's group | new files inherit the dir's **group** | `---rws---` |
| sticky | 1000 | — | only owner of a file (or dir owner/root) may delete it (`/tmp`) | `-------rwt` |

### chmod / chown
```bash
chmod 750 f       chmod u=rwx,g=rx,o= f      chmod g+w,o-r f      chmod -R u+rwX dir   # X = x on dirs only
chmod 2770 dir    chmod g+s dir     chmod +t dir     chmod u+s bin
sudo chown alice f;  sudo chown alice:devteam f;  sudo chown :devteam f;  sudo chown -R alice: dir
sudo chown --from=olduser newuser -R /path     # only change files currently owned by olduser
```
Common modes: `600` private file · `640` owner rw, group r · `644` everyone reads · `660` owner+group rw · `700` private dir · `750` group can enter/list · `755` normal dir · `2770` shared group dir · `1777` /tmp-style.

### umask (week 4 lab)
umask = bits **removed** from 666 (files) / 777 (dirs).
| umask | file | dir |
|---|---|---|
| 022 | 644 | 755 |
| 027 | 640 | 750 |
| 007 | 660 | 770 |
| 077 | 600 | 700 |
```bash
umask              # show       umask 027   # current shell only
echo 'umask 007' | sudo tee -a /home/operator1/.bashrc       # persistent for that user
sudo -iu operator1; umask                                    # verify in a FRESH login shell
```
System-wide: `/etc/profile.d/umask.sh` or `UMASK` in `/etc/login.defs` (for new homes etc.).
Shared dir pattern: group-owned dir + setgid + umask 002/007 for members.

---

## 5. ACLs

Use when owner/group/other isn't enough: "user X may read, user Y may not", "two groups need different rights".

### Permission check order (important)
1. You're the **owner** → owner bits, done.
2. A **named user** entry `user:you:` → that entry (limited by mask), done.
3. Your **groups** (owning group + named groups): if any grants it → allowed (limited by mask); if you match a group but none grants it → denied.
4. Otherwise **other**.

So `u:bob:---` denies bob even if his group could read. The **mask** is the maximum for named users, named groups and the owning group.

```bash
setfacl -m u:bob:---,u:carol:r file        # several entries at once
setfacl -m g:auditors:rx dir
setfacl -m m::rx file                      # set mask explicitly
setfacl -x u:carol file                    # remove one entry
setfacl -b file                            # remove all ACLs
setfacl -R -m u:alice:rwX dir              # recursive, X = exec only for dirs
setfacl -d -m g:devteam:rwx dir            # DEFAULT ACL: inherited by new files/dirs inside
setfacl -k dir                             # remove default ACL
getfacl file                               # look for "#effective:" (mask cutting rights)
getfacl -R dir > acl.bak; setfacl --restore=acl.bak
```
`ls -l` shows `+` after the mode when ACLs exist; the group digits then show the **mask**.

**Traps**
- `chmod g=r file` after setting ACLs changes the **mask** → can silently remove a named user's `w`. Set ACLs last, or re-check `getfacl`.
- A named user still needs `x` on **every parent directory**: `setfacl -m u:carol:x /srv/devshare`.
- Default ACLs affect only files created **after** setting them; existing files need `-R -m`.
- `cp` doesn't keep ACLs unless `cp -a`/`--preserve=all`; `mv` within a filesystem keeps them.

### Worked example (mock task A)
```bash
sudo groupadd -g 3000 devteam
sudo useradd -m -s /bin/bash -G devteam alice; sudo useradd -m -s /bin/bash -G devteam bob
sudo useradd -m -s /bin/bash carol
echo 'alice ALL=(root) NOPASSWD: /usr/bin/systemctl restart crond' | sudo tee /etc/sudoers.d/alice
sudo chmod 440 /etc/sudoers.d/alice && sudo visudo -c
sudo mkdir /srv/devshare && sudo chown root:devteam /srv/devshare && sudo chmod 2770 /srv/devshare
sudo mv ~/exam/A/roadmap.txt /srv/devshare/ && sudo chown alice:devteam /srv/devshare/roadmap.txt
sudo chmod 640 /srv/devshare/roadmap.txt
sudo setfacl -m u:bob:---,u:carol:r /srv/devshare/roadmap.txt
sudo setfacl -m u:carol:x /srv/devshare
sudo usermod -L -s /sbin/nologin svc-legacy && sudo gpasswd -d svc-legacy wheel
sudo rm -f /home/svc-legacy/.ssh/authorized_keys
# real RHEL: sudo restorecon -Rv /srv/devshare   (mv keeps the home-dir SELinux label)
```

---

## 6. find (week 4)

```bash
find START [options] TESTS [ACTION]      2>/dev/null to hide "Permission denied"
```
| Test | Meaning |
|---|---|
| `-type f` / `d` / `l` | file / dir / symlink |
| `-name 'a*.log'` / `-iname` | name glob (quote it!) |
| `-path '*/cache/*'` | glob on whole path |
| `-regextype posix-extended -regex '.*/[0-9]{3}[^/]*\.txt'` | regex on **whole path** |
| `-user alice` / `-group devs` / `-uid 0` | owner |
| `-nouser` / `-nogroup` | numeric owner/group with no name |
| `-perm 640` | exactly 640 |
| `-perm -g=w` / `-perm -2000` | **all** listed bits set (has group-write / has setgid) |
| `-perm /111` / `-perm /o=w` | **any** listed bit set |
| `! -perm -u=r` | owner can NOT read |
| `-size +10M` / `-size -1k` / `-size +1048575c` | size (rounds UP to the unit! `c` = bytes for exact) |
| `-mtime -1` / `-mmin -30` / `-newer ref` | modified < 1 day / < 30 min / newer than ref |
| `-empty` / `-executable` / `-links +1` | |
| `-maxdepth 1` / `-mindepth 1` | depth limits (put them first) |
| `-xdev` | stay on one filesystem |

Combine: implicit AND, `-o` OR, `!` NOT, `\( ... \)` grouping.
Skip a subtree: `find /usr -path /usr/local -prune -o -type f -name '*.conf' -print` (needs the explicit `-print`).
Actions: `-print` · `-ls` · `-delete` · `-exec cmd {} \;` (one per file) · `-exec cmd {} +` (batched) · `-printf '%p %u %m\n'`.

**Size trap:** `-size +1M` = "more than 1 MiB-blocks rounded up" → a file of exactly 1 MiB is NOT matched, and `-size -1M` matches only empty files. For "at least 1 MiB" use `-size +1048575c`.

**Memory-backed fs** = tmpfs: `findmnt -t tmpfs` → usually `/dev/shm`, `/run`, maybe `/tmp`.

Saving results "one absolute path per line, nothing else": `find ... > out.txt` (find prints absolute paths if START is absolute), check with `cat -A out.txt` (no blank first line, no `$` at weird places).

---

## 7. Traps checklist
- `usermod -G` without `-a` wipes other groups.
- New group membership only shows in new sessions.
- sudoers file: mode 0440, no dot in filename, full command paths, `visudo -c`.
- Password lock does not block SSH keys; nologin doesn't block file access via other means; expiry blocks everything.
- Named-user ACL needs `x` on parent dirs; watch the mask.
- `mv` keeps owner (and SELinux label); `cp` creates a new file owned by whoever copies (root with sudo).
- Test as the actual user: `sudo -u bob cat file`.

Man pages: `useradd(8)`, `usermod(8)`, `chage(1)`, `sudoers(5)`, `pam(8)`, `faillock.conf(5)`, `pwquality.conf(5)`, `chmod(1)`, `setfacl(1)`, `acl(5)`, `find(1)`.
