# Lab 118: Check Filesystem Consistency with fsck

**Series:** linux-ops-mastery — RHCSA Storage & Filesystems
**Subjects covered:** `fsck`, `fsck.ext4`, `e2fsck`, `findmnt`, `losetup`, `dd if=/dev/zero`, `mkfs.ext4`, `tune2fs -l`, dry-run vs force, journal replay, dirty-vs-clean superblock state, **never on mounted root**
**Career arcs covered:** RHCSA (Manage and configure file systems objective), RHCE (Ansible `command` wrapping of `fsck`), SRE (post-incident filesystem audit), DevOps (CI image build verification), AI/MLOps (scratch volume integrity checks)
**Prerequisite:** Lab 117 (ext4 format) or comfort with `mkfs.ext4`, `mount`/`umount`, `losetup`
**Time Estimate:** 30 to 50 minutes
**Difficulty arc:** Tasks 1–3 understand the rules and stage a safe target · 4–6 dry-run and basic checks · 7–9 force-check and simulated dirty replay · 10 capstone deliverable + cleanup

> ⚠️ **Lab VM only.** This lab runs `fsck` against a filesystem you can throw away. **NEVER run `fsck` (or its `e2fsck` / `fsck.ext4` variants) on a mounted filesystem** — especially `/`. Doing so corrupts the superblock and can render the system unbootable. This lab uses a **loop file** (preferred) or a **lab partition** (`/dev/vdb1`) to make the destructive operations 100% safe.

---

## Objective

Build the muscle memory for **filesystem consistency checking** on ext4 using the `fsck` family of tools (`fsck`, `fsck.ext4`, `e2fsck` — all the same binary). You will learn the three rules of `fsck`, run a **dry-run** against an unmounted filesystem, run a **force check** when it is safe, simulate a "dirty" filesystem and watch the journal replay, and verify the post-check state with `tune2fs -l`.

By the end of this lab you can answer the on-call ticket *"system rebooted into emergency mode complaining about a dirty filesystem — what do you do?"* with the correct sequence: identify the device, confirm it is **unmounted**, run `fsck.ext4 -y`, watch the state flip from `not clean` to `clean`, and reboot.

---

## Concept: The Three Rules of fsck

```
RULE 1  ─►  Never on a mounted filesystem.
            fsck reads the on-disk superblock; the kernel maintains a
            different in-memory copy while mounted. Running fsck on a
            mounted FS makes the two copies disagree — corruption.

RULE 2  ─►  Always unmount first (or boot from rescue media for /).
            For data volumes: umount /mnt/foo, then fsck.
            For root (/): boot the rescue ISO and operate on /dev/sda3
            from outside the running system.

RULE 3  ─►  Use -n (dry-run) before -y (yes to all repairs).
            -n is read-only and prints what would change.
            -y answers "yes" to every prompt — fast but irreversible.
            -p is "preen": auto-fix only the safe stuff.
```

`fsck` is the **post-incident** tool. In normal operation, ext4's journal replay handles 95% of inconsistencies automatically at mount time. `fsck` exists for the 5% the journal cannot fix: structural corruption from bit rot, controller failure, or a kernel panic that corrupted the journal itself.

XFS does **not** use `fsck`. The XFS equivalent is `xfs_repair` (and `xfs_repair -n` for dry-run). This lab is **ext4-only**; the XFS counterpart lives in a separate lab.

---

## 📚 Reference Table

| Goal | Command |
|---|---|
| Confirm unmounted before fsck | `findmnt /dev/vdb1 \|\| echo "not mounted — safe"` |
| Dry-run check (read-only) | `sudo fsck.ext4 -n /dev/vdb1` |
| Verbose dry-run | `sudo fsck.ext4 -nv /dev/vdb1` |
| Force a full check even if clean | `sudo fsck.ext4 -f /dev/vdb1` |
| Force + verbose | `sudo fsck.ext4 -fv /dev/vdb1` |
| Auto-fix safe issues only | `sudo fsck.ext4 -p /dev/vdb1` |
| Answer **yes** to every prompt | `sudo fsck.ext4 -y /dev/vdb1` |
| Answer **no** to every prompt | `sudo fsck.ext4 -nv /dev/vdb1` |
| Check **all** fstab filesystems | `sudo fsck -As` (read-only at boot) |
| Read filesystem state | `sudo tune2fs -l /dev/vdb1 \| grep "Filesystem state"` |
| Force the FS to be considered dirty | `sudo tune2fs -E force_fsck /dev/vdb1` |
| Reset mount counter | `sudo tune2fs -C 0 /dev/vdb1` |
| Create a loop file (lab target) | `dd if=/dev/zero of=~/lab118.img bs=1M count=200` |
| Attach loop file to a /dev node | `sudo losetup --show -f ~/lab118.img` |
| Detach loop | `sudo losetup -d /dev/loop0` |
| List loop devices | `losetup -l` |

