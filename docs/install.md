# DevOps Case Files 0.4.1 · Reader setup

## Install once in a dedicated Ubuntu Server VM

Use a disposable Ubuntu Server 26.04 LTS x86-64 virtual machine. A VM
is a separate computer running inside your computer. Use a standard
installation with a local user, system Python 3.11+, Bash and systemd.
For Windows, follow [the VirtualBox setup guide](virtualbox-windows.md).
For Linux, use a dedicated KVM guest; see [qualified platforms](compatibility.md).
Start with 2 virtual CPUs, 4 GiB RAM and a 20 GiB virtual disk. Reserve at
least 1 GiB usable RAM and 1 GiB free in your home filesystem. Packages
also need free space on the system disk.

An existing guest is suitable only if it can be discarded in full. Keep
personal data, host folders, clipboard sharing, external devices and
runtime sockets out of it. Never install on a physical host, a shared
server, WSL or a container. Do not mix the package with a preinstalled
appliance. Save a clean VM snapshot before setup. WSL2 and physical Linux
are not supported. The Windows VirtualBox qualification was performed on
VirtualBox 7.2.6, Ubuntu Server 26.04.1 x86-64, with 4 GiB RAM assigned.
The online guide supersedes older platform wording in the immutable
release archive without changing its installation commands.

## First installation

Sign in directly at the VM console as the ordinary user who will run
the labs. Use the same user throughout. A standard account needs at
least 65536 subordinate UIDs and GIDs for rootless containers. Do not
edit account files to bypass a failed check. Use a new standard guest.

Allow internet access during provisioning. Download the reader archive
and its matching .sha256 file from the GitHub release for your exact version into one
directory inside Ubuntu. Compare the digest with a trusted publisher
record. A checksum stored beside an archive alone cannot prove its origin.
In that directory run this block. Each step requires the previous one
to succeed. Use a new directory if the archive has already been extracted.

```bash
sha256sum -c dcf-0.4.1.tar.gz.sha256 &&
tar -xzf dcf-0.4.1.tar.gz &&
cd dcf-0.4.1 &&
./install.sh
```

Never use sudo to start the installer or dcf. The installer checks the
release, the complete catalog and the guest automatically. To inspect
without installing, run ./install.sh --preflight from the extracted
directory. Use --check for release files and catalog only.

1. Type DISPOSABLE only if the entire guest is dedicated to practice.
   The installer requests sudo for an exclusive authorization marker
   bound to this machine and operator. Password entry is invisible.
2. Review the missing packages. Approve apt only inside the guest.
   The installer checks Podman, UID mapping, the user bus and command-line
   tools. It leaves shell profiles, sudo policy and account mappings alone.
3. Approve the pinned container image download once. Twelve cases share it.
   The installer checks for conflicting names, the preview service and
   port, then runs local container probes with pulls and networking off, including a one-block write to private temporary storage.
4. Wait for Ready. All 15 definitions are installed. Each incident starts
   only when requested. A readiness check does not solve the exercises.

If setup stops, read the last message. For an inactive user manager,
sign out and back in at the console after installing the user bus.
For a failed download, restore connectivity and repeat ./install.sh.
Cached packages, the authorization marker and completed downloads can
remain. If a name conflicts, keep the existing resource and use a clean
guest. Never remove an unfamiliar file or container to force installation.

## Start a case

```bash
unalias dcf 2>/dev/null || true
export PATH="$HOME/.local/bin:$PATH"
command -v dcf
dcf --version
dcf doctor --offline
dcf list
dcf info DCF-LIN-001
```

Expect ~/.local/bin/dcf and version 0.4.1. Ubuntu's standard login profile adds ~/.local/bin on the next login. If a custom profile omits it, use the absolute launcher path or add the export above to your own profile. The installed files live in ~/.local/share/dcf-0.4.1. Read the English manuscripts under books/volume-01/exercises there.

Start only one case at a time. Read books/volume-01/foundations.md before your first case. Enter dcf shell for case 002 and cases 005 through 015. Cases 001, 003 and 004 run directly in the disposable guest. Exit the container before verification. Stop a case with dcf stop --yes after saving notes elsewhere. The command discards case changes.

## Recommended Volume 1 reading order

001, 007, 002, 010, 013, 003, 006, 008, 009, 004, 011, 005, 012, 014, 015

These numbers are permanent ID suffixes. For example, the second exercise is
`DCF-LIN-007`. Use the full ID with `dcf info` and `dcf start`. The catalog
lists cases by ID, so use this sequence to follow the book.

## Your first session

Use dcf welcome for a short introduction and dcf info DCF-LIN-001 for the
first objective. Run dcf start DCF-LIN-001 once. A FAIL before repair is
expected. Use dcf hint for one clue, dcf verify after your change and
dcf status to locate the active workspace. For container cases, use
dcf shell only when prompted and type exit before verification.
Run dcf reset --help before discarding work. Save notes outside the case
directory before dcf reset --yes or dcf stop --yes.

Use dcf progress to see completed cases and the next chapter. Only successful
verification adds an ID. The private file ~/.dcf-progress-v1.json stores
IDs only. Reset, stop and manual uninstall preserve it. Replaying a case
always checks the current repair. A fresh VM starts with empty history.
Keep a separate checklist before replacing a VM. Nothing is uploaded.

## Offline use and removal

After provisioning, disconnect the VM from the network and sign in at the console. From the extracted release rerun ./install.sh --offline to check an existing installation without apt or downloads. Missing assets fail closed. For an offline readiness check, dcf doctor --offline verifies file checksums and runs a temporary container with pulls and networking disabled. It does not solve or reset any case. Keep the provisioned guest snapshot for offline recovery.

To remove the installation, stop the active lab, then run ./install.sh --uninstall from the matching release and confirm. The uninstaller refuses unfamiliar entries or changed files. It leaves packages, the VM authorization marker, image storage, the extracted bundle and unrelated files in place. Restore the original snapshot to discard all provisioning changes. A different build of the same version requires removal using the original matching release before installation.

## Upgrading from an earlier release

Take a snapshot,
verify the new archive and run its --check before removing the old version.
Keep the extracted installer for each version. Save your notes outside the
workspace, check `dcf status` and stop any active case with `dcf stop --yes`.
Run `./install.sh --uninstall` from the old version's extracted directory.
Then follow the first installation steps for 0.4.1. Use `./install.sh --offline`
if all prerequisites are cached. Run `hash -r` and confirm `dcf --version`.
If the installer reports an existing command, check its origin before proceeding.
Never delete an unfamiliar launcher.

## Storage exercise

Case 006 uses the same local image. It requires a private 8 MiB Podman shared memory mount with 4 KiB blocks and support for unnamed temporary files. Setup checks the mount before writing. If setup fails, stop and inspect the runtime. Never substitute a guest directory or host mount.


## Recovery and next steps

After a failed download, restore connectivity and retry the same verified installer.
If activation was interrupted, run the matching installer again. A complete
installation with a missing launcher can be reactivated with ./install.sh --offline.
If a checksum or ownership check fails, preserve the error and the directory.
Do not delete unknown files or redirect the launcher by hand.

For a rollback, stop any active case and remove the newer installation with
its matching uninstaller. Verify the previous archive, reinstall from its
own directory, then check the version and run dcf doctor --offline.
If removal fails, use the pre-upgrade VM snapshot after saving any new
work you need. Restoring a snapshot also rolls back progress and other VM changes.

Read the [case workflow](case-workflow.md) and [technical reference](technical-reference.md).
