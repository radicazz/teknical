**Purpose**
- Write safe, portable scripts for Technicolor/TG789 class devices.
- Default to BusyBox/POSIX `sh`; avoid Bash‑only features.
- As much device info as possible should come from `uci` config or other system queries.
- Each script must have a matching sidecar doc (`script-name.md`) created/updated from `script-doc-template.md`.

**Shell Standard**
- Start with strict mode: `set -eu` (guard `pipefail`).
- Quote variables; avoid arrays and process substitution.
- Prefer built‑ins and BusyBox tools; avoid external deps.

**Safety & Idempotence**
- Require root for config tasks: exit if `id -u != 0`.
- Verify required tools up front (`uci`, `sed`, `awk`, `grep`, `date`, etc.).
- Create recoverable backups before editing system files.
- Provide `--dry-run` and `--no-reload`; keep changes read‑only until validation passes.
- Fail fast on invalid input; never delete user data.

**Validation & Constraints**
- Enforce domain rules (e.g., SSID length, WPA passphrase ≥ 8).
- Discover topology via `uci`; do not hardcode section names.
- Mask secrets in logs; print only redacted values.

**Structure & Logging**
- Split into `parse → validate → apply → reload` functions.
- Small, focused functions; consistent naming.
- Minimal, clear logs: `log`, `warn`, `err` helpers.

**Service Reloads**
- Reload/restart only relevant services and only if not `--no-reload`.

**Checklist (do these for every script)**
- POSIX `sh` compatible; no Bash‑only syntax.
- Root check + tool checks at start.
- Side effects guarded behind `--dry-run` and after validation.
- Backups created before any write.
- Inputs validated; secrets masked; clear errors.
- Uses `uci` for discovery; handles missing/unsupported sections gracefully.
- Logs are concise; functions are modular.
- Sidecar doc `script-name.md` created/updated using the template.

**Snippets**
- Strict mode and guards:
```
# POSIX sh
set -eu
# Guard pipefail (only where available)
if (set -o pipefail) 2>/dev/null; then set -o pipefail; fi
```

- Root and tool checks:
```
[ "$(id -u)" -eq 0 ] || { echo "error: root required" >&2; exit 1; }
need() { command -v "$1" >/dev/null 2>&1 || { echo "error: missing $1" >&2; exit 1; }; }
for x in uci sed awk grep date; do need "$x"; done
```

- Logging helpers:
```
log()  { printf '%s\n' "$*"; }
warn() { printf 'warn: %s\n' "$*" >&2; }
err()  { printf 'error: %s\n' "$*" >&2; exit 1; }
```

- Skeleton flow:
```
DRY_RUN=0; NO_RELOAD=0
parse_args() {
  while [ "$#" -gt 0 ]; do
    case "$1" in
      --dry-run) DRY_RUN=1;;
      --no-reload) NO_RELOAD=1;;
      -h|--help) usage; exit 0;;
      --) shift; break;;
      *) err "unknown option: $1";;
    esac; shift
  done
}

validate() { :; }
apply_changes() {
  [ "$DRY_RUN" -eq 1 ] && return 0
  # uci set ...; uci commit ...
}
reload_services() {
  [ "$NO_RELOAD" -eq 1 ] && return 0
  # /etc/init.d/network reload
}

main() {
  parse_args "$@"
  validate
  apply_changes
  reload_services
}
main "$@"
```

