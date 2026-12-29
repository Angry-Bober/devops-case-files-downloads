# DCF technical reference

Volume 1 / 0.4.1 / [Case workflow](case-workflow.md) / [Installation](install.md)

## Operating boundary

Use one ordinary account on a dedicated, disposable Ubuntu Server 26.04 x86-64 VM. Start with 2 vCPUs, 4 GiB RAM and a 20 GiB disk. Use a standard Ubuntu installation with Bash, systemd and Python 3.11 or later. Keep a clean VM snapshot. Windows VirtualBox 7.2.6 and KVM guests were qualified with v0.4.1; see [compatibility](compatibility.md). Proxmox is optional. Readers do not need a separate physical server.

The environment guard checks virtualization, architecture, distribution and known shared mounts. It rejects physical installations, WSL and nested container environments. Provider recognition is only a prerequisite. Detection alone does not establish support for a particular hypervisor. Never expose personal data, host directories or a host container socket. A VM check cannot establish that the guest contains no valuable data.

## Installation lifecycle

Run these commands separately from the verified, extracted release directory in Ubuntu. Select one operation. Read the [setup guide](install.md) before provisioning.

| Operation | Purpose and limits |
| --- | --- |
| `./install.sh --check` | Check internal release hashes and catalog. Verify the archive itself separately against a trusted digest. |
| `./install.sh --preflight` | Inspect guest prerequisites and missing packages without provisioning. A successful inspection can still report missing packages. |
| `./install.sh` | Authorize a disposable guest, approve missing packages and the pinned image, then install and check the launcher. Allow network access for first provisioning. |
| `./install.sh --offline` | Install using existing authorization, dependencies and image. Missing resources require a connected provisioning run. |
| `./install.sh --uninstall` | After stopping the case, confirm removal of this installation and launcher. Progress, packages, authorization, cached image and extracted directory remain. |

The installer checks for active work, path conflicts, the user service, container names, rootless operation and bounded temporary storage. A failed operation may leave approved dependencies or an image in place. Preserve errors. Resolve the specific conflict and retry from the same verified release. Do not mix extracted versions. If an older launcher blocks installation, verify its origin and keep the previous archive before using that version's own uninstaller. Automatic in-place upgrades and rollback are not qualified.

## CLI contract

Use `dcf --help` for the command list and `dcf verify --help` for a single command. Replace the sample ID with the incident you chose.

| Command | What it reads or changes |
| --- | --- |
| `dcf --version` | Identify the launcher selected by the shell. Compare with the archive version. |
| `dcf welcome` | Show orientation and common commands. |
| `dcf list` | Display the catalog by permanent ID. |
| `dcf info DCF-LIN-001` | Show difficulty, objective, environment, resources and workspace. |
| `dcf doctor` | Check catalog, operator, VM and writable home. Report the session. |
| `dcf doctor --offline` | Additionally validate release files and probe the local container runtime. |
| `dcf start DCF-LIN-001` | Create one owned workspace and prepare the selected failure. |
| `dcf status` | Report the active ID and path or `Inactive`. |
| `dcf shell` | Enter the active case's owned container interactively. Return with `exit`. |
| `dcf hint`, `dcf hint 2` | Advance or request a specific clue numbered 1 through 3. |
| `dcf verify` | Evaluate current conditions. A full pass attempts to record completion. |
| `dcf progress` | Read historical completions in teaching order and report active or suggested work. |
| `dcf reset --yes` | Remove current resources and recreate the incident. Previous edits are lost even if recreation fails. |
| `dcf stop --yes` | Remove owned case resources. A repeated stop reports `Inactive`. |

For `dcf verify`, exit code 0 means the checks passed, 1 means at least one check failed, and 2 indicates a usage or handled operational error. Unexpected crashes require investigation. Check `echo $?` immediately after verification. A progress write warning can accompany code 0. Confirm history independently with `dcf progress`. An automated baseline must check the intended failing conditions, not just any nonzero code.

## How a case runs

1. `engine/catalog.py` discovers definitions in `labs/linux/`. The metadata describes the incident, setup plan and checks. `engine/release.py` defines the distribution allowlist, version, runtime pin and teaching order.
2. `engine/dcf.py` validates the operator and locks the home directory during a session command. A second command can encounter a busy lock while an interactive shell remains open.
3. Start checks for conflicts, creates a private directory and records a per-run token. The backend builds only the requested incident. The installed catalog is available even when no incident is active.
4. Verification evaluates the current state independently of completion history. Check both recovery and preservation. For example, 001 checks link selection, readable content and both original files. Its access check depends on selection, so one bad selection can produce two failures.
5. Cleanup checks workspace ownership and permitted entries before removing managed resources. Container removal also checks ownership. Treat a cleanup refusal as a request to investigate.

| Backend | Cases | Isolation and diagnostic scope |
| --- | --- | --- |
| Guest files | 001, 003 | Dedicated home directories. Inspect links or import records. The VM is the outer boundary. |
| User systemd | 004 | A user unit serves loopback port 18764. Check active state, persistent enablement and the returned label separately. |
| Rootless Podman | 002, 005, 006, 007 through 015 | Twelve cases share a cached image. Investigate inside the case shell. Identity, resolver and bounded storage changes belong inside the relevant container. |

## State and recovery

| Location in the guest | Role |
| --- | --- |
| `/etc/dcf-disposable` | Authorization bound to this machine and operator. Never create it by hand. |
| `~/.local/bin/dcf` | Installed launcher. Check with `command -v dcf`. |
| `~/.local/share/dcf-0.4.1/` | Installed release with `SHA256SUMS` and local image receipt `.dcf-install`. |
| `~/.dcf-active.json` | Session state used for resuming and ownership checks. |
| `.dcf-owner` inside the workspace | Links the workspace to its run. Preserve it. |
| `~/.dcf-progress-v1.json` | Completion IDs saved by atomic replacement. May be absent before first success. |

| Symptom | First action | Why |
| --- | --- | --- |
| PowerShell rejects `&&` or cannot find `sha256sum` | Open the Ubuntu VM console and sign in. | The installation blocks use Bash. |
| `dcf` missing after installation | Start a new login or use the PATH export from setup. Run `hash -r` and `command -v dcf`. | The current shell may have a stale search path. |
| Another lab is active | Run `dcf status`, then resume or deliberately stop it. | Only one incident can own the session. |
| Container name already in use | Inspect `podman ps -a` as the operator. Preserve unknown containers. | A name alone does not establish ownership. |
| Installed image mismatch | Record the version and `podman images`. Recover the exact approved image or use a clean VM. | Retagging or editing the receipt would invalidate the integrity check. |
| User service unavailable | Use a normal login and check `systemctl --user is-active default.target`. | A user service needs a working user manager. |
| Unexpected file blocks stop | Inspect the reported location with `ls -la`. Move only known personal notes out. | Cleanup refuses unrelated entries. |

For an unresolved error, record the version, case ID, command, last successful step, exit code and redacted error. Keep private logs out of public issues. Never send passwords, keys, authorization records or raw session tokens.
