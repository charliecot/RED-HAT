# Linux `column` and `reset` — Reference Guide

For Ubuntu, Debian, Fedora, RHEL, Rocky Linux, AlmaLinux and WSL. Examples use Bash and util-linux/ncurses implementations. Newer flags may not exist on older distributions.

## 1. column: format text

`column [options] [file ...]` reads files or standard input and displays aligned text. It does not edit the source file. It is not a full CSV parser (quoted commas are not understood as CSV quoting).

### Installation and discovery

```bash
command -v column
column --version
column --help
man column
# Ubuntu/Debian, on releases packaging it separately:
sudo apt install bsdextrautils
# Fedora/RHEL family: discover package for your release
 dnf provides '*/column'
```

### Three modes

```bash
printf '%s\n' apple banana orange mango | column
printf '%s\n' apple banana orange mango | column -x
printf 'NAME PORT\nnginx 80\nssh 22\n' | column -t
```

Default packs entries down columns; `-x` packs across rows; `-t` treats each input line as a record. The last example produces:

```text
NAME   PORT
nginx  80
ssh    22
```

### Options reference

The following covers the upstream util-linux manual, including recent features. Use local help to verify availability.

| Option | Purpose |
|---|---|
| `-t, --table` | Align fields as a table |
| `-x, --fillrows` | Fill horizontally first |
| `-s, --separator CHARS` | Choose input delimiter characters (`--input-separator` on newer releases) |
| `-o, --output-separator STRING` | Customize gaps in table output |
| `-c, --output-width N` | Set desired display width; 0 means unlimited on supporting releases |
| `-S, --use-spaces N` | Use spaces instead of tabs outside table mode |
| `-L, --keep-empty-lines` | Retain blank lines; older name `--table-empty-lines` |
| `-N, --table-columns NAMES` | Add named headings |
| `-d, --table-noheadings` | Suppress headings |
| `-K, --table-header-as-columns` | Treat first record as headings |
| `-e, --table-header-repeat` | Repeat headings on pages |
| `-l, --table-columns-limit N` | Keep at most N fields; final field receives remaining data |
| `-R, --table-right COLS` | Align selected fields to the right |
| `-T, --table-truncate COLS` | Permit shortening long cells |
| `-E, --table-noextreme COLS` | Exclude exceptionally long values from width estimation |
| `-W, --table-wrap COLS` | Allow multiline cells |
| `--wrap-separator STRING` | Break wrapped cells at a chosen string |
| `-H, --table-hide COLS` | Suppress selected fields |
| `-O, --table-order COLS` | Rearrange displayed fields |
| `-m, --table-maxout` | Expand table to available width |
| `--table-minout` | Avoid padding the last field; incompatible with maxout |
| `-J, --json` | Emit JSON with named columns |
| `-n, --table-name NAME` | Set JSON table name |
| `-C, --table-column ATTRS` | Define an individual field using attributes |
| `-r, --tree COL` | Display hierarchy in selected field |
| `-i, --tree-id COL` | Identify node ID field |
| `-p, --tree-parent COL` | Identify parent ID field |
| `--color[=WHEN]` | Color mode: auto, always, never |
| `--table-colorscheme NAME` | Select a color scheme |
| `-h, --help` | Show usage |
| `-V, --version` | Show version |

Column selectors normally use positions starting at 1 or names defined by `-N`. Newer versions accept ranges, 0 for all, and -1 for the last visible column. Quote delimiters and strings containing spaces.

### Practical examples in option order

```bash
# Input delimiter: colon
column -t -s ':' /etc/passwd
# Only username, UID, shell
cut -d: -f1,3,7 /etc/passwd | column -t -s ':' -N USER,UID,SHELL -R UID
# Comma-separated simple data (not general CSV)
printf 'nginx,80\nssh,22\n' | column -t -s ',' -o ' | ' -N SERVICE,PORT
# Width, wrapping and truncation
printf 'ssh Secure remote access to servers\n' | column -t -l 2 -N SERVICE,DESCRIPTION -c 35 -W 2
printf 'ssh Secure remote access to servers\n' | column -t -l 2 -N SERVICE,DESCRIPTION -c 25 -T 2
# Existing headings (newer release)
printf 'SERVICE PORT\nssh 22\n' | column -t -K
# Hide and reorder
printf 'ssh 22 tcp\n' | column -t -N SERVICE,PORT,PROTO -H PROTO -O PORT,SERVICE
# JSON
printf 'ssh 22\nnginx 80\n' | column -t -J -N SERVICE,PORT -n services
# Tree: ID, parent ID, label
printf '1 0 server\n2 1 nginx\n3 1 database\n4 2 website\n' | column -t -r 3 -i 1 -p 2
```

### Advanced per-column attributes (`-C`)

Repeat `-C` once per field; do not mix with `-N`.

