# tek-opkg-fix

## Purpose
- Diagnose failing `opkg update` runs on factory TG789 firmware and bootstrap minimal TLS support (libustream + CA bundle) so feeds can refresh again.

## Usage
- `tek-opkg-fix` — run diagnostics, attempt `opkg update`, fix TLS stack if needed, and retry.
- `tek-opkg-fix --dry-run` — show detections and intended remediation steps without downloading or installing anything.
- `tek-opkg-fix --repo http://mirror/` — point at a specific feed root (defaults to the first/base feed in `opkg.conf`).

## Options
- `--repo URL` — override the feed URL used when side-loading packages; must end at the feed directory that hosts `Packages.gz`.
- `--workdir DIR` — reuse a specific staging directory (defaults to a new mktemp path under `/tmp`).
- `--dry-run` — collect info and explain planned actions only; no downloads, installs, or `opkg update` calls.
- `--no-reload` — reserved for consistency with other scripts (no services are reloaded today).
- `-h, --help` — print a usage summary.

## Requirements
- Root access (`id -u` must be 0).
- BusyBox `/bin/sh`, `opkg`, `wget` or `curl`, `awk`, `sed`, `grep`, `head`, `tail`, `tr`, `uname`, and `gzip` for unpacking `Packages.gz`.
- Working `mktemp` and writable `/tmp` (or a user-supplied `--workdir`).
- Internet reachability to the configured OpenWrt feed over HTTP at minimum.

## Safety
- No system files are edited; only `/tmp` (or `--workdir`) is used for staging downloads.
- `--dry-run` avoids all mutations, including `opkg update`.
- Feed URLs and target packages are validated before attempting installations.
- Side-loaded `.ipk` files are installed with `opkg --force-reinstall` so version mismatches surface cleanly.

## Behavior
- Collects release, kernel, architecture, and libustream inventory for context.
- Runs `opkg update`; if it succeeds the script exits after reporting success.
- On failure, discovers the base feed URL, selects the TLS flavor (openssl/polarssl/mbedtls) based on installed libs, downloads `Packages.gz`, and side-loads `libustream-<flavor>` plus `ca-certificates` as needed.
- Retries `opkg update` and reports whether the remediation restored feed access.
- Temporary files are removed on exit unless `--dry-run` or a custom `--workdir` is used.

## Pitfalls
- Feed mirrors that enforce HTTPS without HTTP fallback still require functioning TLS; provide a known-good `--repo` if needed.
- Firmware images missing both `wget` and `curl` cannot be repaired automatically; install one manually first.
- If other dependencies (e.g., DNS, clock drift) break TLS, additional manual steps may be required.

## Recovery
- Retrying `tek-opkg-fix --dry-run` shows planned actions without touching the system.
- Manually remove staged files by deleting the chosen `--workdir` (defaults to `/tmp/tek-opkg-fix.*`).
- Reinstall packages via `opkg install --force-reinstall <ipk>` using the files saved in the workdir if you want to replay the repair.

## Improvements
- Add detection for clock skew and offer NTP sync before retrying downloads.
- Cache known-good mirror URLs for older Technicolor firmware revisions.
- Offer optional bundle installation of `openssl-util` or `libmbedtls` when absent.

## Changelog
- 2024-05-13: Initial version to bootstrap libustream and restore `opkg update`.