### fsck exit-code reference

| Code | Meaning |
|---|---|
| 0 | No errors |
| 1 | Errors corrected |
| 2 | System should be rebooted |
| 4 | Errors **left uncorrected** |
| 8 | Operational error |
| 16 | Usage / syntax error |
| 32 | User cancelled (Ctrl-C) |
| 128 | Shared library error |

> Multiple codes can be OR'd together — exit code `3` = `1+2` (errors corrected AND reboot required).

---

## 🎯 Career Pathway

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | "Manage and configure file systems" implicitly includes `fsck`. The exam may not ask you to run it on `/`, but a data volume in `not clean` state is a common scenario. |
| **RHCE candidate** | Wrap `fsck` in Ansible with `ansible.builtin.command` + `changed_when` based on exit code; safe-fix-or-fail patterns are real in production. |
| **SRE / Platform** | Post-incident: a server crashed, an EBS volume detached unexpectedly, a controller flapped. `fsck.ext4 -y` on the detached volume before re-mount is the playbook. |
| **DevOps** | CI image builds — verify each base image with `fsck.ext4 -fn` before publishing; catches corrupted cache layers. |
| **AI / MLOps** | Long training runs on ext4 scratch volumes occasionally trip dirty bits on power loss; `fsck.ext4 -y` is the recovery step. |

---

## 🔧 The 10 Tasks

> Each task includes **Purpose**, the command block, **Human-Readable Breakdown**, **Reading it left to right**, **The story**, **Expected output**, and reference tables.

---

### Task 1 — Pre-flight: confirm we will NOT touch `/`, identify a safe target

**Purpose:** Print a refusal-to-run check that guarantees this lab cannot accidentally `fsck` the running root.

```bash
findmnt /
echo "Root filesystem is mounted at / — fsck on it would require rescue media. We will NOT touch it."
echo
echo "Lab targets in priority order:"
echo "  1. ~/lab118.img   (loop file — safest, used in Tasks 2-3)"
echo "  2. /dev/vdb1      (spare partition — used as alternative)"
lsblk
```

**Human-Readable Breakdown:**
> "Hey shell, show me where the root filesystem is mounted (it's `/`, of course). Print a banner saying we will **not** touch root. Print the two safe targets we'll actually use, then list block devices so I can visually confirm there's a spare disk."

**Reading it left to right:**
- `findmnt /` → "live mount-table entry for `/`."
- `echo` → "print to stdout (no expansion; just a banner)."
- `lsblk` → "list block devices in tree form."

**The story:** The first rule of `fsck` is "**not on mounted, never on `/`**." This lab opens with an explicit no-op check on `/` so the script's first visible output is a reminder of that rule. The two safe targets are: a 200MB **loop file** (`~/lab118.img`) which we create in Task 2, and the spare partition `/dev/vdb1` from Labs 116 and 117. The loop-file approach is preferred because it requires zero special hardware and is impossible to confuse with a real disk.

**Expected output:**

```
TARGET SOURCE    FSTYPE OPTIONS
/      /dev/vda3 xfs    rw,relatime,attr2,inode64,logbufs=8,logbsize=32k,noquota
Root filesystem is mounted at / — fsck on it would require rescue media. We will NOT touch it.

Lab targets in priority order:
  1. ~/lab118.img   (loop file — safest, used in Tasks 2-3)
  2. /dev/vdb1      (spare partition — used as alternative)
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda    252:0    0   20G  0 disk
└─vda3 252:3    0 19.8G  0 part /
vdb    252:16   0    5G  0 disk
└─vdb1 252:17   0    5G  0 part
```

**Switches**

| Token | Meaning |
|---|---|
| `findmnt PATH` | Live mount-table lookup |
| `lsblk` | List block devices |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `/` shows fstype `ext4` | That's fine — RHEL 9 default is XFS, but ext4 is allowed; **still don't fsck it live** |
| No `/dev/vdb` | Use the loop-file target (Task 2) — that's why the loop file is the default |

---

### Task 2 — Create a 200MB loop file and attach it as `/dev/loopN`

**Purpose:** Build a safe, sandboxed block device we can format, dirty, and `fsck` repeatedly.

```bash
mkdir -p ~/lab118
LOOP_IMG=~/lab118/lab118.img
dd if=/dev/zero of="$LOOP_IMG" bs=1M count=200 status=progress
ls -lh "$LOOP_IMG"

LOOP_DEV=$(sudo losetup --show -f "$LOOP_IMG")
echo "Attached: $LOOP_IMG -> $LOOP_DEV"
losetup -l | grep "$LOOP_IMG"
```

