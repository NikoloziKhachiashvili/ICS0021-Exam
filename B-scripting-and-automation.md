# B — Scripting and automation (in depth)

Weeks 1–2 and 5 (+ week 10 panic script): Bash, text processing, arguments and errors, cron, anacron, systemd timers.
The teacher warned: **be careful with the scripting task**. Read the spec three times; the grader tests edge cases.

[[_TOC_]]

---

## 0. How to attack a scripting task

1. **Turn the spec into a test list** before writing code: normal case, each error case (no args, too many, missing file, bad number), empty result, exact output format.
2. Start from the **template** below, then fill in the logic.
3. Build the logic **interactively in the shell first** (pipe by pipe on the sample data), then paste into the script.
4. Run every test from step 1. Check `echo $?` after each.
5. `bash -n script.sh` (syntax) and `shellcheck script.sh` if available.
6. Make it executable, absolute paths, correct location/name.

---

## 1. Template

```bash
#!/bin/bash
# Usage: script.sh FILE DIRECTORY [N]
set -uo pipefail                     # -u: unset vars are errors; pipefail: pipeline fails if any part fails
                                     # avoid -e when the script must continue after per-item errors

usage() { echo "Usage: $0 FILE DIRECTORY [N]" >&2; exit 1; }
err()   { echo "Error: $*" >&2; }

(( $# >= 2 && $# <= 3 )) || usage
file=$1
dir=$2
n=${3:-10}                                         # default value

[[ -f $file && -r $file ]] || { err "cannot read file: $file"; exit 1; }
[[ -d $dir ]]              || { err "not a directory: $dir"; exit 1; }
[[ $n =~ ^[0-9]+$ ]] && (( 10#$n > 0 )) || { err "N must be a positive integer: $n"; exit 1; }

rc=0
while IFS= read -r line || [[ -n $line ]]; do      # || ... = also handle a last line without newline
    [[ -z $line || $line == \#* ]] && continue     # skip blanks and comments
    read -r name value <<<"$line"                  # split the line into fields
    target=$dir/$name
    if [[ ! -e $target ]]; then
        err "missing: $name"                       # report and continue
        continue
    fi
    # ... work ...
done < "$file"

exit $rc
```
Read the spec for which errors are **fatal** (exit immediately, non-zero) and which are **reported and skipped** (continue, final exit 0).

---

## 2. Bash essentials

### Variables, quoting, arguments
```bash
name="value"            # no spaces around =
echo "$name"            # ALWAYS quote expansions: "$var", "$@"
echo '$name'            # single quotes: literal
$0 script name · $1..$9 · ${10} · $# count · "$@" all args separately · $? last exit status · $$ PID · $! last background PID
shift                   # drop $1, move others down
```

### Tests
```bash
[[ -e p ]] exists   -f regular file   -d dir   -L symlink   -r -w -x permissions   -s non-empty
[[ -z $s ]] empty   -n $s non-empty   $a == $b   $a != $b   $a == *.txt (glob)   $a =~ ^[0-9]+$ (regex)
(( a > b ))  (( a == 0 ))  (( n++ ))          # arithmetic
[[ $n -gt 5 ]]  -lt -ge -le -eq -ne           # numeric in [[ ]]
cmd && echo ok || echo failed
if grep -q pattern file; then ...; fi          # use a command's exit status directly
```

### Loops and branching
```bash
for f in /var/log/*.log; do [[ -e $f ]] || continue; echo "$f"; done
for ((i = 1; i <= 5; i++)); do echo $i; done
for u in $(cut -d: -f1 /etc/passwd); do ...; done          # OK for single words
while IFS=: read -r user _ uid _ _ home shell; do echo "$user $uid"; done < /etc/passwd
case $1 in
    start|up) echo starting ;;
    stop)     echo stopping ;;
    *)        usage ;;
esac
```

### Functions, output, exit
```bash
f() { local x=$1; echo "result $x"; return 0; }   # return = status (0-255); "return" data via echo
out=$(f hello)
echo "to stdout"; echo "to stderr" >&2; printf '%s %d\n' "$ip" "$count"
exit 0 / exit 1
```

### String operations
```bash
${#s}            length          ${s:0:3}  substring
${s#*/}          strip shortest prefix up to /      ${s##*/}  basename
${s%.*}          strip extension                    ${s%/*}   dirname
${s/old/new}     first     ${s//old/new}  all       ${s^^} upper  ${s,,} lower
${v:-default}    default if unset/empty             ${v:?message} error if unset
```

