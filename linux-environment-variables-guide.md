# Linux Environment Variables and Shell Configuration

A beginner-to-advanced reference for Bash on Ubuntu, Debian, Fedora, RHEL, Rocky Linux and AlmaLinux. Examples use Bash unless otherwise stated. Work in a disposable shell when experimenting.

## 1. What is an environment variable?

An environment variable is a named string passed to a process as part of its environment. Programs consult these strings for settings such as language, executable search paths, home directories, proxy settings and application configuration.

A shell variable belongs to the shell itself. Exporting it makes it available to subsequently started child processes. A child cannot normally change its parent's environment. Existing processes do not automatically receive later changes.

```bash
COURSE=Linux                 # shell variable
printf '%s\n' "$COURSE"
export COURSE                # export to children
bash -c 'printf "%s\n" "$COURSE"'
export PROJECT=networking     # assign and export
unset COURSE                  # remove variable
```

Do not put spaces around `=` in shell assignments. Names conventionally use uppercase for exported settings; lowercase for local script variables. Valid ordinary identifiers contain letters, digits and underscores and cannot start with a digit. Values are strings, not inherently integers or booleans.

## 2. Common variables

| Variable | Meaning |
|---|---|
| PATH | Colon-separated directories searched for executable commands |
| HOME | User home directory |
| USER, LOGNAME | User/login name; not reliable proof of identity |
| SHELL | Usually the configured login shell, not necessarily the running shell |
| PWD, OLDPWD | Current and previous working directory |
| LANG | Default locale |
| LC_ALL | Overrides all locale categories |
| LC_CTYPE, LC_COLLATE, LC_TIME | Character handling, sorting and time formatting |
| TZ | Time zone for programs that honor it |
| TERM | Terminal capability type |
| EDITOR, VISUAL | Preferred editors for programs that honor them |
| PAGER | Preferred pager |
| HOSTNAME | Bash hostname variable, not necessarily exported |
| XDG_CONFIG_HOME | User configuration location; default usually ~/.config |
| XDG_DATA_HOME | User data location; default usually ~/.local/share |
| XDG_CACHE_HOME | User cache location; default usually ~/.cache |
| XDG_RUNTIME_DIR | Per-user runtime directory, usually managed by login infrastructure |
| TMPDIR | Preferred temporary directory for supporting applications |
| HISTFILE, HISTSIZE, HISTFILESIZE | Bash history configuration |
| PS1, PS2 | Bash primary and continuation prompts |
| BASH_ENV | Startup file for noninteractive Bash in ordinary circumstances |
| http_proxy, https_proxy, no_proxy | Proxy settings for supporting tools |
| SSH_AUTH_SOCK | SSH agent socket |
| LD_LIBRARY_PATH | Dynamic library lookup override on supported systems |
| VIRTUAL_ENV | Active Python virtual environment, when activated |

```bash
printf '%s\n' "$HOME" "$PATH" "$SHELL"
id -un                         # actual effective username
ps -p "$$" -o comm=             # current shell process
locale
locale -a
```

## 3. Inspecting and managing variables — command by command

### 3.1 `printenv`

Displays exported environment variables only.

```bash
printenv
printenv HOME
printenv PATH LANG
printenv -0 | tr '\0' '\n'
printenv --help
printenv --version
```

GNU options: `-0, --null` uses NUL delimiters; `--help` prints help; `--version` prints version. A missing requested variable produces a nonzero exit status. Avoid sharing full output because it may contain credentials.

### 3.2 `env`

Displays the environment or executes a program with a modified environment, without changing the current shell.

| GNU option | Meaning |
|---|---|
| `-i`, `--ignore-environment` | Start with an empty environment |
| `-u NAME`, `--unset=NAME` | Remove a variable for the child |
| `-0`, `--null` | NUL-delimited output when printing |
| `-C DIR`, `--chdir=DIR` | Change child working directory |
| `-S STRING`, `--split-string=STRING` | Split arguments, useful in supported shebangs |
| `-v`, `--debug` | Show processing details |
| `--block-signal[=SIG]` | Block specified signals for child |
| `--default-signal[=SIG]` | Reset signal handling |
| `--ignore-signal[=SIG]` | Ignore specified signals |
| `--list-signal-handling` | Report nondefault signal handling |
| `--help`, `--version` | Help and version |

