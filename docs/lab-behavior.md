# What actually breaks in the lab?

Volume 1 / DCF 0.4.0 / [Case workflow](case-workflow.md) / [Technical reference](technical-reference.md)

The warehouse and its customers are fictional. The operating system objects are real. Starting a case creates a deliberately faulty state on demand. Sometimes a request fails. Sometimes everything opens normally and the data, access policy or storage allocation is wrong. The program does not wait for an unpredictable breakdown.

**Where changes happen.** Work in an ordinary account on a dedicated, disposable Ubuntu VM. Cases 001 and 003 create files in your guest home. Case 004 registers a real user service inside that VM. Twelve cases use separate rootless Podman sessions. Only one case runs at once. A container prompt can show # even though you launched DCF without sudo. Never repeat a container repair in the guest or on your own computer.

## Investigate, repair, prove

1. Read the incident first. From Ubuntu run `dcf status` and `dcf info DCF-LIN-001`. Start only when inactive. Replace the ID for other cases.
2. Run `dcf start DCF-LIN-001` and `dcf verify`. Record the initial failures AND the passing safeguards. A fault is expected. An operational error such as `Unavailable` requires investigation before grading.
3. Follow the location printed below. For a container, run `dcf shell` from Ubuntu first. For cases 007 through 015, inside the container run `cd /tmp/desk` and confirm with `pwd`. Stop if the directory is wrong. Run commands one line at a time. A failing request, disabled unit or checksum mismatch can be evidence. Use the original supplied clients only.
4. Predict what should change, make one targeted repair and repeat your observations. Need help? Leave the container with `exit` and run `dcf hint` in Ubuntu. Re-enter with `dcf shell`.
5. Exit any container and run `dcf verify` in Ubuntu again. Every check must pass, including the ones that passed before. Repeat verification and check `dcf progress`. An old completion mark cannot prove a new repair.
6. Save notes outside the workspace. From Ubuntu run `cd ~` and `dcf stop --yes`, then `dcf status`. Expect `Inactive`. Stopping removes the managed case, including its container or user service where applicable. It retains history and cached dependencies. If cleanup refuses an unexpected entry, preserve the evidence and inspect it.

**Optional repeatability test.** Before stopping, `dcf reset --yes` discards edits and recreates the initial fault. Run `dcf verify` and compare with the baseline. Reset does not undo a recorded completion. You can finish with `dcf stop --yes` twice to check that the second stop is harmless.

**Worked interpretation.** In 004 the label can return over HTTP after a manual start while the startup check still fails. A working endpoint answers “does it work now?” Enablement answers “will the user manager start it next time?” Check both. A normal lab verification does not reboot the VM.

**Reading the cards.** These are expected conditions derived from the release, not captured terminal transcripts. Read the observations after your own first attempt if you prefer fewer clues. A passing result describes the checked state, not the commands you typed.


## 01 / DCF-LIN-001 / Yesterday's Dispatch Sheet

A desk opens the wrong dispatch sheet. Two intact CSV files can coexist with a broken selection.

**Objective.** Restore the dispatch desk's current sheet without changing either batch.

**Inspect.** Ubuntu VM, run `cd ~/dcf-dispatch`.

```bash
ls -l current.csv batch-*.csv
readlink current.csv
```

**Prove recovery.** Compare the link destination with the requested batch, then read the selected sheet. Preserve both originals. A file with the right text can still have the wrong type.

**Verification in Ubuntu.** Run `dcf verify`.

- Desk selects the requested batch
- Desk account can read the requested data
- batch-417.csv intact
- batch-418.csv intact

## 02 / DCF-LIN-007 / Two Desks, One Invoice

Two invoice names have identical contents. Editing the working document could affect the sealed record.

**Objective.** Separate a working copy from the sealed invoice without changing either record.

**Inspect.** Inside `dcf shell` in `/tmp/desk`.

```bash
ls -li working.txt sealed.txt
stat working.txt sealed.txt
```

**Prove recovery.** Compare inode numbers, link counts and contents. A working copy must be independent and byte-identical. Do not test by damaging the original.

**Verification in Ubuntu.** Run `dcf verify`.

- The working invoice is a separate regular file
- The working invoice matches the issued record
- The sealed invoice is intact

## 03 / DCF-LIN-002 / The New Clerk

The clerk is unable to read the report. The employee and outsider provide positive and negative controls.

**Objective.** Restore read-only inventory access while keeping the warehouse report confidential and unchanged.

**Inspect.** Inside `dcf shell`.

```bash
id dcf_inez
id dcf_omar
id dcf_ben
ls -ld /dcf-stock /dcf-stock/cycle-count.csv
```