**Human-Readable Breakdown:**
> "Hey shell, make a lab directory and a 200MB zero-filled file. Then attach the file as a loop device — `losetup -f` finds the next free `/dev/loopN`, `--show` prints the chosen path, and the assignment captures it into `$LOOP_DEV`. List loop devices and grep for our image so we can confirm the binding."

**Reading it left to right:**
- `dd if=SRC of=DST bs=1M count=200` → "200 1MB blocks = 200MB."
- `losetup --show -f FILE` → "**f**ind next free loop device, attach FILE, **--show** the chosen device path."
- `$(...)` → "command substitution: capture stdout into a variable."
- `losetup -l` → "**l**ist active loop bindings."

**The story:** A **loop device** is a kernel feature that lets you treat a regular file as if it were a block device. It's the standard tool for "I need a block device for testing but I don't want to risk a real disk." The 200MB size is generous enough for `mkfs.ext4` to create a journal (minimum ~4MB) and a meaningful inode table, but small enough that `fsck` finishes in well under a second. Every `losetup` operation is reversible with `losetup -d /dev/loopN`.

**Expected output:**

```
209715200 bytes (210 MB, 200 MiB) copied, 0.32 s, 656 MB/s
200+0 records in
200+0 records out
-rw-r--r--. 1 ec2-user ec2-user 200M May 27 10:55 /home/ec2-user/lab118/lab118.img
Attached: /home/ec2-user/lab118/lab118.img -> /dev/loop0
/dev/loop0         0      0         0  0 /home/ec2-user/lab118/lab118.img   0     512
```

**Switches**

| Token | Meaning |
|---|---|
| `dd bs=1M count=N` | N blocks of 1MB |
| `losetup -f` | Find next free loop device |
| `losetup --show` | Print device on attach |
| `losetup -l` | List active loops |
| `losetup -d DEV` | Detach |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `losetup: cannot find an unused loop device` | All 8 default loops used; `sudo modprobe loop max_loop=64` or detach unused |
| Permission denied creating file | Wrong `$HOME` ownership; check `ls -ld ~` |
| `dd: writing to ...: No space` | `$HOME` partition full; pick another location |

---

### Task 3 — Format the loop device as ext4 and confirm it is unmounted

**Purpose:** Put a real ext4 filesystem on the loop device. This will be our `fsck` target.

```bash
sudo mkfs.ext4 -F -L LAB118 "$LOOP_DEV"
echo
sudo blkid "$LOOP_DEV"
findmnt "$LOOP_DEV" || echo "not mounted — safe to fsck"
```

**Human-Readable Breakdown:**
> "Hey `mkfs.ext4`, format the loop device as ext4 with label `LAB118`. Force overwrite because the loop file was zero-filled (no signature). Confirm with `blkid` that the new filesystem exists, then prove with `findmnt` that nothing is currently mounted on it — required for `fsck`."

**Reading it left to right:**
- `mkfs.ext4 -F -L LABEL DEV` → "format ext4, force, set label."
- `blkid DEV` → "show device identifiers."
- `findmnt DEV` → "live mount-table check."
- `|| echo` → "fallback message on nonzero exit."

**The story:** The loop device behaves identically to a real partition: `mkfs.ext4` writes the same superblock, journal, and group descriptors. The key difference is location — every byte lives inside `~/lab118/lab118.img` on the host filesystem. After this task, you have a fully-functional ext4 filesystem to abuse safely.

**Expected output:**

```
mke2fs 1.46.5 (30-Dec-2021)
Creating filesystem with 51200 4k blocks and 51200 inodes
Filesystem UUID: 11111111-2222-3333-4444-555555555555
...
Writing superblocks and filesystem accounting information: done

/dev/loop0: UUID="11111111-2222-3333-4444-555555555555" BLOCK_SIZE="4096" TYPE="ext4" LABEL="LAB118"
not mounted — safe to fsck
```

**Switches**

| Token | Meaning |
|---|---|
| `mkfs.ext4 -F` | Force format |
| `mkfs.ext4 -L LABEL` | Set label |
| `blkid DEV` | Identifiers |
| `findmnt DEV` | Mount-table query |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `mkfs.ext4: invalid blocks count` | Loop file too small (<4MB); recreate at ≥200MB |
| `loop device busy` | Already mounted; `umount` first |
| Wrong fstype reported by `blkid` | Stale signature in loop file; recreate with `dd if=/dev/zero` |

---

### Task 4 — `findmnt` safety check before any fsck command

**Purpose:** Make a habit: every `fsck` invocation is preceded by a `findmnt` check on the same device.

```bash
findmnt "$LOOP_DEV"
RC=$?
if [ "$RC" -eq 0 ]; then
  echo "REFUSING to run fsck — device is mounted"
  exit 1
else
  echo "OK — $LOOP_DEV is not mounted, fsck is safe to run"
fi
```

