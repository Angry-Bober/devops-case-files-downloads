# Windows beginner guide — VirtualBox and DCF v0.4.1

This is the recommended Windows route. The tested configuration was
VirtualBox 7.2.6, standard Ubuntu Server 26.04.1 LTS x86-64, 2 vCPUs,
4 GiB RAM and a 20 GiB virtual disk. Other versions are not certified.
You do not need a separate server or a custom DCF virtual appliance.

## 1. Prepare a dedicated virtual machine

1. Install VirtualBox from its official website. Download the Ubuntu Server
   26.04 LTS x86-64 (AMD64) ISO from Ubuntu's official website.
2. In VirtualBox Manager create a new Ubuntu (64-bit) VM, e.g.
   `DCF-Volume-1`. Select the ISO. Skip unattended installation so that
   the standard Ubuntu installer is used.
3. Assign 2 virtual CPUs, 4 GiB RAM and a 20 GiB dynamically allocated
   virtual disk. Use a new virtual disk, not a physical disk.
4. Configure adapter 1 as NAT for initial provisioning. Disable other
   network adapters, shared folders, shared clipboard, drag-and-drop,
   USB/device passthrough and host integration. Keep the guest disposable.
5. Start the VM. Install Ubuntu Server to the virtual disk only.
   Create an ordinary local user named `learner` (or choose your own
   username and substitute it in commands). Pick a password and keep it
   private. Choose a standard server installation. Enable OpenSSH server
   and password authentication only if using the optional SSH transfer
   below. Do not import personal files or SSH credentials.
6. Reboot after installation. Eject the installation ISO when prompted.
   Sign in at the VM console. A password may be invisible while typing;
   this is normal. VirtualBox's Host key (usually Right Ctrl, displayed
   in its status bar) releases keyboard/mouse capture.

Take a clean VM snapshot before installing the labs. If the machine is
not disposable, stop here.

## 2. Obtain the exact reader package

Open the [v0.4.1 release](https://github.com/Angry-Bober/devops-case-files-downloads/releases/tag/v0.4.1).
Download DCF-Volume-1-Reader-Kit-v0.4.1-docs-r2.zip and its matching .sha256 file on Windows.

Calculate the ZIP SHA-256 (PowerShell):

```powershell
Get-FileHash .\DCF-Volume-1-Reader-Kit-v0.4.1-docs-r2.zip -Algorithm SHA256
```

Compare the result (case-insensitive) with the digest in the release sidecar and in the printed book. Stop if either comparison fails.

Extract the ZIP using Windows Explorer. Read the license and keep it
alongside the package. Locate these two files inside the extracted ZIP:

- `dcf-0.4.1.tar.gz`
- `dcf-0.4.1.tar.gz.sha256`

Do not use the automatically generated Source code archives.

## 3. Transfer the files to Ubuntu (optional SSH route)

If you enabled OpenSSH in Ubuntu, power off only this VM. In VirtualBox
Settings > Network > Adapter 1 > Advanced > Port Forwarding, add a TCP rule:
name `dcf`, Host IP `127.0.0.1`, Host Port `22224`, Guest IP blank,
Guest Port `22`. Use a free port; never bind the rule to all host
interfaces. Start the VM. In its Ubuntu console obtain the host key fingerprint:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

In Windows PowerShell, navigate to the extracted Reader Kit folder. Transfer:

```powershell
scp -P 22224 .\dcf-0.4.1.tar.gz .\dcf-0.4.1.tar.gz.sha256 learner@127.0.0.1:~/
```

Confirm the first SSH fingerprint only if it matches the console value,
then enter the VM password. Alternatively, download the two release
assets directly in the Ubuntu guest using a trusted download method.
The installer does not need SSH or shared folders to work.

## 4. Install DCF inside Ubuntu

In the Ubuntu console, navigate to the folder containing the two files
(your home if you used the SCP command). Compare the tar.gz digest with
the publisher record, then install:

```bash
sha256sum dcf-0.4.1.tar.gz
```

Expected:
`1fb0b41c1093f0a2cd07578a3d16afc64602ed523950bd0fbd00fd2c41e9d367`.

```bash
sha256sum -c dcf-0.4.1.tar.gz.sha256 &&
tar -xzf dcf-0.4.1.tar.gz &&
cd dcf-0.4.1 &&
./install.sh
```

Run the installer as the ordinary user, not with sudo. Read the prompts
and type DISPOSABLE only for your dedicated VM, approve missing packages
and the pinned image if prompted. Installation needs internet. Wait for
Ready. If a check fails, stop and consult [installation and recovery](install.md).

## 5. Confirm that DCF is ready

```bash
export PATH="$HOME/.local/bin:$PATH"
dcf --version
dcf doctor --offline
dcf status
dcf progress
```

Expect version 0.4.1, a catalog of 15, successful local checks and Inactive.
No incidents are active yet. The readiness check does not solve a lab.

## 6. Practice offline

After provisioning, power off the guest and disable all its network
adapters in VirtualBox Settings. Restart and log in using the console;
SSH will no longer work. Take a provisioned snapshot if desired. Do not
expose personal host folders.

```bash
dcf info DCF-LIN-001
dcf start DCF-LIN-001
dcf verify
```

The first verification is supposed to show some FAIL results. Read the
incident, inspect before changing, perform the repair, and verify again.
Use `dcf hint` for one clue. Only a full PASS is a successful repair.
Save your notes outside the workspace before cleanup:

```bash
dcf progress
dcf stop --yes
dcf status
```

The expected status is Inactive. `dcf reset --yes` recreates an active
incident and discards edits; `dcf stop --yes` removes it. Recorded
completion is preserved. Never confuse historical completion with
current verification. Container cases require `dcf shell`, then
`exit` before verifying.

Proceed with the [case workflow](case-workflow.md) and book reading order.
No account, subscription or internet is needed to work the provisioned
labs; the original license remains in force.