**Prove recovery.** Compare group membership and directory traversal with the report mode. Readability from the container administrator shell proves little about the clerk. Let the verifier repeat the identity-specific probes.

**Verification in Ubuntu.** Run `dcf verify`.

- The new clerk can read the report
- The clerk cannot write or replace the report
- The existing inventory employee retains read-only access
- The outside employee cannot access the report
- The original report SHA-256 matches
- Only approved identities have access and permissions are safe

## 04 / DCF-LIN-010 / The Scanner Refuses to Start

The scanner owner can read a script but direct invocation fails.

**Objective.** Restore direct owner execution while keeping the scanner private.

**Inspect.** Inside `dcf shell` in `/tmp/desk`.

```bash
ls -l scanner.sh
head -n 2 scanner.sh
```

**Prove recovery.** After checking the original script, invoke ./scanner.sh directly. Reading it through an interpreter bypasses the direct-execution question. Check that group and other users have no access.

**Verification in Ubuntu.** Run `dcf verify`.

- The owner can execute the launcher directly
- The launcher remains private and readable
- The shipped launcher is unchanged

## 05 / DCF-LIN-013 / The Extra Byte at Receiving

A text delivery looks normal on screen but carries unexpected bytes at line boundaries.

**Objective.** Normalize a damaged text delivery without changing its records.

**Inspect.** Inside `dcf shell` in `/tmp/desk`.

```bash
od -An -tx1 intake.txt
od -An -tx1 delivery.txt
```

**Prove recovery.** Compare the two byte streams again. Each record must keep its contents and order, with LF endings and a final newline.

**Verification in Ubuntu.** Run `dcf verify`.

- The intake file uses Unix line endings
- Every record matches the delivery in order
- The source delivery is intact

## 06 / DCF-LIN-003 / The Empty Returns Queue

An import aborts and leaves only a heading. The log describes earlier events. The importer really runs when invoked.

**Objective.** Restore the morning import and prove that retrying it creates no duplicates.

**Inspect.** Ubuntu VM, run `cd ~/dcf-returns`.

```bash
cat import.log job.toml
ls -l *.csv
cat queue.csv
```

**Prove recovery.** After correcting the configuration, run python3 queue_job.py twice. Compare queue.csv after each run. Expect the same five pending IDs exactly once. Count records with a CSV-aware tool when fields contain commas.

**Verification in Ubuntu.** Run `dcf verify`.

- Morning queue contains each pending return exactly once
- Configuration passes a clean import and retry
- import.log intact
- export-east.csv intact
- queue_job.py intact

## 07 / DCF-LIN-006 / The Midnight Storage Alert

The scan spool cannot allocate another block. A healthy VM root filesystem does not rule out a full separate mount.

**Objective.** Restore at least 5 MiB of spool capacity without losing the pending scan or the ledger.

**Inspect.** Inside `dcf shell`.

```bash
df -h /dev/shm
ls -la /dev/shm
du -ah /dev/shm
```

**Prove recovery.** Check the same mount again. At least 5 MiB must be available. The verifier allocates a temporary block and checks the pending scan and ledger. Do not generate filler data.

**Verification in Ubuntu.** Run `dcf verify`.

- At least 5 MiB is available on the assigned spool
- The operator can allocate a new scan block
- The pending scan is intact
- The handover ledger is intact

## 08 / DCF-LIN-008 / The Map That Ate Its Budget

A map has the correct apparent length yet consumes too much allocated storage.

**Objective.** Recover a sparse 16 MiB slot map within an 8 KiB allocation budget.

**Inspect.** Inside `dcf shell` in `/tmp/desk`.

```bash
ls -l slots.map
du -k slots.map
stat slots.map
```

**Prove recovery.** Compare apparent length and allocated space again. The file must still represent 16 MiB and fit an 8 KiB allocation budget. Check the header as well.

**Verification in Ubuntu.** Run `dcf verify`.

- The slot map occupies at most 8 KiB
- The logical length and all slot bytes are correct
- The reference header is intact

## 09 / DCF-LIN-009 / The Silent Weighbridge

The collector exists but has stopped making progress. Identify the existing process before considering any action.

**Objective.** Resume the existing weight collector without replacing the process.

**Inspect.** Inside `dcf shell` in `/tmp/desk`.

```bash
cat collector.pid
cat /proc/1/task/1/children
grep -E '^(Name|State|PPid):' /proc/$(cat collector.pid)/status
```

**Prove recovery.** Compare the saved PID with the supervisor's single child. Expect state S or R after recovery. If identity is ambiguous, stop and reset the lab. Never signal a PID copied from a screenshot.

**Verification in Ubuntu.** Run `dcf verify`.