**Human-Readable Breakdown:**
> "Hey `findmnt`, look up our loop device in the live mount table. Capture the exit code. If `findmnt` returned **zero**, the device is mounted and we refuse to proceed (exit 1). If `findmnt` returned **nonzero**, the device is not mounted and `fsck` is safe."

**Reading it left to right:**
- `findmnt DEV` → "mount-table query; exit 0 if found, nonzero if not."
- `RC=$?` → "capture last exit code into `$RC`."
- `if [ "$RC" -eq 0 ]` → "test: equals zero (i.e. was mounted)."
- `exit 1` → "abort the script with failure status."

**The story:** This pattern is **non-negotiable** in production. Every time you reach for `fsck`, the first line of the script (or your typed sequence) must be `findmnt DEV` followed by the conditional. The reason: keyboards make mistakes, paste buffers contain stale commands, and `fsck` against a mounted device is one of the few operations that **cannot be undone**. Build the habit now and it will save you in five years.

**Expected output:**

```
OK — /dev/loop0 is not mounted, fsck is safe to run
```

**Switches**

| Token | Meaning |
|---|---|
| `findmnt DEV` | Mount-table lookup |
| `$?` | Last command's exit code |
| `[ EXPR ]` | POSIX test |
| `-eq` | Numeric equality |
| `exit N` | Exit the script with status N |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Refuses to run on every device | Check that you really did `umount`; `findmnt` is authoritative |
| `findmnt` returns 0 but you can't see the mount | Bind mount or namespace; `findmnt -A` shows all namespaces |

---

### Task 5 — Dry-run check with `fsck.ext4 -n`

**Purpose:** Run the read-only consistency check. `-n` answers "no" to every prompt, so nothing is modified.

```bash
sudo fsck.ext4 -n "$LOOP_DEV"
echo "exit=$?"
sudo fsck.ext4 -nv "$LOOP_DEV"
echo "exit=$?"
```

**Human-Readable Breakdown:**
> "Hey `fsck.ext4`, check the loop device read-only — `-n` means 'answer no to every repair prompt.' Print the exit code (0 = clean). Then run again with `-nv` for verbose output, which prints per-pass progress and block / inode counts."

**Reading it left to right:**
- `fsck.ext4 -n DEV` → "check; **n**o to every prompt = read-only."
- `-v` → "**v**erbose."
- `echo "exit=$?"` → "print exit code; 0 = no errors found."

**The story:** `-n` is your **always-safe** first move. Even on a healthy mounted filesystem the worst that happens is a "Warning: filesystem is mounted; will not run" abort — no writes ever occur. The verbose `-nv` output is what you screenshot for a ticket or audit report: pass 1 (inodes), pass 2 (directories), pass 3 (connectivity), pass 4 (reference counts), pass 5 (group summary). A clean filesystem prints zero errors and ends with "11/51200 files, 8745/51200 blocks" — that's the inode and block usage summary.

**Expected output:**

```
e2fsck 1.46.5 (30-Dec-2021)
Warning! /dev/loop0 has unsupported feature(s): (none) — wait, this is fine
LAB118: clean, 11/51200 files, 8745/51200 blocks
exit=0
e2fsck 1.46.5 (30-Dec-2021)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
LAB118: 11/51200 files (0.0% non-contiguous), 8745/51200 blocks
exit=0
```

**Switches**

