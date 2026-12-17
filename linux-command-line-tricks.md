# Linux command-line tricks and advanced Bash reference

Examples target Bash on Ubuntu/Debian and RHEL-family Linux. Other shells differ. Run `help`, `man command`, and `command --help` to check local syntax. Practice destructive commands only on disposable files.

## 1. Keyboard shortcuts

| Shortcut | Meaning |
|---|---|
| Ctrl+A / Ctrl+E | Beginning / end of line |
| Ctrl+B / Ctrl+F | Move one character |
| Alt+B / Alt+F | Move one word |
| Ctrl+U / Ctrl+K | Cut before / after cursor |
| Ctrl+W | Cut previous word |
| Alt+D | Cut next word |
| Ctrl+Y | Paste last cut text |
| Alt+Y | Cycle kill ring after Ctrl+Y |
| Ctrl+T / Alt+T | Transpose characters / words |
| Ctrl+H / Ctrl+D | Delete previous / next character; Ctrl+D on empty line may exit |
| Ctrl+L | Clear/redraw screen |
| Ctrl+R / Ctrl+S | Reverse / forward history search; Ctrl+S may instead pause terminal |
| Ctrl+Q | Resume terminal flow |
| Ctrl+G | Cancel search |
| Ctrl+P / Ctrl+N | Previous / next history entry |
| Alt+. | Insert previous command's last argument |
| Ctrl+X Ctrl+E | Edit current command in editor |
| Ctrl+C | Interrupt foreground process (SIGINT) |
| Ctrl+Z | Suspend foreground job (SIGTSTP) |
| Ctrl+\\ | Quit foreground process (SIGQUIT, may dump core) |
| Tab / Tab Tab | Complete or list candidates |

These editing keys assume Bash Readline Emacs mode. `set -o emacs`, `set -o vi`, `bind -P`, `stty -a` inspect or change behavior. `stty -ixon` disables software flow control for current terminal.

## 2. History and recall

```bash
history 20
history | grep nginx
!!                 # previous command
!42                # history entry 42
!$                 # last argument of previous command
!*                 # all arguments of previous command
!ssh:p             # preview expansion without executing
fc -l -10          # list recent commands
fc                 # edit previous command, then execute
history -a         # append current session history to file
history -n         # read new history entries
```

History expansion can unexpectedly execute an old command. Preview before execution. Do not place secrets in command arguments. Bash history is not a trustworthy security audit log.

In `~/.bashrc`:

```bash
HISTSIZE=5000
HISTFILESIZE=10000
HISTCONTROL=ignoreboth
HISTTIMEFORMAT='%F %T '
shopt -s histappend
```

## 3. Navigation, expansion and quoting

`pwd -P` resolves symlinks; `cd -` returns to previous directory; `pushd /etc`, `dirs -v`, `popd` maintain a directory stack. `~` is home, `.` current directory, `..` parent. `ls -lah`, `ls -lt`, `ls -lS`, `ls -ld` show hidden files, time order, size order, directory itself respectively.

```bash
mkdir -p lab/{logs,config,data}
printf '%s\n' file{01..05}.txt
printf '%s\n' *.conf
printf '%s\n' "$HOME"   # expands variable safely
printf '%s\n' '$HOME'   # literal text
printf '%s\n' "$(date)" # command substitution
printf '%s\n' "$((5+3))" # arithmetic
```

`*` matches any string, `?` one character, `[abc]` one listed character. Quote variables to prevent splitting and globbing. Globs are not regular expressions. `--` ends options for tools that support it, e.g. `rm -- -file`.

## 4. Streams, redirection and pipes

File descriptors: 0 stdin, 1 stdout, 2 stderr. `>` truncates; `>>` appends; `<` reads; `2>` redirects errors; `2>&1` duplicates stdout destination. Order matters.

```bash
ls /etc > listing.txt
ls /missing 2> errors.txt
command > all.log 2>&1
command 2>&1 | tee output.log
printf 'hello\n' | tee -a notes.txt
wc -l < notes.txt
sudo tee /etc/example.conf < local.conf  # privileged write; replaces target
```

`sudo echo ... > protected` fails because shell performs redirection before sudo. `tee -a` appends. `|&` pipes stdout and stderr in Bash. `set -o pipefail` makes a pipeline report a failed component; `${PIPESTATUS[@]}` reports individual statuses immediately after pipeline.

```bash
cat <<'END'
Literal $HOME, no expansion
END
read -r value <<< 'example'
diff <(sort first.txt) <(sort second.txt)
```

## 5. Command chaining, jobs and exit codes

```bash
mkdir -p lab && cd lab    # second only on success
false || echo failed     # second only on failure
pwd; date                # independent sequential commands
sleep 60 &               # background
jobs -l
fg %1
bg %1
wait                     # wait for background jobs
```

`$?` previous exit status (0 success); `$!` last background PID; `$$` shell PID. `nohup command > output.log 2>&1 &` can survive terminal hangup, but does not replace a systemd service. `disown` removes job from shell job table. `timeout 10s command` limits runtime; `time command` measures elapsed/user/system time.

## 6. Finding commands and files

| Command | Purpose |
|---|---|
| type -a python | All shell resolutions |
| command -v python | Resolved command |
| whereis bash | Binary, source and manual paths |
| apropos network | Search manual descriptions |
| man 5 fstab | Configuration file manual |
| help read | Bash builtin documentation |
| locate filename | Indexed file search; may be stale |

```bash
find /etc -type f -name '*.conf'
find /var/log -type f -size +10M
find /tmp -type f -mtime +7 -print
find . -type f -iname '*.txt' -exec wc -l {} +
find . -type f -print0 | xargs -0 -r sha256sum
```