```bash
env
env LANG=C sort names.txt
env -u HTTP_PROXY -u http_proxy curl https://example.com
env -i PATH=/usr/bin:/bin HOME="$HOME" bash --noprofile --norc
env -C /tmp pwd
```

Some options require newer GNU coreutils. Check `env --help`. An empty environment can break applications requiring HOME, locale or session settings.

### 3.3 `export` (Bash builtin)

```bash
export APP_ENV=development
export APP_PORT=8000
export -p                   # display exported declarations
export -n APP_PORT          # remove export attribute, retain shell variable
export -f my_function       # export a Bash function to child Bash processes
```

`-p`: display exported names; `-n`: remove export attribute; `-f`: operate on functions; `--`: end options. Exported functions are Bash-specific and generally unnecessary.

### 3.4 `unset`, `readonly`, `declare`, `local`

```bash
unset APP_PORT
unset -v APP_ENV             # variable
unset -f my_function         # function
readonly APP_NAME=demo
readonly -p
declare -p APP_NAME
declare -x API_PORT=8000
declare -i count=10
count+=5
declare -a servers=(web1 web2)
declare -A ports=([http]=80 [https]=443)
printf '%s\n' "${servers[0]}" "${ports[https]}"
```

Bash `declare` options: `-a` indexed array, `-A` associative array, `-i` integer arithmetic, `-r` readonly, `-x` export, `-l` lowercase on assignment, `-u` uppercase on assignment, `-n` name reference, `-p` display declarations, `-f` functions, `-F` function names, `-g` global inside functions, `-t` trace attribute. Using `+` instead of `-` removes supported attributes. Arrays cannot be exported as ordinary environment arrays; serialize explicitly if required.

```bash
show_port() {
    local port=8080
    printf '%s\n' "$port"
}
show_port
```

`local` is for function scope; Bash local variables have dynamic scope. `readonly` prevents later assignment/unsetting in that shell, not in unrelated processes.

### 3.5 `set`, `shopt`, `getopts`

```bash
set                       # shell variables and functions; may expose secrets
set -o                    # shell option state
set +o                    # reusable shell option commands
set -u                    # error on most unset variable expansions
set +u
set -o pipefail            # pipeline failure status
set +o pipefail
set -x                    # execution tracing; can expose secrets!
set +x
set -- first second       # positional arguments
printf '%s\n' "$1" "$2"
shopt                     # Bash-specific options
shopt -s histappend
shopt -u histappend
shopt -q histappend
```

Other `set` flags: `-a` automatically export assigned variables, `-e` exit on certain failures (many exceptions), `-f` disable globbing, `-n` parse without executing, `-v` print input lines, `-C` noclobber, `-b` immediate job notifications, `-m` job control. `+` disables flags. `shopt -p` prints reusable settings, `-s` enables, `-u` disables, `-q` tests, `-o` limits to set -o options. Use `help set`, `help shopt`, `help getopts`.

## 4. Quoting, expansion and default values

```bash
name='Charles'
printf '%s\n' "$name"          # expands variable safely
printf '%s\n' '$name'          # literal text
printf '%s\n' "${name}_lab"     # braces separate name from suffix
```

| Expansion | Meaning |
|---|---|
| `${VAR:-default}` | Default when unset or empty |
| `${VAR-default}` | Default only when unset |
| `${VAR:=default}` | Assign default when unset or empty |
| `${VAR:?message}` | Error when unset or empty |
| `${VAR:+other}` | Substitute other when set and nonempty |
| `${#VAR}` | String length |
| `${VAR:0:3}` | Substring (Bash) |
| `${VAR#pattern}`, `${VAR##pattern}` | Remove shortest/longest matching prefix |
| `${VAR%pattern}`, `${VAR%%pattern}` | Remove shortest/longest matching suffix |
| `${VAR/old/new}`, `${VAR//old/new}` | Replace first/all pattern matches |
| `${VAR^^}`, `${VAR,,}` | Uppercase/lowercase (Bash) |