### Arrays
```bash
arr=(a b c); arr+=(d); echo "${arr[0]}" "${arr[@]}" "${#arr[@]}"; for x in "${arr[@]}"; do ...; done
mapfile -t lines < file                      # file → array
declare -A cnt; cnt[$ip]=$(( ${cnt[$ip]:-0} + 1 )); for k in "${!cnt[@]}"; do echo "$k ${cnt[$k]}"; done
```

### getopts, trap, source, set
```bash
while getopts ":vf:n:h" opt; do
    case $opt in
        v) verbose=1 ;;
        f) file=$OPTARG ;;
        n) n=$OPTARG ;;
        h) usage ;;
        :) echo "Option -$OPTARG needs a value" >&2; exit 2 ;;
        \?) echo "Unknown option -$OPTARG" >&2; exit 2 ;;
    esac
done
shift $((OPTIND - 1))               # now "$@" = remaining positional args

tmp=$(mktemp); trap 'rm -f "$tmp"' EXIT          # cleanup however the script ends
trap 'echo "interrupted"; exit 130' INT TERM
source ./config.sh                               # run another file in THIS shell (vars persist)
set -x / set +x                                  # trace on/off for a section
```

---

## 3. Text-processing toolbox

| Tool | Typical use |
|---|---|
| `grep -E 'a|b'` | filter lines (`-v` invert, `-c` count, `-o` only match, `-i`, `-w`, `-n`, `-r`, `-l`, `-q` quiet) |
| `cut -d: -f1,3` | fields by delimiter (single-char delimiter only) |
| `awk -F: '$3>=1000 {print $1}'` | fields, conditions, sums, any whitespace as separator by default |
| `sed 's/a/b/g'`, `sed -n '3,5p'`, `sed '/^#/d'`, `sed -i` | substitute, print ranges, delete, edit in place |
| `sort -n -r -k2,2 -t: -u` | numeric, reverse, by field, delimiter, unique |
| `uniq -c` | count adjacent duplicates (**sort first**) |
| `tr 'a-z' 'A-Z'`, `tr -d '\r'`, `tr -s ' '` | translate, delete, squeeze |
| `wc -l`, `head -n`, `tail -n`, `tail -f` | counts, first/last lines |
| `xargs -r` | turn lines into arguments |
| `tee file` | write and pass on |
| `paste -sd, ` | join lines |
| `column -t` | align columns |

### Recipes
```bash
# count occurrences per value, most first
grep 'Failed password' log | grep -oE 'from ([0-9]{1,3}\.){3}[0-9]{1,3}' | awk '{print $2}' | sort | uniq -c | sort -rn
# "VALUE COUNT" format, threshold, ties sorted by value
... | sort | uniq -c | awk -v min=3 '$1 >= min {print $2, $1}' | sort -k2,2nr -k1,1
# sum a column
awk '{s += $3} END {print s}' file
# field N of lines matching a pattern
awk '/ERROR/ {print $5}' file
# users with bash
awk -F: '$7 == "/bin/bash" {print $1}' /etc/passwd
# biggest 5 files in a dir
find /var/log -type f -printf '%s %p\n' | sort -rn | head -5
# replace in a config file, keep a backup
sudo sed -i.bak 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
# lines between two markers
sed -n '/BEGIN/,/END/p' file
# remove Windows line endings
sed -i 's/\r$//' script.sh
```
Exact extraction beats loose matching: `grep -c 10.0.0.1` also matches `10.0.0.10`. Use `-w`, anchors, or extract the field and compare exactly.

---

## 4. Common task archetypes

### a) Process a config file line by line (week 5 permissions script)
```bash
#!/bin/bash
[[ $# -eq 2 ]] || { echo "Usage: $0 PERMISSIONS_FILE DIRECTORY" >&2; exit 1; }
perm_file=$1; dir=$2
[[ -f $perm_file ]] || { echo "Error: no such file: $perm_file" >&2; exit 1; }
[[ -d $dir ]] || { echo "Error: no such directory: $dir" >&2; exit 1; }
while read -r name mode || [[ -n $name ]]; do
    [[ -z $name || $name == \#* ]] && continue
    [[ $mode =~ ^[0-7]{3,4}$ ]] || { echo "Error: bad mode '$mode' for $name" >&2; continue; }
    [[ -e $dir/$name ]] || { echo "Error: missing file: $name" >&2; continue; }
    chmod "$mode" "$dir/$name"
done < "$perm_file"
exit 0
```