`find`: `-type f/d/l`, `-name`, `-iname`, `-path`, `-user`, `-group`, `-perm`, `-size`, `-mtime`, `-mmin`, `-maxdepth`, `-mindepth`, `-empty`, `-newer`, `-xdev`, `-not`, `-o`, `-a`, `-exec`, `-print0`. Preview matches before using `-delete`. `xargs -0` handles spaces/newlines in filenames; `-n` arguments per invocation, `-P` parallel jobs, `-I{}` replacement, `-r` skip empty input (GNU).

## 7. Text processing toolkit

### grep

`-i` ignore case, `-v` invert, `-n` line number, `-r` recursive, `-R` follow symlinks recursively, `-E` extended regex, `-F` literal, `-w` word, `-x` full line, `-c` count matching lines, `-l` matching filenames, `-o` matching portion, `-A/-B/-C` context, `-q` quiet, `--include/--exclude` file globs.

```bash
grep -nE 'error|failed' app.log
grep -Rin --include='*.conf' 'listen' /etc/nginx
grep -vE '^[[:space:]]*(#|$)' config.conf
```

### sed

`-n` suppress automatic printing; `-E` extended regex; `-e` script; `-f` script file; `-i.bak` edit with backup (GNU). Commands: `p` print, `d` delete from output, `s` substitute, `a` append, `i` insert, `q` quit.

```bash
sed -n '10,20p' file.txt
sed 's/old/new/g' file.txt
sed '/^#/d' config.conf
sed -i.bak 's/old/new/g' sample.txt
```

### awk

`-F` input separator, `-v` variable, `-f` script file. `$0` whole record, `$1` first field, `NF` field count, `NR` record number, `FNR` per-file record number. `BEGIN` and `END` run before/after input.

```bash
awk -F: '{print $1, $3}' /etc/passwd
awk -F: '$3 >= 1000 {print $1}' /etc/passwd
awk '{sum += $1} END {print sum}' numbers.txt
```

### Other tools

| Tool | Examples and options |
|---|---|
| cut | `cut -d: -f1 /etc/passwd`; -c character ranges, -b bytes |
| sort | -n numeric, -h human sizes, -r reverse, -u unique, -k field, -t delimiter, -V versions |
| uniq | -c counts, -d duplicates, -u unique; adjacent lines only |
| head / tail | -n lines, -c bytes; tail -f follow, -F follow filename across rotation |
| tr | `tr '[:lower:]' '[:upper:]'`; -d delete, -s squeeze |
| wc | -l lines, -w words, -c bytes, -m characters |
| paste | -d delimiter, -s serial |
| column | -t table, -s separator |
| less | / search, n next, N previous, g start, G end, q exit, F follow |
| jq | `jq '.name' data.json`; -r raw, -c compact, -e status, -s slurp |
| diff | -u unified, -r recursive, -q brief |
| comm | -12 common lines of two sorted files |

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -10
```

## 8. Permissions and safe administration

`id`, `whoami`, `groups`, `stat file`, `namei -l /path/to/file` investigate identity and permissions. `chmod u+x script.sh` adds execute; `chmod 640 file` owner read/write, group read, others none. `umask 027` removes group write and other permissions from normal creation requests. `sudo -l` lists authorized commands; `sudoedit` edits using user editor. `sudo visudo` validates sudoers. Never make everything world-writable to fix access errors.

## 9. Aliases, functions and variables

```bash
alias ll='ls -lah'
alias ports='ss -tuln'
unalias ll
mkcd() { mkdir -p -- "$1" && cd -- "$1"; }
export EDITOR=vim
printf '%s\n' "$PATH" | tr ':' '\n'
```

`~/.bashrc` interactive non-login Bash; `~/.bash_profile` or `~/.profile` login startup; `/etc/profile` system-wide login settings; `~/.inputrc` Readline settings. Distribution defaults vary. `source ~/.bashrc` reloads configuration; `bash -n ~/.bashrc` checks syntax first.

## 10. Shell scripting building blocks

```bash
#!/usr/bin/env bash
set -u
for file in "$@"; do
    if [[ -f "$file" ]]; then
        printf '%s: ' "$file"
        wc -l < "$file"
    else
        printf 'Missing: %s\n' "$file" >&2
    fi
done
```

`$#` argument count, `$1` first argument, `"$@"` preserves arguments, `shift` consumes first. `[[ -f ]]` regular file, `-d` directory, `-r` readable, `-z` empty, `-n` nonempty. `(( ))` arithmetic. `case` matches patterns. `while IFS= read -r line; do ...; done < file` reads lines. `set -e` has exceptions; do not assume it handles every failure. `bash -x script.sh` traces (can expose secrets); `bash -n` syntax check; ShellCheck static analysis.

```bash
work=$(mktemp -d) || exit 1
trap 'rm -rf -- "$work"' EXIT
```

## 11. Useful everyday combinations

```bash
watch -n 2 'free -h'
du -ah . | sort -hr | head -20
find . -type f -name '*.log' -exec gzip -k {} +
sha256sum file.iso > file.iso.sha256
sha256sum -c file.iso.sha256
tar -czf backup.tar.gz project/
tar -tzf backup.tar.gz
rsync -av --dry-run source/ destination/
```

`watch -d` highlights changes; `rsync -a` archive, `-v` verbose, `-n` dry-run, `-h` readable, `--progress` progress. Trailing slash on source copies contents; `--delete` removes destination files absent from source: preview first.

## 12. Practice and references

Create a disposable directory; generate sample logs; count errors; sort users by frequency; practice Ctrl+R and Ctrl+U; create an alias; write a script taking filenames; inspect permissions without changing system files.

Local references: `man bash`, `man readline`, `man find`, `man grep`, `man sed`, `man awk`, `man coreutils` (where installed), `info coreutils`.