```bash
file=/var/log/audit/audit.log
printf '%s\n' "${file##*/}" "${file%/*}"
port=${APP_PORT:-8000}
: "${APP_NAME:=demo}"
```

Always quote expansions unless deliberate word splitting/globbing is required. `$(command)` captures stdout (trailing newlines removed); `$((expression))` evaluates arithmetic. Avoid `eval` on untrusted input.

## 5. Special shell variables

| Variable | Meaning |
|---|---|
| `$0` | Script/shell name |
| `$1` ... `${10}` | Positional arguments |
| `$#` | Number of arguments |
| `"$@"` | Each argument separately (preferred) |
| `"$*"` | Arguments joined using first IFS character |
| `$?` | Most recent command/pipeline status |
| `$$` | Invoking shell PID; Bash subshell semantics apply |
| `$BASHPID` | Actual current Bash process PID |
| `$!` | Most recent background job PID |
| `$-` | Current shell flags |
| `$RANDOM` | Bash pseudorandom integer, not cryptographic |
| `${PIPESTATUS[@]}` | Statuses of last foreground pipeline |
| `IFS` | Input field separator |
| `BASH_VERSION` | Bash version |
| `SHLVL` | Bash nesting level |

```bash
#!/usr/bin/env bash
printf 'Arguments: %s\n' "$#"
for arg in "$@"; do printf '<%s>\n' "$arg"; done
```

## 6. PATH — how Linux finds commands

```bash
printf '%s\n' "$PATH" | tr ':' '\n'
command -v python3
type -a python3
whereis python3
hash -r
```

Bash resolves aliases/functions/builtins and executable files according to its command lookup rules. PATH directories are searched left to right for external commands. A command containing `/` bypasses PATH searching.

```bash
mkdir -p "$HOME/.local/bin"
export PATH="$HOME/.local/bin:$PATH"    # prepend
export PATH="$PATH:/opt/tools/bin"      # append
```

For persistent user settings add to the appropriate startup file (section 7). Avoid duplicate entries:

```bash
case ":$PATH:" in
    *":$HOME/.local/bin:"*) ;;
    *) export PATH="$HOME/.local/bin:$PATH" ;;
esac
```

Never add `.` or empty PATH components to privileged users' PATH: an untrusted current directory could supply a malicious executable. Do not overwrite the entire PATH accidentally. `sudo` can use its own `secure_path`.

## 7. Configuration files and startup order

| File | Purpose |
|---|---|
| `/etc/environment` | System-wide login environment where supported by PAM or other readers; simple assignments, not shell scripts |
| `/etc/profile` | System-wide login shell initialization |
| `/etc/profile.d/*.sh` | Modular shell settings when sourced by /etc/profile |
| `/etc/bash.bashrc` | Debian/Ubuntu system interactive Bash configuration |
| `/etc/bashrc` | RHEL-family system Bash configuration, normally sourced by user .bashrc |
| `~/.bash_profile` | First-choice Bash login user configuration |
| `~/.bash_login` | Fallback login file |
| `~/.profile` | Final fallback login file |
| `~/.bashrc` | Interactive non-login Bash configuration |
| `~/.bash_logout` | Bash login shell exit commands |
| `~/.inputrc`, `/etc/inputrc` | Readline keyboard settings, not environment assignment files |
| `~/.config/environment.d/*.conf`, `/etc/environment.d/*.conf` | systemd user-manager environment configuration |
| `/etc/security/pam_env.conf` | PAM environment rules where pam_env is used |

Login Bash reads `/etc/profile`, then only the first readable user file among `.bash_profile`, `.bash_login`, `.profile`. Interactive non-login Bash reads `.bashrc` (and distro-specific system configuration through packaging or sourcing). Noninteractive Bash can read the file named by BASH_ENV; exceptions apply for privileged/remote invocation. A graphical login, cron job, system service or container need not read these files.