| Token | Meaning |
|---|---|
| `-n` | Read-only (answer **n**o to all prompts) |
| `-v` | **V**erbose |
| `-f` | **F**orce check even if clean |
| `-p` | Auto-fix safe ones only ("preen") |
| `-y` | Answer **y**es to all prompts |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Warning: filesystem is mounted; will not run` | Unmount first (Task 4 should catch this) |
| `Bad magic number in super-block` | Wrong device or not ext-family; `blkid` to check |
| `exit=4` | Errors found but left uncorrected; rerun with `-y` after backup |

---

### Task 6 — Force a check on a clean filesystem with `fsck.ext4 -f`

**Purpose:** `-f` overrides the "this filesystem is already clean, skipping" shortcut. Useful for auditing.

```bash
sudo fsck.ext4 -f "$LOOP_DEV"
echo "exit=$?"
sudo tune2fs -l "$LOOP_DEV" | grep -E 'Filesystem state|Last checked|Check interval'
```

**Human-Readable Breakdown:**
> "Hey `fsck.ext4`, **force** a full check on the loop device. `-f` ignores the 'clean' superblock flag and runs all five passes anyway. Print the exit code. Then `tune2fs -l` shows three fields confirming the check ran: filesystem state, last-checked timestamp, and the check interval."

**Reading it left to right:**
- `-f` → "**f**orce — run even if the FS believes itself clean."
- `tune2fs -l | grep -E` → "extract three timestamp/state fields."

**The story:** Without `-f`, `fsck.ext4` is intentionally lazy: if the superblock state byte is `clean` and the mount-count and check-interval thresholds aren't tripped, it exits immediately with exit code 0 and writes "clean" to stdout. `-f` forces all five passes regardless. Use `-f` when you have **reason to suspect** corruption that didn't trip the clean flag — for example, after a power loss where the controller flushed but the journal might be incomplete.

**Expected output:**

```
e2fsck 1.46.5 (30-Dec-2021)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
LAB118: 11/51200 files (0.0% non-contiguous), 8745/51200 blocks
exit=0
Filesystem state:         clean
Last checked:             Tue May 27 11:02:34 2026
Check interval:           0 (<none>)
```

**Switches**

| Token | Meaning |
|---|---|
| `-f` | Force full check |
| `tune2fs -l` | List superblock |
| `Filesystem state` | `clean` / `not clean` |
| `Last checked` | Last successful fsck timestamp |
| `Check interval` | Periodic-check window (0 = disabled) |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `-f` skipped anyway | You also need `-y` if the FS is marked dirty; combine `-fy` |
| `Last checked` didn't update | Run with `sudo`; non-root reads cached state |
| `Check interval` is 30 days | Default on some RHEL builds; disable with `tune2fs -i 0 DEV` |

---

### Task 7 — Briefly mount, write data, unmount cleanly

**Purpose:** Populate the filesystem with realistic content so the next-task corruption scenario has something to find.

```bash
sudo mkdir -p /mnt/lab118
sudo mount "$LOOP_DEV" /mnt/lab118
findmnt /mnt/lab118

sudo install -d /mnt/lab118/data
echo "Lab 118 sample file" | sudo tee /mnt/lab118/data/sample.txt >/dev/null
sudo dd if=/dev/urandom of=/mnt/lab118/data/random.bin bs=1M count=50 status=none
ls -lh /mnt/lab118/data
df -hT /mnt/lab118

sudo sync
sudo umount /mnt/lab118
findmnt /mnt/lab118 || echo "unmounted cleanly — ready for next task"
sudo tune2fs -l "$LOOP_DEV" | grep -E 'Filesystem state|Mount count'
```

**Human-Readable Breakdown:**
> "Hey shell, mount the loop device at `/mnt/lab118`, drop a small text file and a 50MB random binary into a `data/` sub-directory, then `sync` and unmount cleanly. After unmount, `tune2fs -l` should report filesystem state `clean` and the mount counter incremented to 1."

**Reading it left to right:**
- `mount DEV PATH` → "attach device at path."
- `install -d PATH` → "create directory."
- `tee FILE` → "write stdin to file."
- `dd if=/dev/urandom` → "fill with random bytes (real entropy)."
- `sync` → "flush write cache."
- `umount PATH` → "detach the filesystem."
- `tune2fs -l | grep` → "confirm post-unmount state."

**The story:** A freshly formatted, never-mounted filesystem is *too* clean for an interesting `fsck` lab — there are no inodes to verify, no directories to traverse. Populating it with 50MB of random data exercises the journal, inode table, and group bitmaps. The `sync`-then-`umount` sequence guarantees a clean shutdown, which is the **precondition** for Task 8 (forced check on a clean FS) and the **contrast** for Task 9 (simulated dirty state).

**Expected output:**

```
TARGET     SOURCE     FSTYPE OPTIONS
/mnt/lab118 /dev/loop0 ext4   rw,relatime,seclabel
total 51M
-rw-r--r--. 1 root root 50M May 27 11:05 random.bin
-rw-r--r--. 1 root root  20 May 27 11:05 sample.txt
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/loop0     ext4  186M   51M  121M  30% /mnt/lab118
unmounted cleanly — ready for next task
Filesystem state:         clean
Mount count:              1
```

**Switches**

| Token | Meaning |
|---|---|
| `mount DEV TARGET` | Attach |
| `install -d` | Create directory |
| `tee FILE` | Capture stdin to file |
| `dd if=/dev/urandom` | Random bytes |
| `sync` | Flush write cache |
| `umount PATH` | Detach |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `mount: special device /dev/loop0 does not exist` | Loop detached; re-attach with `losetup` |
| `target is busy` on `umount` | Process inside; `lsof +D /mnt/lab118` |
| `Mount count` still 0 | Re-mount + re-unmount to increment |

---

### Task 8 — Force a full check on the populated (clean) filesystem

**Purpose:** Practice the **scheduled audit** pattern: run a full fsck on a healthy, populated filesystem.

```bash
findmnt "$LOOP_DEV" || echo "$LOOP_DEV not mounted — proceeding"
sudo fsck.ext4 -fy "$LOOP_DEV"
echo "exit=$?"
sudo tune2fs -l "$LOOP_DEV" | grep -E 'Filesystem state|Last checked|Mount count'
```

**Human-Readable Breakdown:**
> "Hey shell, re-confirm the loop device is unmounted. Then `fsck.ext4 -fy`: **f**orce a full check and answer **y**es to every prompt (there shouldn't be any prompts on a clean FS, but `-y` is the safe default for scripted audits). Print the exit code and the post-check state."

**Reading it left to right:**
- `findmnt DEV || echo` → "safety check; fallback message."
- `fsck.ext4 -fy DEV` → "force + yes-to-all."
- `tune2fs -l | grep` → "read post-check state."

**The story:** This is the **audit pattern**: scheduled, scripted, non-interactive. In production, a monthly cron job might detach a snapshot volume, `losetup` it, `fsck.ext4 -fy` it, capture the exit code, and re-attach if exit was 0. The exit code is the entire audit result — anything nonzero pages the on-call. `-fy` together is safe **only when the filesystem is unmounted** (Task 4's habit) — otherwise `fsck` will refuse anyway, but defense-in-depth matters.

**Expected output:**

```
/dev/loop0 not mounted — proceeding
e2fsck 1.46.5 (30-Dec-2021)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
LAB118: 13/51200 files (0.0% non-contiguous), 21577/51200 blocks
exit=0
Filesystem state:         clean
Last checked:             Tue May 27 11:08:22 2026
Mount count:              1
```

**Switches**

| Token | Meaning |
|---|---|
| `-fy` | Force + yes-to-all |
| `-p` | Preen mode (auto-fix safe; abort otherwise) |
| `-y` | Yes-to-all (use with care) |
| `tune2fs -l` | Verify state post-check |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `exit=1` | Errors found and corrected; not a failure, but investigate why |
| `exit=2` | Reboot recommended (rare on a data volume) |
| `exit=4` | Errors uncorrectable in current mode; try `-y` or restore from backup |
| `exit=8` | `fsck` operational error (out of memory, bad superblock); copy backup superblock with `e2fsck -b 32768` |

---

### Task 9 — Simulate a dirty state and watch journal replay + fsck recovery

**Purpose:** Force the filesystem into a "needs check" state and re-run `fsck` to see it transition `not clean` → `clean`.

```bash
sudo tune2fs -E force_fsck "$LOOP_DEV"
sudo tune2fs -l "$LOOP_DEV" | grep -E 'Filesystem state'