- The collector is accepting work again
- The original collector remains a child of the supervisor
- The calibration card is intact

## 10 / DCF-LIN-004 / It Worked Before the Reboot

A local HTTP preview is unavailable. Starting it now and arranging future startup are separate obligations.

**Objective.** Restore the local label preview now and on the next start of the operator's user manager.

**Inspect.** Ubuntu VM, run `cd ~/dcf-preview`.

```bash
systemctl --user status dcf-label-preview.service --no-pager
systemctl --user is-enabled dcf-label-preview.service
curl -fsS http://127.0.0.1:18764/preview
```

**Prove recovery.** Repeat all three checks. Expect active, enabled and the original label. Starting alone leaves the persistence check red. A separate reboot and login test can demonstrate persistence on a disposable VM.

**Verification in Ubuntu.** Run `dcf verify`.

- The assigned unit is running
- The unit is permanently enabled for the user default target
- The service process returns the original label on loopback
- The unit, application and label are intact

## 11 / DCF-LIN-011 / A Dial Tone on the Wrong Port

A client fails while the routing service is still running. Compare its configured destination with the listener.

**Objective.** Reconnect the sorting client to the live loopback listener.

**Inspect.** Inside `dcf shell` in `/tmp/desk`.

```bash
cat port.conf
cat /proc/net/tcp
python3 query.py
```

**Prove recovery.** Run python3 query.py without an override. Compare the returned text with route.txt. A one-off command-line override does not persist.

**Verification in Ubuntu.** Run `dcf verify`.

- The client selects the assigned TCP listener
- The live listener returns the current route
- The client and routing card are intact

## 12 / DCF-LIN-005 / A Name Without an Address

The bulletin works by address but fails by name. Compare two requests to the same local service.

**Objective.** Restore the kiosk bulletin by name while preserving direct access and the clock mapping.

**Inspect.** Inside `dcf shell`.

```bash
kiosk-get 127.0.0.1
kiosk-get bulletin.east.test
cat /etc/hosts
```

**Prove recovery.** Compare the complete responses and inspect the clock entry. A successful direct request alone cannot establish that the name works. Leave resolver settings intact.

**Verification in Ubuntu.** Run `dcf verify`.

- Direct HTTP access returns the original bulletin
- The kiosk resolves the bulletin name to the assigned address only
- The named HTTP endpoint returns the original bulletin
- The clock mapping and other local entries are preserved
- Resolver configuration is unchanged

## 13 / DCF-LIN-012 / The Missing Socket at Gate Four

Badge lookup fails locally. A Unix socket uses a filesystem address rather than a TCP port.

**Objective.** Restore badge lookups through the existing local Unix socket.

**Inspect.** Inside `dcf shell` in `/tmp/desk`.

```bash
cat socket.conf
cat /proc/net/unix
python3 query.py
```

**Prove recovery.** Repeat the default query and compare its response with gate.txt. Seeing a pathname alone does not demonstrate a live socket.

**Verification in Ubuntu.** Run `dcf verify`.

- The profile selects the assigned local socket
- A live connection returns the gate identity
- The client and gate card are intact

## 14 / DCF-LIN-014 / Which Parcels Still Need a Call?

A handover is neatly formatted but contains stale decisions. Read the history in chronological order.

**Objective.** Rebuild a sorted handover of unresolved parcel exceptions.

**Inspect.** Inside `dcf shell` in `/tmp/desk`.

```bash
cat events.log
cat calls.txt
```

**Prove recovery.** Trace one ID through every later event. Compare the final outstanding set with the handover, then check sorting, duplicates and the last newline.

**Verification in Ubuntu.** Run `dcf verify`.

- The handover contains exactly the outstanding IDs
- The output is sorted, unique and newline terminated
- The chronological log is intact

## 15 / DCF-LIN-015 / The Last Good Manifest

A damaged manifest must be recovered from multiple revisions and protected against modification.

**Objective.** Recover the approved manifest from backup with private read-only access.

**Inspect.** Inside `dcf shell` in `/tmp/desk`.

```bash
tar -tf runs.tar
cat receipt.sha256
ls -l manifest.txt
sha256sum -c receipt.sha256
```

**Prove recovery.** Check the restored file against the receipt and inspect its mode separately. A matching digest does not guarantee confidentiality.

**Verification in Ubuntu.** Run `dcf verify`.

- The manifest matches the approved revision
- Only the owner has read access and nobody has write access
- The backup and approval receipt are intact

## Incident notes

Record the case ID, execution location, failing observation, passing safeguard, cause, single change, independent retest, final verification and cleanup state. Do not copy credentials, tokens or private logs.
