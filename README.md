![ShardFS · Distributed storage](cover.png)

# ShardFS

**File storage that keeps working when a storage machine fails.** ShardFS keeps copies of every file on several machines. If a storage machine stops, people can keep downloading while the missing copies are rebuilt.

![The ShardFS dashboard as one of five machines fails, its copies are restored and it returns](images/recovery.gif)

*One of five machines fails. All the data gets its full set of copies back before the machine returns. Timers are shortened for the recording.*

## Why it matters

Disks die and machines drop off the network. Good storage makes that a non-event: nobody loses a file, and nobody has to step in to fix it.

## What it does

- **Repairs itself.** When a storage machine stops responding, lost copies are made again automatically.
- **Never shows a half-finished file.** If two people replace a file at once, readers get one complete version.
- **Protects your local copy.** A failed download leaves the old file untouched.
- **Checks every download** against the original, and spots damaged data.
- **Grows with you.** Add a machine and files spread out to use it.
- **Shows what is happening** on a live dashboard.

## Results

Measured on one laptop running all the machines.

| Test | Result |
|---|---|
| Any two of five machines stopped | **All 10 combinations** still returned the correct file |
| Downloads while repairing | **20 of 20** matched the original |
| Speed with four users at once | **102.7 MiB/s** down, **39.7 MiB/s** up |

Files had all three copies in place before the machines were stopped. Speeds are with storage held in memory.

## Built with

Go, gRPC, SQLite and Docker.

---

[More projects](https://github.com/eatncodee) · Source code is private.