sudo mount "$LOOP_DEV" /mnt/lab118
findmnt /mnt/lab118
sudo umount /mnt/lab118
sudo tune2fs -l "$LOOP_DEV" | grep -E 'Filesystem state|Mount count'

sudo fsck.ext4 -fy "$LOOP_DEV"
echo "exit=$?"
sudo tune2fs -l "$LOOP_DEV" | grep -E 'Filesystem state|Last checked'
```

**Human-Readable Breakdown:**
> "Hey `tune2fs`, set the special flag `force_fsck` on the loop device — this tells the kernel 'next time you mount me, you must run fsck.' Mount once and unmount; that **journal replay** runs automatically. Then re-run `fsck.ext4 -fy` to clear the flag and return the state to `clean`. Three `tune2fs -l` inspections sandwich the operation so you can watch the state transition."

**Reading it left to right:**
- `tune2fs -E force_fsck DEV` → "extended option: set the force-fsck flag."
- `mount DEV PATH` → "mount; on next access, journal replays."
- `umount PATH` → "detach."
- `fsck.ext4 -fy DEV` → "force check + yes to repairs."

**The story:** Real-world ext4 corruption is rare on modern hardware, so we **simulate** it with `tune2fs -E force_fsck`. This is the cleanest way to demonstrate the recovery flow without actually damaging anything. In production, the same state transition happens when a kernel panic interrupts a write: on reboot, the FS is marked dirty, mount-time journal replay handles most of it, and `fsck.ext4 -y` finishes the remaining checks. The `force_fsck` flag is one-shot — it auto-clears after the next successful check.

**Expected output:**

```
Filesystem state:         clean with errors        # forced
TARGET     SOURCE     FSTYPE OPTIONS
/mnt/lab118 /dev/loop0 ext4   rw,relatime,seclabel
Filesystem state:         clean with errors
Mount count:              2