```bash
shopt -q login_shell && echo login || echo non-login
case $- in *i*) echo interactive;; *) echo noninteractive;; esac
```

### 7.1 Permanent settings for one user

Add to `~/.bashrc` for interactive non-login Bash, or to the appropriate login file for login sessions:

```bash
export EDITOR=vim
export PAGER=less
export PROJECT_HOME="$HOME/projects"
```

Reload the relevant trusted file with `source ~/.bashrc` (or `. ~/.bashrc`). On many distributions `.bash_profile` or `.profile` already sources `.bashrc`; inspect before adding duplicate sourcing. Use a fresh login for changes to login environment.

### 7.2 System-wide shell configuration without changing main files

Create `/etc/profile.d/90-local-tools.sh` using `sudoedit`:

```bash
export TOOLS_HOME=/opt/tools
case ":$PATH:" in
    *":$TOOLS_HOME/bin:"*) ;;
    *) export PATH="$TOOLS_HOME/bin:$PATH" ;;
esac
```

Make it root-owned and non-writable by ordinary users. Applies to shells that source it, not every daemon.

### 7.3 `/etc/environment`

Example contents (not Bash code):

```ini
EDITOR=vim
APP_REGION=local
```

Do not use `export`, command substitution or assume `$PATH`/`$HOME` expansion here. Log out and back in when appropriate. Its effect depends on the login mechanism; it is not a universal configuration source.

### 7.4 systemd environment.d

`~/.config/environment.d/50-local.conf`:

```ini
EDITOR=vim
MY_TOOLS=${HOME}/.local/bin
```

Supports limited documented variable expansion, not shell commands. Relevant to services launched by the systemd user manager; not necessarily existing terminals. Check `systemctl --user show-environment` and restart affected applications/services or start a fresh session.

## 8. Temporary versus permanent scope

```bash
APP_ENV=test python3 app.py       # one external command
export APP_ENV=test               # current shell and future children
( export APP_ENV=staging; env | grep '^APP_ENV=' ) # subshell only
unset APP_ENV
```

Editing a file does not update already-running processes. Use `source` only for trusted shell syntax. Restart/reload services as appropriate. A child shell started with `bash` is not the same as sourcing a script into the current shell.

## 9. systemd services and environment variables

System services do not normally inherit your interactive shell environment. Use a unit drop-in:

```bash
sudo systemctl edit myapp.service
```

```ini
[Service]
Environment="APP_ENV=production" "APP_PORT=8000"
EnvironmentFile=/etc/myapp/myapp.env
```

Example `/etc/myapp/myapp.env`:

```ini
APP_HOST=127.0.0.1
APP_PORT=8000
```

EnvironmentFile syntax is systemd-specific, not an arbitrary shell script. A leading `-` in `EnvironmentFile=-/path` makes a missing file nonfatal. EnvironmentFile values override Environment values of the same name. `UnsetEnvironment=NAME` removes a setting in final assembly. `PassEnvironment=` passes selected system-manager variables; user managers normally inherit their own environment.

```bash
sudo systemctl daemon-reload
sudo systemctl restart myapp.service
sudo systemctl status myapp.service
sudo journalctl -u myapp.service -n 30
systemctl cat myapp.service
```

`systemctl show -p Environment myapp.service` shows configured Environment properties (not necessarily the complete final process environment). Avoid displaying secrets. Prefer systemd `LoadCredential=` and application support for reading credential files rather than sensitive environment variables.

## 10. sudo, su, SSH and cron

```bash
sudo -i                 # target user's login-like environment
sudo -s                 # shell, subject to sudo policy
sudo -u nobody id
su - username           # login shell for target user
sudo visudo             # safe sudoers editing
```

sudo usually resets much of the environment (`env_reset`) and may replace PATH (`secure_path`). `sudo -E` requests preservation, subject to policy; `--preserve-env=NAME` requests selected variables. Do not broadly preserve untrusted variables for privileged commands. `sudoers` supports `env_keep`, `env_check`, `env_delete` and `secure_path`. Use `visudo -f /etc/sudoers.d/local` for approved drop-ins.