| Attribute | Meaning |
|---|---|
| `name=TEXT` | Heading |
| `right` | Right alignment |
| `width=N` | Preferred width |
| `strictwidth` | Enforce width as minimum, subject to available space |
| `trunc` | Allow shortening |
| `wrap` | Allow multiline text |
| `wrapnl`, `wrapzero` | Break at newline or NUL within cell data |
| `noextremes` | Ignore unusually wide cells during sizing |
| `hidden` | Hide field |
| `tree` | Hierarchy field |
| `json=TYPE` | JSON data type: string, number, float, boolean, array-string, array-number |
| `color=NAME`, `headercolor=NAME` | Set cell or heading color |
| `colorkey=KEY`, `headercolorkey=KEY` | Look up colors in scheme |

```bash
printf 'ssh 22\nnginx 80\n' | column -t -C name=SERVICE,color=green -C name=PORT,right --color=always
printf 'ssh 22\n' | column -t -J -C name=service -C name=port,json=number
```

Recent color support uses `/etc/terminal-colors.d/` and `~/.config/terminal-colors.d/`. Check `man terminal-colors.d`. `COLUMNS` may supply screen width; `NO_COLOR` disables implicit colors on supporting releases.

### System administration examples

```bash
# Storage configuration: display only, no modification
awk '!/^\s*#/ && NF' /etc/fstab | column -t -N SOURCE,TARGET,TYPE,OPTIONS,DUMP,PASS -R 5,6
# Local hostname mappings
awk '!/^\s*#/ && NF' /etc/hosts | column -t
# Environment variables (avoid exposing secrets)
printf 'PATH=%s\nHOME=%s\nTERM=%s\n' "$PATH" "$HOME" "$TERM" | column -t -s '=' -l 2
# Save a report, NOT over the input file
column -t -s ':' /etc/passwd > "$HOME/passwd-report.txt"
```

`lsblk`, `ss`, `ps` and `df` already have formatting options; prefer their native structured output for scripts. Do not parse aligned display output when JSON or stable delimiters are available.

## 2. reset: recover your terminal

`reset [options] [terminal-type]` reinitializes terminal settings using ncurses terminal information. It can restore keyboard echo, normal line handling and display state after an application crashes. It does not restart Linux, erase files or reset your Bash environment.

```bash
reset
reset -Q
reset -V
man reset
```

Ubuntu/Debian package: `ncurses-bin`; Fedora/RHEL family: usually `ncurses` (verify with `dnf provides '*/reset'`).

### Options (ncurses tset/reset)

| Option | Meaning |
|---|---|
| `-c` | Configure terminal modes and control keys |
| `-w` | Update terminal dimensions using available terminal information |
| `-e CH` | Choose erase key |
| `-i CH` | Choose interrupt key |
| `-k CH` | Choose line-kill key |
| `-I` | Skip terminal initialization sequences |
| `-Q` | Suppress control-key reports |
| `-q` | Report terminal type without initializing |
| `-r` | Report terminal type to stderr |
| `-s` | Emit shell commands for TERM setup |
| `-m MAPPING` | Map older port types/speeds to terminal types |
| `-V` | Print ncurses version |

When neither `-c` nor `-w` is supplied, both are assumed in the documented ncurses implementation. `^C`, `^U`, `^?` are caret notation for control characters, not literal key presses.

```bash
reset -e '^?' -i '^C' -k '^U'
reset -q
# Legacy mapping example (usually unnecessary today)
tset -m 'dialup:vt100' -q
```

### Related commands and keyboard shortcuts

| Command/key | Use |
|---|---|
| `clear` | Clear terminal display (may also clear scrollback) |
| Ctrl+L | Redraw/clear the screen in Bash Readline |
| `reset` | Restore terminal modes and display |
| `stty sane` | Restore normal terminal driver settings |
| `stty -a` | Inspect terminal driver settings |
| `stty echo` | Reenable visible typing |
| `stty size` | Read rows and columns |
| `tput reset` | Reset using terminal capabilities |
| Ctrl+S / Ctrl+Q | Pause/resume output when software flow control is enabled |
| Ctrl+C | Interrupt foreground job under normal terminal settings |
| Ctrl+J | Send line feed; can help submit a command when Enter is broken |
| `tty` | Show terminal device |
| `printf '%s\n' "$TERM"` | Inspect terminal type |
| `infocmp` | Inspect terminal capability description |

### Recovery procedure

1. If output appears frozen, press Ctrl+Q.
2. If a foreground program is still running, try Ctrl+C (may interrupt its work).
3. If typing is invisible, type `reset` blindly and press Enter; try Ctrl+J if Enter fails.
4. If keyboard modes are still wrong, try `stty sane` followed by `reset`.
5. If necessary, open another terminal. Do not reboot just to repair display corruption.

### Safe terminal-mode demonstration

```bash
# Save your current settings before experimenting
saved=$(stty -g)
stty -echo
# Type the following command even though you cannot see it:
stty "$saved"
```

If you lose the saved settings, use `stty sane`. Do not display arbitrary binary files with `cat`; use `file`, `od` or `xxd` instead. Do not arbitrarily set TERM to xterm-256color unless it matches your terminal emulator.

## References

- util-linux column manual: https://man7.org/linux/man-pages/man1/column.1.html (upstream development version; some flags are newer than distribution packages)
- ncurses reset/tset manual: https://manpages.debian.org/trixie/ncurses-bin/reset.1.en.html
- Local documentation: `man column`, `man reset`, `man stty`, `man tput`, `man terminfo`, `column --help`.