e2fsck 1.46.5 (30-Dec-2021)
LAB118 contains a file system with errors, check forced.
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
LAB118: 13/51200 files (0.0% non-contiguous), 21577/51200 blocks
exit=1
Filesystem state:         clean
Last checked:             Tue May 27 11:14:08 2026
```

**Switches**

| Token | Meaning |
|---|---|
| `tune2fs -E force_fsck` | Set forced-check flag (one-shot) |
| `mount`/`umount` | Triggers journal replay on remount |
| `fsck.ext4 -fy` | Force + yes-to-all to clear the flag |
| `Filesystem state` | Post-mount: `clean` or `clean with errors` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `force_fsck` flag won't set | Older `tune2fs`; manually corrupt with `debugfs -w` (advanced; out of scope) |
| State stuck at `clean with errors` | Re-run `fsck.ext4 -fy`; flag clears only after a successful check |
| `exit=1` confused as failure | **Code 1 = errors corrected**, which is the success path for this task |

---

### Task 10 — Capstone: deliverable summary + full cleanup

**Task statement:** *"Write a summary file capturing the before/after `tune2fs -l` state, the `fsck` exit code, and a snippet of verbose check output. Then unmount any leftover mounts, detach the loop device, delete the loop image, and remove the mount-point and lab directories."*

```bash
mkdir -p ~/lab118-deliverables
SUMMARY=~/lab118-deliverables/lab118-summary.txt
{
  echo "=== Lab 118 — Filesystem Consistency with fsck ==="
  echo "Date: $(date -Is)"
  echo "Host: $(hostname)"
  echo "Loop device: $LOOP_DEV"
  echo "Loop image:  $LOOP_IMG"
  echo
  echo "--- blkid ---"
  sudo blkid "$LOOP_DEV"
  echo
  echo "--- post-check tune2fs state ---"
  sudo tune2fs -l "$LOOP_DEV" | grep -E 'volume name|UUID|state|Last checked|Mount count|Maximum mount count|Block count|Inode count'
  echo
  echo "--- last fsck pass output ---"
  sudo fsck.ext4 -nv "$LOOP_DEV" 2>&1 | tail -20
  echo
  echo "--- end of summary ---"
} | tee "$SUMMARY" >/dev/null

ls -l "$SUMMARY"
cat "$SUMMARY"

cat <<'YAML'
- name: Audit ext4 filesystem on detached snapshot volume
  ansible.builtin.command:
    cmd: "fsck.ext4 -fy {{ device }}"
  register: fsck_result
  failed_when: fsck_result.rc not in [0, 1]
  changed_when: fsck_result.rc == 1
YAML

findmnt /mnt/lab118 && sudo umount /mnt/lab118
sudo losetup -d "$LOOP_DEV"
losetup -l | grep "$LOOP_IMG" || echo "loop device detached"
rm -f "$LOOP_IMG"
sudo rmdir /mnt/lab118 2>/dev/null || true
rm -rf ~/lab118
ls ~/lab118 2>/dev/null || echo "lab118 workspace removed"
```

**Human-Readable Breakdown:**
> "Hey shell, build a `lab118-summary.txt` artifact with the date, host, loop device, `blkid`, post-check `tune2fs` excerpt (8 fields), and the tail of a final dry-run for evidence. Show the Ansible equivalent with proper `failed_when` / `changed_when` handling of `fsck` exit codes (0 and 1 are both acceptable). Then unmount only if needed, detach the loop, delete the loop image, remove the mount point, and remove the lab workspace."

**Reading it left to right:**

| Block | What it does |
|---|---|
| `{ ... } \| tee FILE >/dev/null` | Sub-shell output to file; terminal echo suppressed |
| `tune2fs -l \| grep -E 'pat1\|pat2'` | Extract 8 useful fields |
| `fsck.ext4 -nv \| tail -20` | Final read-only check; last 20 lines for the report |
| Heredoc YAML | Ansible with `failed_when: fsck_result.rc not in [0, 1]` |
| `findmnt && umount` | Conditional unmount |
| `losetup -d DEV` | Detach loop |
| `rm -f FILE` | Delete loop image |
| `rmdir DIR` | Remove empty mount point |

**The story:** The Ansible stanza is the production-grade equivalent. The key idea is **`failed_when: fsck_result.rc not in [0, 1]`** — code 0 means clean, code 1 means errors-found-and-corrected (which is success), but codes 2/4/8 are real failures that should page on-call. The `changed_when: fsck_result.rc == 1` means "report this task as changed only if errors were actually fixed." This pattern is the difference between a lazy `command:` wrap and a thoughtful one.

The cleanup is in strict reverse-order of setup: unmount → detach loop → delete image → remove directories. Skipping the loop detach is a common mistake that leaks `/dev/loopN` slots until the next reboot.

**Expected output:**

```
-rw-r--r--. 1 ec2-user ec2-user 798 May 27 11:16 /home/ec2-user/lab118-deliverables/lab118-summary.txt
=== Lab 118 — Filesystem Consistency with fsck ===
Date: 2026-05-27T11:16:00-04:00
Host: lab1.example.com
Loop device: /dev/loop0
Loop image:  /home/ec2-user/lab118/lab118.img

