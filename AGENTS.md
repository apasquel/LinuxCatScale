# Linux CatScale - Agent Ramp-Up Guide

This file captures the essential, non-obvious information an agent needs to work
with this repo without guessing. Every line below answers "Would an agent likely
miss this without help?" — if not, it's omitted.

## Quick Start

- **Run collection:** `chmod +x ./Cat-Scale.sh && sudo ./Cat-Scale.sh`
- **Run extraction:** `chmod +x ./Extract-Cat-Scale.sh && sudo ./Extract-Cat-Scale.sh`
- Both scripts **must** be run as root/sudo. The `amiroot` function will exit
  otherwise.

## CLI Flags (passed to `Cat-Scale.sh`)

| Flag | Meaning |
|------|---------|
| `-a` | Verify all installed packages. **Only use when connected to the internet** — it runs `dpkg -V` or `rpm -qVa` which may hang without connectivity. |
| `-d OUTDIR` | Override output directory (default: `catscale_out`). **Note:** the script exits if this directory already exists. |
| `-f OUTFILE` | Name of the resultant archive (`.tar.gz` appended by script). Overrides the default `catscale_<hostname>-<dtg>`. |
| `-o OUTROOT` | Root directory for output (default: `$(pwd)`). |
| `-p OUTFILE_PREFIX` | Prefix for archive file (default: `catscale_`). |
| `-h` | Show usage/help and exit. |

## Directory Layout (created by Cat-Scale.sh)

```
catscale_out/
  Process_and_Network/
  Logs/
  System_Info/
  Persistence/
  User_Files/
  Misc/
  Docker/       (populated if Docker is installed)
  Podman/       (populated if Podman is installed)
  Virsh/        (populated if Virsh is installed)
```

## OS Detection & Branching

The script auto-detects the OS family and runs distro-appropriate functions:

- `debian` / `ubuntu` / `linuxmint` / `elementary` / `kali` / `parrot` → GNU path
- `rhel` / `centos` / `fedora` / `rocky` / `almalinux` / `oraclelinux` / `scientific` → RHEL path
- `solaris` → Solaris path
- `*` (unknown) → falls back to GNU methods with a warning

## Known Gotchas

- **Output dir cannot already exist** — the script `exit`s if `catscale_out` is already present. Remove or choose a different `-d` value.
- **Extraction requires `rename`** — `Extract-Cat-Scale.sh` checks for `rename` and exits if missing (`apt install rename` on Debian/Ubuntu).
- **`-a` flag needs internet** — verifying all packages runs `dpkg -V` / `rpm -qVa`; without network this can hang or fail silently.
- **Docker/Podman/Virsh collection is best-effit** — if those binaries aren't installed, those directories remain empty; no error is produced.
- **`find -L` is used for exe links** — some paths may fail silently if permissions are lacking; output files may be empty.
- **Timeline generation can be slow** — `get_find_timeline` runs `find / -xdev ... stat ...` which scans the entire filesystem.

## Extraction Notes

- The extraction script expects tar archives produced by `Cat-Scale.sh` with the naming format `Hostname-YYMMDD-HHMM.tar.gz`.
- It strips 2 component directories from the tar (`--strip-components=2`) and extracts into `extracted/<name>/`.
- Special handling for `var-log.tar.gz` and `var-adm.tar.gz` — they are gunzipped after extraction if containing `.gz` files.
- `.ssh` folders have dots removed from filenames via `rename 's/\.//g'`.
- If `cron-folder.tar.gz` exists, it's extracted with `--strip-components=4`.

## File Naming Convention

Archives are named: `catscale_<OUTFILE_PREFIX><Hostname>-<YYYYMMDD-HHMM>.tar.gz`
- Default prefix: `catscale_`
- Default outfile: `<short hostname>-<date>`, e.g. `myhost-250615-1430`