# How to work a Linux case

Volume 1 · DCF 0.4.1 · [Installation](install.md) · [Technical reference](technical-reference.md)

Your job is to restore the reported behavior and preserve everything the incident says must survive. Before changing anything, write down the symptom, one possible cause and one observation that would rule it out. Keep notes outside the workspace. There is no timer.

## Choose the right terminal

| Where you are | How to recognize it | What belongs here |
| --- | --- | --- |
| Windows PowerShell | A prompt like `PS C:\Lab>` | Transfer files or connect to a guest. Run Linux commands after signing in to Ubuntu. |
| Ubuntu VM | Your ordinary Ubuntu login, often ending in `$` | Installation, every `dcf` command, direct file cases and the user service |
| Isolated lab shell | You entered with `dcf shell`, often seeing `bash-5.2#` | Investigate and repair this container only. Type `exit` once to return to Ubuntu. |

Prompts vary. Type only the commands inside each block. Never copy a prompt, output line or Markdown fence. If you see a lone `>` after an unfinished command, press Ctrl+C to cancel that input. Do not interrupt a running setup or test this way.

Use a disposable Ubuntu Server VM with no personal files or shared folders. See the installation guide for the initial download, checksum, authorization and dependency prompts. Start a new login after installation if the launcher is missing. In the current Ubuntu shell you can also run `export PATH="$HOME/.local/bin:$PATH"`. Use the same ordinary account throughout.

## A first session

### 1. Check readiness and pick a case

```bash
dcf --version
dcf doctor --offline
dcf status
dcf progress
```

Look for the expected version, a catalog of 15, successful local checks and the session state. The offline check uses local resources. It does not disconnect the VM. If a case is already active, resume it with the path from `dcf status` or re-enter its container. Starting a second case is blocked.

`dcf list` is the numbered catalog. Use `dcf progress` for the teaching order. On a fresh account the first case is 001. Read its incident and acceptance criteria before starting.

```bash
dcf info DCF-LIN-001
dcf start DCF-LIN-001
dcf verify
```

The first verification measures the fault. The following excerpt shows the expected initial result for 001.

```text
[FAIL] Desk selects the requested batch
[FAIL] Desk account can read the requested data
[PASS] batch-417.csv intact
[PASS] batch-418.csv intact
```

Both data files match the originals. Two failed checks can share a cause. Check which file the desk selects before assuming the permissions are wrong. An initial failure is useful evidence. An `Unavailable` message means the command could not perform its job.

### 2. Gather evidence, then make one change

For 001, work in the VM. Starting a case prints a path but leaves your shell in its previous directory.

```bash
cd ~/dcf-dispatch
pwd
ls -l
readlink current.csv
```

`~` means your home directory. Confirm the location with `pwd`. The long listing from `ls -l` shows file types and link destinations. `readlink` prints the stored target. Compare it with the requested batch. Decide which object is safe to change and which files must remain intact.

Make the smallest repair supported by your observations. Repeat the diagnostic that exposed the fault. For 001, check the selected target again and confirm that the desk can read the intended data. Keep the original exports intact. Each case asks for a different repair, so there is no universal repair command.

If stuck, use `dcf hint` in Ubuntu. Each call advances one clue, up to three. Replay with `dcf hint 1`. Asking for clue 3 directly advances the hint counter to 3.

### 3. Verify and finish

```bash
cd ~
dcf verify
dcf progress
```

Read every line. If any check fails, keep the case active. Compare the remaining failure with the last change. Recheck previously passing conditions. For a full pass, look for the case marked `[x]`. A message about progress failing to save needs attention even if every check passed.

Before finishing, record the root cause, the change, how you proved recovery and one prevention measure. Save anything worth keeping outside the case. **The following command discards active work.**

```bash
dcf stop --yes
dcf status
dcf progress
```

Expect `Inactive` and the completed case still marked. After 001 the next recommended case is 007. A successful verification does not stop the case automatically.

## The container workflow

When DCF tells you to use its isolated shell, the printed guest path alone is insufficient. Here is how to begin 007 after stopping 001.

```bash
dcf info DCF-LIN-007
dcf start DCF-LIN-007
dcf verify
dcf shell
```

Inside the container, follow the incident instructions. Use `pwd` to establish your location. Perform the investigation and repair there. Return to the guest with the following command.

```bash
exit
```

Back in Ubuntu, run `dcf verify`. If necessary, enter again with `dcf shell`. Leaving the shell preserves the running case. For a clue, exit first, run `dcf hint`, then re-enter. Avoid concurrent DCF sessions.

## Choose what happens next

| Goal | Command in Ubuntu | Effect |
| --- | --- | --- |
| Pause your work | `dcf status` | Shows the active case. Leave it active and avoid rebooting mid-case. |
| Try again from the original fault | `dcf reset --yes` | Discards edits, recreates the same case and resets hints. |
| Switch cases | `dcf stop --yes` | Releases managed resources. Start another case explicitly. |
| Repeat a completed case | `dcf start DCF-LIN-001` | Starts a new attempt when inactive. Previous completion stays recorded. |
| Check a previous success | `dcf progress` | Shows history. Use `dcf verify` for the current attempt. |

Reset and stop are separate choices. Neither erases completion history. Leave the workspace with `cd ~` before either command. If cleanup refuses an unexpected file, inspect it and move only your own notes out. Never delete ownership markers, state files or unfamiliar resources to force cleanup.

## Volume 1 in teaching order

The last column names an observation to make before changing anything. It deliberately leaves the repair to you.

| Case | Work in | First diagnostic question |
| --- | --- | --- |
| DCF-LIN-001 | Ubuntu files | Which batch does the link select? |
| DCF-LIN-007 | Container | Do both names refer to the same inode? |
| DCF-LIN-002 | Container | Which identities can read, write or replace the report? |
| DCF-LIN-010 | Container | Which permission controls direct execution by the owner? |
| DCF-LIN-013 | Container | Which invisible bytes separate records? |
| DCF-LIN-003 | Ubuntu files | Does the configured input match the received export? |
| DCF-LIN-006 | Container | Which filesystem is full and what data must survive? |
| DCF-LIN-008 | Container | How does logical length compare with allocated space? |
| DCF-LIN-009 | Container | What is the state of the existing collector process? |
| DCF-LIN-004 | Ubuntu user service | Is the service running now and enabled for future logins? |
| DCF-LIN-011 | Container | Does the client destination match the listening port? |
| DCF-LIN-005 | Container | Do the address and the name reach the same endpoint? |
| DCF-LIN-012 | Container | Which socket path is actually listening? |
| DCF-LIN-014 | Container | Which later events invalidate earlier exceptions? |
| DCF-LIN-015 | Container | What evidence identifies the approved backup? |

For 004 use `systemctl --user` as the logged-in operator. For 005, inspect name resolution only inside the container. For 006, investigate the existing bounded spool. Never fill the VM disk to reproduce a fault.