--- blkid ---
/dev/loop0: UUID="11111111-2222-3333-4444-555555555555" BLOCK_SIZE="4096" TYPE="ext4" LABEL="LAB118"

--- post-check tune2fs state ---
Filesystem volume name:   LAB118
Filesystem UUID:          11111111-2222-3333-4444-555555555555
Filesystem state:         clean
Last checked:             Tue May 27 11:14:08 2026
Mount count:              2
Maximum mount count:      -1
Block count:              51200
Inode count:              51200

--- last fsck pass output ---
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
LAB118: 13/51200 files (0.0% non-contiguous), 21577/51200 blocks

--- end of summary ---
loop device detached
lab118 workspace removed
```

**Switches**

| Token | Meaning |
|---|---|
| `tee FILE` | Capture sub-shell output |
| `tune2fs -l \| grep` | Filter superblock fields |
| `fsck.ext4 -nv \| tail -20` | Verbose dry-run, last 20 lines |
| `losetup -d DEV` | Detach loop device |
| `rm -f FILE` | Delete loop image |
| `rmdir DIR` | Remove empty directory |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `tee: cannot create` | Wrong path or no permission |
| `losetup: cannot detach: device busy` | Still mounted somewhere; `findmnt --source DEV` to locate |
| `rmdir: failed: Directory not empty` | Mount still active; check `findmnt /mnt/lab118` |
| Ansible task fails on rc=1 | Ensure `failed_when` lists both 0 and 1 |
| Ansible task always reports `changed` | Add the `changed_when: rc == 1` clause |

---

## ✅ Lab Checklist (10 Tasks)

- [ ] 01 Pre-flight: refuse to touch `/`, identify safe targets
- [ ] 02 Create 200MB loop image and attach as `/dev/loopN`
- [ ] 03 `mkfs.ext4 -F -L LAB118` on the loop device
- [ ] 04 `findmnt` safety check (mandatory habit)
- [ ] 05 Dry-run check: `fsck.ext4 -n` and `-nv`
- [ ] 06 Force a full check: `fsck.ext4 -f`; inspect `tune2fs -l`
- [ ] 07 Mount, populate with 50MB random data, unmount cleanly
- [ ] 08 Full check on populated FS: `fsck.ext4 -fy`
- [ ] 09 Simulate dirty state with `tune2fs -E force_fsck`; re-check
- [ ] 10 Summary deliverable + `losetup -d` + image delete + mount-point cleanup

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| `fsck` on mounted filesystem | Refused — or worse, silent corruption | **Always `findmnt` first** |
| `fsck` on `/` of a running system | System unbootable on next reboot | Use rescue media; never live |
| Read exit code 1 as failure | Page on-call unnecessarily | Code 1 = errors **corrected**; success path |
| Skipped `-f` on clean FS | "Already clean" — exits without check | Add `-f` for forced audit |
| Forgot to detach loop | Leaked `/dev/loopN` slot | `losetup -d` in cleanup |
| Used `-y` on production without backup | Irreversible repairs | Always `-n` first, then `-y` with backup ready |
| Confused `fsck.xfs` with `xfs_repair` | `fsck.xfs` is a no-op; only checks if FS is mountable | Use `xfs_repair` for XFS |
| Lost the loop image path | Cleanup leaves orphan file | Always store path in a variable |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize the exit-code table — 0 / 1 / 2 / 4 are the four common codes.
- Be ready to explain *"why not fsck on a mounted filesystem?"* — kernel/disk superblock divergence.

**RHCE candidate**
- The Ansible pattern: `register:` the result, `failed_when: rc not in [0, 1]`, `changed_when: rc == 1`. Practice writing this from memory.

**SRE / Platform**
- Detached-snapshot audits: monthly cron job runs `fsck.ext4 -fy` on each volume snapshot; exit codes other than 0 or 1 page on-call.

**DevOps**
- CI image build: end of `kickstart`/`packer` flow runs `fsck.ext4 -fn` on every ext4 filesystem in the image; any nonzero exit fails the build.

**AI / MLOps**
- Scratch volumes that survive a training-job power loss: `fsck.ext4 -y` is the recovery step before re-mount; track exit codes in your ML pipeline metrics.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 117 — Format Partition with Ext4 | Provides the format step this lab audits |
| Lab 119 — Inspect Filesystem Features (dumpe2fs) | Goes deeper into the same superblock `fsck` updates |
| `xfs_repair` for XFS | Same idea, different filesystem; XFS doesn't have `fsck` |
| Rescue Boot from Installation Media | Required path for `fsck` on `/` (out of scope here) |
| Disk Encryption with LUKS | LUKS-wrapped filesystems still need `fsck` after unlock |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