### b) Log report with threshold (mock task B)
```bash
#!/bin/bash
[[ $# -ge 1 && $# -le 2 ]] || { echo "Usage: $0 LOGFILE [MIN_COUNT]" >&2; exit 1; }
log=$1; min=${2:-3}
[[ -f $log && -r $log ]] || { echo "Error: cannot read log file: $log" >&2; exit 1; }
[[ $min =~ ^[0-9]+$ ]] && (( 10#$min > 0 )) || { echo "Error: invalid MIN_COUNT: $min" >&2; exit 1; }
grep 'Failed password' "$log" | grep -oE 'from ([0-9]{1,3}\.){3}[0-9]{1,3}' | awk '{print $2}' \
    | sort | uniq -c | awk -v min="$min" '$1 >= min {print $2, $1}' | sort -k2,2nr -k1,1
exit 0
```

### c) Watch a log and react (week 10 panic mode)
```bash
#!/bin/bash
trap 'firewall-cmd --panic-off >/dev/null 2>&1' EXIT
journalctl -u sshd -f -n 0 -o cat | while read -r line; do
    if [[ $line == *"Failed password"* || $line == *"Invalid user"* || $line == *"authentication failure"* ]]; then
        firewall-cmd --panic-on; sleep 8; firewall-cmd --panic-off
    fi
done
```
`-f` follow, `-n 0` only new lines, `-o cat` message only. Test with `timeout 60` so it can't lock you out.

### d) Batch file operations
```bash
# back up every .conf with a date stamp
for f in /etc/myapp/*.conf; do cp -a "$f" "/backup/$(basename "$f").$(date +%F)"; done
# rename *.jpeg → *.jpg
for f in *.jpeg; do mv -- "$f" "${f%.jpeg}.jpg"; done
# create users from a CSV  name,group
while IFS=, read -r u g; do id "$u" &>/dev/null || useradd -m -G "$g" "$u"; done < users.csv
```

### e) Health check / report
```bash
#!/bin/bash
out=/var/log/health.txt
{
    echo "== $(date -Is) =="
    df -h / | awk 'NR==2 {print "root disk used:", $5}'
    free -m | awk '/Mem:/ {print "mem available MiB:", $7}'
    for s in sshd crond nginx; do printf '%s: %s\n' "$s" "$(systemctl is-active "$s")"; done
} > "$out"
```

### Python instead (only if "any language" is allowed)
```python
#!/usr/bin/env python3
import sys, os, re, collections
if len(sys.argv) not in (2, 3):
    print(f"Usage: {sys.argv[0]} LOGFILE [MIN]", file=sys.stderr); sys.exit(1)
path = sys.argv[1]
try:
    lines = open(path).read().splitlines()
except OSError:
    print(f"Error: cannot read {path}", file=sys.stderr); sys.exit(1)
cnt = collections.Counter(m.group(1) for l in lines if "Failed password" in l
                          for m in [re.search(r"from (\d+\.\d+\.\d+\.\d+)", l)] if m)
minimum = int(sys.argv[2]) if len(sys.argv) == 3 and sys.argv[2].isdigit() and int(sys.argv[2]) > 0 else None
if len(sys.argv) == 3 and minimum is None:
    print("Error: MIN must be a positive integer", file=sys.stderr); sys.exit(1)
for ip, c in sorted(cnt.items(), key=lambda x: (-x[1], x[0])):
    if c >= (minimum or 3):
        print(ip, c)
```

---

## 5. Testing your script like a grader

```bash
chmod +x s.sh
./s.sh sample.log;            echo "rc=$?"
./s.sh;                       echo "rc=$?"     # no args → error, non-zero
./s.sh a b c;                 echo "rc=$?"     # too many
./s.sh /nope;                 echo "rc=$?"     # missing file, message must name it
./s.sh sample.log abc;        echo "rc=$?"     # bad number
./s.sh sample.log 0;          echo "rc=$?"
./s.sh sample.log 9999;       echo "rc=$?"     # empty result → exit 0
sudo -u otheruser ./s.sh ...                   # grader may run it as another user / root
printf 'line without newline' > t.txt; ./s.sh t.txt   # last line without \n
bash -n s.sh; bash -x s.sh sample.log 2>&1 | head -30
```
Output format: exactly what's asked, no extra headers/blank lines/debug echos on stdout. Errors → stderr.

---

## 6. Automation: cron, anacron, timers, at

### Which one?
| Need | Use |
|---|---|
| fixed times, machine always on | cron |
| "once a day/week, even if the machine was off" | anacron |
| systemd-native, logging in journal, dependencies, `Persistent=` catch-up | systemd timer |
| once, later | `at` |