SSH client `SendEnv` and server `AcceptEnv` cooperate to pass selected variables; default policy varies. Avoid allowing dangerous variables indiscriminately. A remote command may run with a different PATH from an interactive login.

Cron uses a limited environment. Example user crontab (`crontab -e`):

```cron
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
MAILTO=""
0 2 * * * /home/user/scripts/backup.sh
```

Use absolute paths; do not assume `.bashrc` is loaded. Crontab environment assignment is not ordinary shell expansion. Replace example paths with real paths.

## 11. Application configuration: Python, Django, FastAPI and Node.js

Python:

```python
import os
port = int(os.getenv('APP_PORT', '8000'))
mode = os.environ.get('APP_ENV', 'development')
```

Django settings example:

```python
import os
SECRET_KEY = os.environ['DJANGO_SECRET_KEY']
DEBUG = os.getenv('DJANGO_DEBUG', 'false').lower() == 'true'
```

FastAPI can read settings through `os.environ` or a settings library. Node.js:

```javascript
const port = Number(process.env.PORT ?? '3000');
if (!Number.isInteger(port) || port < 1 || port > 65535) {
  throw new Error('Invalid PORT');
}
```

Modern Node versions support `node --env-file=.env app.js`; verify with `node --help`. Python does not automatically read `.env`; use a suitable library such as python-dotenv or pydantic-settings if desired. `.env` syntax and precedence vary by loader. Never source an untrusted `.env` as Bash.

```dotenv
APP_ENV=development
APP_PORT=8000
DB_HOST=localhost
DB_PORT=3306
DB_NAME=demo
```

MariaDB, PostgreSQL, MongoDB and Redis connection variables are application conventions, not universally recognized by all drivers. Configure the application's driver explicitly. Use separate development and production settings, validate values and fail clearly if required values are missing.

## 12. Docker and Compose

```bash
docker run --rm -e APP_ENV=dev alpine printenv APP_ENV
docker run --rm --env-file ./app.env alpine printenv APP_ENV
```

Dockerfile `ENV` persists in image configuration; `ARG` is mainly a build-time variable. Neither is appropriate for build secrets; use BuildKit secret mounts. Runtime settings can override image ENV.

Compose example:

```yaml
services:
  app:
    image: myapp:local
    env_file:
      - ./app.env
    environment:
      APP_PORT: "${APP_PORT:-8000}"
```

Compose project `.env` is primarily for interpolation; it is not automatically injected into containers unless referenced through `environment` or `env_file`. `environment` overrides `env_file` for the same key. `docker compose config` may reveal resolved secrets. Recreate containers to apply changed runtime environment values.

## 13. Kubernetes

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  DB_HOST: mariadb-service
---
apiVersion: v1
kind: Pod
metadata:
  name: demo-app
spec:
  containers:
    - name: app
      image: myapp:local
      envFrom:
        - configMapRef:
            name: app-config
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
```

Create the referenced Secret securely before deployment. Kubernetes Secrets are not automatically encrypted at rest just because their values are base64-encoded; configure encryption and RBAC. Prefer mounted secret files when applications support them. Environment values sourced from ConfigMaps or Secrets do not update in a running container; recreate pods or roll out a deployment. Mounted volume updates behave differently.

```bash
kubectl get configmaps
kubectl describe configmap app-config
kubectl rollout restart deployment/myapp
```

## 14. Environment variables and security

- Environment variables are configuration, not a secret vault. They may appear in process inspection, crash reports, debugging logs, container metadata or inherited subprocesses.
- Do not commit `.env` with real secrets. Add `.env` to `.gitignore`, provide a `.env.example` with placeholders and rotate any exposed credentials.
- `chmod 600 .env` limits file access but does not protect secrets after they are loaded into process environments.
- Avoid privileged use of untrusted `PATH`, `LD_PRELOAD`, `LD_LIBRARY_PATH`, `BASH_ENV` and similar variables. Secure-execution modes may ignore or strip them.
- `set -x`, `env`, `printenv`, `ps e` and `docker inspect` can disclose secrets. Do not publish their output unredacted.
- Use a dedicated service account, least privilege and credential files or a secret manager.
- Environment variables such as USER are not authentication evidence; use `id` and OS permissions.

## 15. Monitoring and troubleshooting

```bash
printenv APP_ENV
# Distinguish absent from empty in Bash:
if [[ -v APP_ENV ]]; then echo set; else echo unset; fi
# Check export attribute and value (only nonsensitive settings):
declare -p APP_ENV
# Check command resolution:
type -a python3
# Check current shell and login type:
ps -p "$$" -o pid,ppid,comm,args
shopt -q login_shell && echo login
```

Linux exposes the initial exec-time environment of a process through `/proc/PID/environ`, subject to permissions. It may not reflect later changes made inside that process. For your own lab process, to view names without values:

```bash
tr '\0' '\n' < /proc/$$/environ | cut -d= -f1
```

The name-only pipeline assumes values contain no embedded newlines; do not use it as a guaranteed secret-redaction mechanism. Avoid inspecting unrelated users' processes. For service failures check the unit configuration, environment file permissions, service user, logs and whether the application was restarted.

## 16. Locale, proxies, prompts and other useful settings

```bash
LC_ALL=C sort names.txt             # predictable byte-oriented collation
TZ=Africa/Douala date               # process-local timezone
export EDITOR=nano
export http_proxy=http://proxy.example:3128
export https_proxy=http://proxy.example:3128
export no_proxy=localhost,127.0.0.1,.example.internal
unset http_proxy https_proxy no_proxy
```

Proxy case sensitivity and no_proxy matching differ by program. curl deliberately does not accept uppercase HTTP_PROXY for HTTP. For persistent OS timezone on systemd systems use `timedatectl`; changing TZ is not the same thing.

Bash prompt example in `.bashrc`:

```bash
PS1='\[\e[1;32m\]\u@\h\[\e[0m\]:\[\e[1;36m\]\w\[\e[0m\]\$ '
HISTSIZE=5000
HISTFILESIZE=10000
shopt -s histappend
```

`\u` username, `\h` short hostname, `\w` working directory, `\$` prompt marker. Wrap nonprinting color sequences in `\[` and `\]` so Readline calculates width correctly. Never treat history settings as a way to securely hide credentials.

## 17. Practical lab

1. Open Bash, set `LAB_VAR=hello`, and run `bash -c 'printf "%s\n" "${LAB_VAR:-missing}"'`. Observe missing.
2. Run `export LAB_VAR` and repeat. Observe hello.
3. Run `env LAB_VAR=temporary bash -c 'echo "$LAB_VAR"'`. Check the parent still contains hello.
4. Create an executable in `~/.local/bin` using a trusted editor with `#!/usr/bin/env bash` and `echo hello`; use `chmod u+x` and add the directory to PATH. Verify `command -v`.
5. Add a harmless variable to `.bashrc`, source it and verify with `printenv`.
6. Test `env -i PATH=/usr/bin:/bin printenv` and compare with your normal environment.
7. Remove the lab settings and use `unset LAB_VAR`.

## 18. Quick reference and manuals

```bash
help export
help declare
help unset
help readonly
help local
help set
help shopt
man bash
man env
man printenv
man 7 environ
man 5 environment.d
man 5 systemd.exec
man 5 sudoers
man 5 pam_env.conf
man 5 crontab
```

References: GNU Bash manual (https://www.gnu.org/software/bash/manual/), GNU Coreutils manual (https://www.gnu.org/software/coreutils/manual/), systemd manuals (https://www.freedesktop.org/software/systemd/man/), Docker documentation (https://docs.docker.com/), Kubernetes documentation (https://kubernetes.io/docs/).

Version note: this guide covers common GNU/Linux and Bash behavior and extensive practical options, not every release-specific flag. WSL distributions may differ in PAM login behavior, systemd availability and inherited Windows PATH entries. Check local manuals before changing system-wide settings.