### cron
Fields: `minute hour day-of-month month day-of-week` (dow: 0 or 7 = Sun, 1 = Mon … also `mon-fri`).
`*` any · `a-b` range · `a,b` list · `*/n` every n · `a-b/n` every n within range.
```bash
crontab -e            # your user's crontab (no user field)
crontab -l; crontab -r
sudo crontab -u alice -e
/etc/cron.d/NAME      # system file: HAS a user field:  m h dom mon dow USER command
/etc/crontab          # same format as cron.d
/etc/cron.{hourly,daily,weekly,monthly}/   # executable scripts, run by anacron/run-parts
```
| Schedule | Line |
|---|---|
| every day 02:30 | `30 2 * * *` |
| every 10 min | `*/10 * * * *` |
| weekdays 09:00 | `0 9 * * 1-5` |
| every 30 min 08:00–18:59 weekdays | `*/30 8-18 * * 1-5` |
| 1st of month midnight | `0 0 1 * *` |
| Sundays in Jan & Feb 05:10 | `10 5 * 1,2 0` |
| every 3 days from day 1 | `0 0 */3 * *` |
| every minute of the 03:00 hour | `* 3 * * *` |

**cron traps**
- `%` in the command means newline → escape it: `date +\%F`.
- Environment is minimal (PATH ≈ `/usr/bin:/bin`, no `~` expansion you can rely on): use **absolute paths** everywhere.
- Both dom and dow restricted → runs if **either** matches.
- `/etc/cron.d` files: must end with a newline, not group/world-writable; avoid dots in the filename (some cron versions skip such files).
- Redirect output: `> /path/report 2>&1` (overwrite) or `>> /path/log 2>&1` (append).
- Service must run: `systemctl enable --now crond`. Logs: `journalctl -u crond`, `/var/log/cron`.
- Test a schedule's command by running it by hand **as the cron user** first.

### anacron
`/etc/anacrontab`: `period_days  delay_min  job-id  command` (period also `@daily`, `@weekly`, `@monthly`).
```
1   5   myjob.daily   /usr/local/bin/myjob.sh /etc/myjob.conf
7   10  backup.weekly /usr/local/bin/backup.sh
```
`sudo anacron -T` (syntax) · `sudo anacron -f -n -d` (force run now, foreground) · timestamps in `/var/spool/anacron/<job-id>`.

### systemd timer
```ini
# /etc/systemd/system/myjob.service
[Unit]
Description=My job

[Service]
Type=oneshot
ExecStart=/usr/local/bin/myjob.sh /etc/myjob.conf
```
```ini
# /etc/systemd/system/myjob.timer
[Unit]
Description=Run myjob

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true
AccuracySec=1s

[Install]
WantedBy=timers.target
```
```bash
systemd-analyze calendar '*-*-* 02:30:00'   # shows next run → verify expression
sudo systemd-analyze verify /etc/systemd/system/myjob.{service,timer}
sudo systemctl daemon-reload && sudo systemctl enable --now myjob.timer   # enable the TIMER, not the service
systemctl list-timers; journalctl -u myjob.service
```
OnCalendar: `minutely`, `hourly`, `daily`, `weekly`, `*:0/15` (every 15 min), `Mon..Fri 09:00`, `*-*-01 00:00`, `*-06..08-* 12:00`. Relative: `OnBootSec=5min`, `OnUnitActiveSec=1h`.
`AccuracySec` default is 1 min, so set `1s` when timing matters (week 11 hint).

### at
`echo '/usr/local/bin/job.sh' | at now + 10 minutes` · `atq` · `atrm N` · needs `atd` running.

---

## 7. Traps checklist
- Quote every `"$var"`; filenames with spaces break unquoted loops.
- `cmd | while read` runs in a subshell: counters set inside are lost after the loop (use `while ...; done < <(cmd)`).
- A pipeline's status is the last command's (unless `pipefail`); `grep` exits 1 on no match, so end with an explicit `exit 0` when "no results" is a success.
- `set -e` + `grep` no-match = script dies silently. Prefer explicit checks.
- Numbers with leading zeros (`08`) are octal in `(( ))` → use `10#$n`.
- Windows line endings (`$'\r'`): `bad interpreter` → `sed -i 's/\r$//' file`.
- Script must have a shebang and be executable; the grader may call it directly.

Man pages: `bash(1)` (search `/CONDITIONAL EXPRESSIONS`, `/Parameter Expansion`), `crontab(5)`, `anacrontab(5)`, `systemd.timer(5)`, `systemd.time(7)`, `awk(1)`, `sed(1)`, `grep(1)`.
