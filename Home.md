<!-- Single-file edition: the eight pages under wiki/en merged into one; each H1 is one page, split back by H1 if needed. -->

# fakedisk

fakedisk packs an entire directory tree and every file content into **one ordinary file**, then gives you a DOS-style shell and a Win32 GUI to work with it.
It behaves like a small drive, but it is not a disk image — no drive letter ever shows up in Explorer.

- One file per disk: copy it anywhere, open it there
- Four standalone programs, no installer, nothing beyond Windows system libraries
- **Readers and writers are separate programs**: the read-only build never touches the container
- The container format is public — write your own parser if you want to

## Where to start

| I want to… | Read |
|---|---|
| Try it out first | [Getting Started](#getting-started) |
| Put files in or take them out | [Command Reference](#command-reference) or [GUI](#gui) |
| Write a parser or build on it | [Container Format](#container-format) |
| Compile from source | [Building](#building) |
| Understand why it is built this way | [Design Notes](#design-notes) |
| Fix a problem | [FAQ](#faq) |

## The four programs

| Program | Form | Can it modify the disk |
|---|---|---|
| `fakedisk-dos-manager.exe` | command line | yes, every change is written back immediately |
| `fakedisk-dos.exe` | command line | no, modifying commands are rejected |
| `fakedisk-windows-manager.exe` | GUI | yes, drag-and-drop import included |
| `fakedisk-windows.exe` | GUI | no, edit buttons answer "you do not have permission" |

**Most people only need `fakedisk-windows-manager.exe`.**

## Download and license

The four executables are on the repository's Releases page. To build them yourself, see [Building](#building).

Licensed under GPL-3.0: use, study, share and modify freely. If you distribute the software or a modified version, the same license and the corresponding source have to travel with it.


---

# Getting Started

From nothing to "the file is inside the disk" takes about two minutes.

## 1. Get the programs

Download the four executables from the Releases page and put them in one folder.
They do not depend on each other, but keeping them together is tidier. No installation, no .NET, no VC++ runtime.

## 2. Start the command line version

Open a terminal in that folder (type `cmd` in Explorer's address bar) and run:

```
fakedisk-dos-manager.exe
```

You get:

```
fakedisk-dos-manager v1.0 - Single-file virtual disk CLI tool (read/write)
Type help for commands; exit to quit.

FDISK:\>
```

`FDISK:\>` means **nothing is mounted yet** — next you either create a new disk or open an existing one.

> Do not double-click the command line build: the window flashes and closes. Run it from a terminal, or use the GUI build.

## 3. Create a disk

```
FDISK:\> format demo.fdk 64M /v:MYDISK
Created and mounted fakedisk: demo.fdk (capacity 64.00 MB, label MYDISK)
demo:\>
```

The prompt changes from `FDISK:\>` to `demo:\>` — **the drive letter comes from the container's file name**.
`demo.fdk` is the disk, and right now it is just an ordinary file on your hard drive.

Capacity accepts `K` / `M` / `G`; omit it and you get 64M.

> `format` overwrites a file of the same name without warning. See [Command Reference](#command-reference).

## 4. Create directories, put files in

```
demo:\> mkdir \pics
demo:\> copy C:\Users\me\photo.png /pics/photo.png
Imported: C:\Users\me\photo.png -> /pics/photo.png
```

**`copy` does not create missing directories** — make the parent with `mkdir` first, otherwise the import is refused because the target directory does not exist.

To bring in a whole folder at once, use `xcopy`, which does create its target:

```
demo:\> xcopy D:\project\assets /assets
```

## 5. Look at what is inside

```
demo:\> dir /pics
```

```
 Volume in drive demo is MYDISK
 Directory: /pics

<DIR>                   --               .
<DIR>                   --               ..
12345        ---A       2026-11-13 17:49 photo.png

 1 File(s)  12345 B bytes
 0 Dir(s)  64.00 MB free (of 64.00 MB)
```

Text files can be printed straight out of memory with `type /pics/readme.txt` — nothing is written to disk.

## 6. Take it back out

```
demo:\> export /pics/photo.png D:\photo_copy.png
Exported: /pics/photo.png -> D:\photo_copy.png
```

Export is byte for byte: same content, no re-encoding, no loss.

## 7. Quit

```
demo:\> exit
Saved and exited
```

`exit` and `close` ("Closed and saved") both finish up; every change was already written back as it happened.

## Switch to the GUI

```
fakedisk-windows-manager.exe demo.fdk
```

Or start it without arguments and use **File → Open Disk**. See [GUI](#gui).

## Prefer read-only?

Open the same container with `fakedisk-dos.exe demo.fdk` or `fakedisk-windows.exe demo.fdk`:
browse, preview, export, verify and run all work, but every modification is refused — and **the container's MD5 and modification time do not change at all**.

That is the build to hand to somebody else, or to use when you just want to read.


---

# Command Reference

Two command line programs: `fakedisk-dos-manager.exe` (read/write) and `fakedisk-dos.exe` (read-only).
Same interface, same output, same prompt — the read-only build simply refuses the modifying commands at the entry point.

## Starting

```
fakedisk-dos-manager.exe              starts at FDISK:\>, waiting for format or open
fakedisk-dos-manager.exe demo.fdk     opens the given container directly
```

The prompt is `FDISK:\>` while nothing is mounted. Once mounted it becomes `<container>:\>`, and **the drive letter comes from the container's file name**:
`demo.fdk` → `demo:\>`, `w.fdk` → `w:\>`, `big.fdk` → `big:\>`.
After `cd` the prompt also carries the internal path, for example `w:/docs>`.

## Path rules

- `/` and `\` are equivalent; internally everything is normalized to `/`
- Relative paths, `.` and `..` are supported
- Quote paths that contain spaces
- **Wildcards are not supported**: `dir /docs/*.txt` answers "Path does not exist". List the directory and read the output instead

## Command summary

| Command | Syntax | Available read-only | Purpose |
|---|---|---|---|
| `help` | `help` | yes | Show the command list |
| `format` | `format <file> [capacity] [/v:label]` | no | Create a container and mount it |
| `open` | `open <file>` | yes | Open an existing container |
| `close` | `close` | yes | Close the current container (read/write build saves) |
| `dir` | `dir [path]` | yes | List a directory |
| `cd` | `cd <path>` | yes | Change directory; `cd\` returns to the root |
| `mkdir` | `mkdir <path>` | no | Create a directory |
| `rmdir` | `rmdir <path>` | no | Remove a directory (see the warning below) |
| `del` | `del <path>` | no | Delete a file |
| `copy` | `copy <external file> <internal path>` | no | Import one file |
| `xcopy` | `xcopy <external dir> <internal dir>` | no | Import a directory recursively |
| `export` | `export <internal path> <external file>` | yes | Export a file |
| `type` | `type <path>` | yes | Print a text file from memory |
| `attr` | `attr <path> [+R\|-R][+H\|-H][+S\|-S][+A\|-A]` | no | Show or change attributes |
| `ren` | `ren <path> <new name>` | no | Rename |
| `move` | `move <source> <dest>` | no | Move an entry |
| `touch` | `touch <path>` | no | Update the modification time |
| `vol` | `vol [new label]` | display only | Show or set the volume label |
| `info` | `info` | yes | Disk information |
| `fsck` | `fsck` | yes | Verify container integrity |
| `defrag` | `defrag` | no | Defragment the data area |
| `run` | `run <path>` | yes | Open an internal file / run an internal program |
| `cls` | `cls` | yes | Clear the screen |
| `exit` | `exit` | yes | Exit (the read/write build saves) |

On a read-only build, a refused command answers:

```
Read-only tool: del requires fakedisk-dos-manager.exe
```

## Aliases

| Alias | Same as |
|---|---|
| `?` | `help` |
| `ls` | `dir` |
| `md` | `mkdir` |
| `rd` | `rmdir` |
| `erase` | `del` |
| `rename` | `ren` |
| `chkdsk` | `fsck` |
| `quit` | `exit` |

## Command details

### format
```
format demo.fdk 64M /v:MYDISK
Created and mounted fakedisk: demo.fdk (capacity 64.00 MB, label MYDISK)
```
Capacity accepts `K` / `M` / `G`; the default is 64M. The label is optional.
Capacity is **virtual**: it is only used to report free space, nothing is preallocated — `demo.fdk` starts out a few KB in size.

> ⚠ **`format` overwrites a file of the same name with an empty disk — no prompt, no backup.**
> To keep the old disk, give the new one a different name, or rename the old container first.

### open / close
```
open demo.fdk
Opened: demo.fdk (label MYDISK, used 152 B / 64.00 MB)

close
Closed and saved
```
`close` finishes up the current container; the read/write build writes the changes here, the read-only build writes nothing at all.

### dir
```
dir /pics
 Volume in drive demo is MYDISK
 Directory: /pics

<DIR>                   --               .
<DIR>                   --               ..
12345        ---A       2026-11-13 17:49 photo.png

 1 File(s)  12345 B bytes
 0 Dir(s)  64.00 MB free (of 64.00 MB)
```
The attribute column is explained in [Container Format](#container-format): `R` read-only, `H` hidden, `S` system, `A` archive; `-` means the bit is clear.

### cd
```
cd /pics
demo:/pics> cd ..
demo:\>
```
`cd\` jumps straight to the root. A path that does not exist answers "Directory does not exist".

### mkdir / rmdir
```
mkdir \pics
```
**Silent on success** — confirm with the prompt and `dir`. Creating a duplicate name is refused and the existing entry is left untouched.

> ⚠ **Known issue: `rmdir` deletes the directory *and everything inside it*, with no confirmation.**
> The help text says "remove empty directory", but the current implementation calls the same recursive removal as `del`.
> Until that changes, run `dir` first, or `move` the files out before removing the directory.

### del
```
del /pics/photo.png
```
Also **silent on success**. Using `del` on a directory answers `Is a directory (use rmdir for directories)`.

### copy
```
copy C:\Users\me\photo.png /pics/photo.png
Imported: C:\Users\me\photo.png -> /pics/photo.png
```
The parent directory has to exist already. If it does not, the import is refused because the target directory does not exist.
Importing tries LZNT1 compression automatically, and **keeps the compressed form only if it is actually smaller** — text and source get smaller, already-compressed images and video are stored as they are.

### xcopy
```
xcopy D:\project\assets /assets
```
Imports a directory recursively, and creates the target directory itself (unlike `copy`).

### export
```
export /pics/photo.png D:\photo_copy.png
Exported: /pics/photo.png -> D:\photo_copy.png
```
Byte for byte. If the destination file is locked by another program, the export is refused.

### type
```
type /docs/hello.txt
```
Decompressed and printed from memory — no temporary file. Text only; binary content will flood the console.

### attr
```
attr /docs/hello.txt +R
/docs/hello.txt attributes -> R--A
```
Without an attribute argument it **queries** and prints the current value. The four bits are R/H/S/A; `+` sets, `-` clears.

### ren / move / touch
```
ren /docs/hello.txt hi.txt            rename to hi.txt (new name only, not a full path)
move /docs/hi.txt /docs/sub/hi.txt    move into another directory
touch /docs/hi.txt                    set the modification time to now
```
All three are **silent on success**.

### vol
```
vol
 Volume in drive demo is MYDISK

vol NEWVOL        sets the label, silently
```

### info
```
Disk file : demo.fdk
Label     : MYDISK
Capacity  : 64.00 MB
Used      : 152 B (152 bytes)
Stored    : 152 B
Free      : 64.00 MB
Compressed: No
Format v. : 1
```
`Used` is the total uncompressed size, `Stored` is what those files actually occupy inside the container — if the two differ, compression was applied.

### fsck
```
fsck
fsck: no errors found (TOC CRC, offsets and all file contents verified)
```
Every file is decompressed and its CRC recomputed, and data offsets are checked for out-of-range and overlapping entries.
Run this first whenever a container will not open or an export looks wrong.

### defrag
```
defrag
Data area defragmented: stored 152 B
```
Deleting files leaves holes in the data area; `defrag` rebuilds it and squeezes the holes out.

### run
```
run /tools/runme.bat
```
Text goes to the built-in viewer, images to a GDI+ preview, programs and everything else are extracted to
`%TEMP%\fakedisk_extract\<container>\` and handed to the system. **This is the only step that writes content to disk.**

### cls / exit
`cls` clears the screen; `exit` or `quit` leaves, saving first in the read/write build (`Saved and exited`).

## Error messages

| Message | Cause |
|---|---|
| `Path does not exist` | wrong path, missing directory, or a wildcard |
| `Directory does not exist` | `cd` target does not exist |
| `Is a directory (use rmdir for directories)` | `del` used on a directory |
| `Not a directory (use del for files)` | `rmdir` used on a file |
| `No disk is currently open` | no `format` or `open` yet |
| `Open failed: …` | `open` target missing or unreadable |
| `Read-only tool: <cmd> requires fakedisk-dos-manager.exe` | the read-only build refused a modifying command |
| `Usage: <cmd> …` | required arguments missing |

A handful of messages (a duplicate name, a missing target directory, and the OS detail inside `Open failed:`) are still emitted in Chinese even when `FAKEDISK_LANG=en`. See [FAQ](#faq).

## Language

Command line output follows the `FAKEDISK_LANG` environment variable:

```
set FAKEDISK_LANG=en
fakedisk-dos-manager.exe demo.fdk     everything in English
```

`en` / `english` selects English, `zh` / `cn` Chinese, unset follows the system language.


---

# GUI

Two Win32 programs: `fakedisk-windows-manager.exe` (read/write) and `fakedisk-windows.exe` (read-only).
Same window, same menus — the difference is whether they can change anything.

## Opening

```
fakedisk-windows-manager.exe                 start empty, then File → Open Disk
fakedisk-windows-manager.exe demo.fdk        open the given container
```

## Layout

- Left: directory tree
- Right: file list with columns **Name / Size / Type / Attr / Modified**
- Bottom: status bar (current view, item counts)

## Menus

| Menu | Contents |
|---|---|
| File | Open disk, new disk, import, export |
| Edit | New folder, rename, delete, attributes |
| Tools | `fsck` verify, defrag, run |
| View | Desktop view / list view |
| Language | 中文 / English |
| Help | About |

`windows-manager` additionally supports **creating a new disk** and **drag-and-drop import** (drop a file or a folder onto the window).

## Two views

- **List view**: the familiar detail list, easy to scan by column
- **Desktop view**: the right pane becomes a desktop-style large-icon grid (48 px system icons, auto-arranged); the status bar names the current view

Double-click behaviour is **identical in both views** — switching only changes how it looks.

## Double-click actions

| Type | Behaviour |
|---|---|
| Text | Built-in text viewer |
| Image | GDI+ rendered preview |
| Program / anything else | Extracted to `%TEMP%\fakedisk_extract\<container>\` and opened by the system |

**File data is always read in memory.** Only "run a program" writes to disk, and only into that temporary directory, never into the container.

## What the read-only build changes

`fakedisk-windows.exe` looks exactly the same, but:

- Edit buttons **are clickable** — clicking one pops up "you do not have permission"
- **Drag and drop is refused**
- Browse, preview, export, verify and run work normally
- After closing, the container's MD5 and modification time **are unchanged**

The point of the design: when you hand a disk to somebody else, give them the read-only build and they cannot misfire even by accident.

## Language

**Language → 中文 / English** switches instantly: menus, list headers, status bar, dialogs, message boxes, About box and title bar all follow.

The choice is stored in the registry under `HKCU\Software\fakedisk\Lang` and survives a restart. On first run, with nothing stored, it follows the system language (a Chinese system starts in Chinese).


---

# Container Format

A fakedisk container is an ordinary file. The complete specification lives in
[FORMAT.md](https://github.com/SYSICio/fakedisk/blob/main/FORMAT.md) at the repository root;
this page is the summary that tells you whether you want to write your own parser.

## Layout

```
┌───────────────────────────────────────────┐
│ FDISK_HEADER (fixed, 96 bytes)             │
├───────────────────────────────────────────┤
│ directory table TOC (tree, serialized)     │
├───────────────────────────────────────────┤
│ data area DATA (contents, LZNT1 as needed) │
└───────────────────────────────────────────┘
```

Little-endian throughout, file names in UTF-8.

## Header (96 bytes)

| Offset | Size | Field | Notes |
|---|---|---|---|
| 0 | 8 | magic | fixed `46 44 49 53 4B 30 31 00`, i.e. `FDISK01\0` |
| 8 | 2 | version | format version, currently 1 |
| 10 | 2 | flags | bit0 marks the presence of compressed entries |
| 12 | 32 | volume_label | label, UTF-8, zero-padded |
| 44 | 8 | total_capacity | virtual capacity, used to report free space |
| 52 | 8 | toc_offset | start of the directory table |
| 60 | 8 | toc_size | length of the directory table |
| 68 | 8 | data_offset | start of the data area |
| 76 | 8 | data_size | length of the data area |
| 84 | 4 | toc_crc32 | CRC-32 of the directory table |
| 88 | 4 | header_crc32 | CRC-32 of bytes 8..87 |
| 92 | 4 | reserved | reserved |

## Directory node

A root node comes first, then children recursively, **directories before files**. Each node carries:

| Field | Notes |
|---|---|
| type | 0 file / 1 directory |
| attr | bit0 read-only, bit1 hidden, bit2 system, bit3 archive |
| name_len + name | UTF-8, no `/`, `\` or NUL |
| created / modified | Unix seconds |
| file_size | **uncompressed** size |
| data_offset | offset inside the data area |
| stored_size | bytes actually occupied |
| compressed | 0 raw / 1 LZNT1 |
| crc32 | CRC-32 of the uncompressed content |
| child_count | number of children (directories only) |

A file entry has 49 fixed bytes, excluding the name.

## Data area

- Uncompressed: raw bytes, `stored_size == file_size`
- Compressed: Windows **LZNT1** (`RtlCompressBuffer` / `RtlDecompressBuffer` from ntdll), `stored_size < file_size`
- Deleting files leaves holes; `save` / `defrag` rebuild the data area so it stays compact

## Validation

On open: magic → header CRC → directory table CRC.
`fsck` goes one step further: every file is decompressed, its content CRC recomputed, and offsets checked for out-of-range and overlapping entries.

## Parsing it yourself

1. Read the 96-byte header, check the magic and both CRCs
2. Read `toc_size` bytes at `toc_offset` and rebuild the tree recursively
3. A file's bytes start at `data_offset` (relative to the data area) and run for `stored_size`
4. When `compressed == 1`, decompress with LZNT1 to `file_size`
5. Verify the result against `crc32`

`test/inspect_fdk.py` in the repository is a minimal working reference you can copy.


---

# Building

## Requirements

- Visual Studio with the MSVC toolset and the Windows SDK
- No third-party dependencies: C++17 + Win32 + GDI+, with LZNT1 taken from ntdll

## Compile

1. Open `src\build.bat` and point the following line at your own installation:

   ```
   call "E:\cpp\VC\Auxiliary\Build\vcvars64.bat" >nul
   ```

   That is the author's path; leaving it as is will fail. If you cannot find it, open an
   "x64 Native Tools Command Prompt" and run the `cl` lines by hand.

2. From the repository root:

   ```
   src\build.bat
   ```

One run produces four executables in `bin\`:

| Output | Sources |
|---|---|
| `fakedisk-dos.exe` | `fakedisk.cpp` + `fakedisk_dos.cpp` with `/DFDISK_READONLY` |
| `fakedisk-dos-manager.exe` | same, without the macro |
| `fakedisk-windows.exe` | `fakedisk.cpp` + `fakedisk_win.cpp` + `dialogs.cpp` + resources, with `/DFDISK_READONLY` |
| `fakedisk-windows-manager.exe` | same, without the macro |

**Read-only and read/write differ by a single macro**, so the two builds cannot drift apart.
Resources are compiled with `rc /c65001` so the Chinese text in the `.rc` is treated as UTF-8.

## Source layout

```
src\
├── fakedisk.h / fakedisk.cpp    container engine: header, tree, import/export, LZNT1, CRC, atomic save
├── fakedisk_dos.cpp             command line shell (command table + read-only rejection)
├── fakedisk_win.cpp             main window, list/desktop views, preview
├── dialogs.cpp / dialogs.h      new-disk, properties and other dialogs
├── lang.h                       L() / L8() bilingual selection
├── fakedisk.rc / resource.h     resources and control IDs
├── icon.ico / make_icon.py      icon and its generator
└── build.bat                    one run, four executables
```

Roughly 2900 lines in total, with no third-party libraries.

## Test scripts

`test\` holds the regression material — use it to check that a change broke nothing:

| File | Purpose |
|---|---|
| `cmds.txt` | a full command sequence (format / mkdir / copy / attr / ren / move / vol / fsck / export / run), fed to `fakedisk-dos-manager.exe` via redirection |
| `cmds_xcopy.txt` | recursive import on its own |
| `inspect_fdk.py` | an independent parser, to cross-check what the tools wrote |
| `gui_sendinput.py` | drives the GUI through SendInput for automation |
| `gui_deny_check.py` | verifies the read-only build really refuses edit buttons |
| `assets\` | import material |

Running the command line suite:

```
bin\fakedisk-dos-manager.exe < test\cmds.txt
```

## Committing

`*.obj`, `*.res` and `bin\` are already excluded by `.gitignore` — **do not commit build intermediates**.
`*.bat` is pinned to CRLF through `.gitattributes`, so cmd parses it correctly on other machines.

## Conventions

- When the read-only build gains a command, add it to the `kRO_CMDS` rejection list too, or the read-only build will really execute the modification
- Every user-visible string goes through `L()` / `L8()`; hard-coded Chinese will be missed by the language switch
- Changing the container structure means updating `FORMAT.md` and the `version` handling in the same change


---

# Design Notes

This page explains *why* it is built the way it is — useful when deciding whether it fits your needs, and when extending it.

## Why not a mountable drive

A real drive letter needs a file system driver: kernel signing, administrator rights, and a machine that will not boot if it goes wrong.

fakedisk takes the other road: **one ordinary file plus its own tools**.

The cost is that Explorer never shows a drive letter and you must open the container with the bundled programs. What you get:

- Green, portable, no installation
- No administrator rights
- The container is a file — mail it, commit it, back it up with normal tools
- The format is public: anyone can read it without these programs

## Why read-only and read/write are two programs

This is the most deliberate design decision in the project.

The real problem when sharing is: **the other side wants to look, but should not be able to change anything.**
A single program that can write can only be kept safe by disabling buttons in the UI — unreliable and unverifiable.

So the build is split in two: the read-only one has no write path at all, and every modifying command is rejected at the entry point.
That makes "read-only" verifiable: **the container's MD5 and modification time are identical before and after**.

The price is four executables instead of two, and a user wondering which to click — which is why the docs and the release page put
"just use `fakedisk-windows-manager.exe`" at the very top.

## Why data is read in memory

Previewing a text file or an image by decompressing it to a temporary file is slow and leaves traces (the temp directory fills with extracted copies).

fakedisk decompresses into memory and renders directly; **only "run a program" touches disk**, because Windows needs a real file to start a process.
The landing spot is fixed and predictable: `%TEMP%\fakedisk_extract\<container>\`.

## Why LZNT1

- Built into Windows (`RtlCompressBuffer` / `RtlDecompressBuffer`): no zlib, no extra binary, no licensing questions
- Perfectly reversible, which suits "what goes in comes out"
- Modest ratio, but good enough for text and source

The policy is conservative: **if compression does not make the file smaller, the file is stored raw.**
Images and video are already compressed and are not churned through the compressor for nothing.

## Why every change is written back immediately

The container is a single file. If the process dies or power fails, everything in memory is gone.
So each completed modification triggers a full atomic write: write a temporary file, then replace the original, so a half-written container never survives.

The cost is one write per modification; a long session on a large container is IO-heavy. This version favours safety over batching.

## Why CRC and fsck

A single-file container has a simple risk: one misplaced byte can make the whole directory tree unreadable, with no clue where the damage is.

So the directory table has a CRC, the header has a CRC, and every file's content has a CRC.
`fsck` decompresses everything, recomputes the CRCs, and checks that data offsets are in range and do not overlap — the only way to tell "structurally broken" from "fine".

## About "capacity"

The capacity given to `format` is **virtual**. It only exists to compute the free space shown to you; nothing is preallocated.
A 1 GB disk can occupy a few KB — how much actually fits depends on the host drive.

## About holes after deletion

Deleting a file does not shift the data area; it leaves a hole. That trades space for speed: deleting never has to move other files.
When holes pile up, `defrag` rebuilds the data area once and takes the space back.

## Not implemented yet

The specification reserves room for encryption, hard links, split volumes and compression negotiation, but this version implements none of them.
The `version` field and the 4 reserved bytes in the header exist for those upgrades.


---

# FAQ

## Why is there no drive letter in Explorer after opening a disk?

Because fakedisk is not a mountable image and never registers one.
Everything goes through the four bundled programs (command line or GUI). That trade-off is explained in [Design Notes](#design-notes).

## I created a 64M disk but the file is a few KB — is the capacity fake?

Capacity is **virtual**: it only exists so the free space can be reported. Nothing is preallocated.
What actually fits depends on the free space of the host drive.

## Can I change the capacity?

No. Capacity is fixed by `format` and there is no command to change it.
To move to a bigger disk, create a new one and `export` every file out, then `copy` them back in — there is no disk-to-disk copy command yet.

## Can it be encrypted or password protected?

Not in this version. A container is an ordinary file; any hex editor will show its contents.
The format reserves fields for encryption, but nothing is implemented.

## Can a disk be split into several files?

No. One container is one file. Use an external tool for that (the author's other project `shard`, for instance).

## Can I store executables and run them?

Yes. `run` on the command line, or a double-click in the GUI, extracts the program to `%TEMP%\fakedisk_extract\<container>\` and starts it.

**Treat it like a real hard drive**: do not `run` anything from a `.fdk` you did not make yourself.
The fact that a container can carry executables also makes it usable as a wrapper for malicious payloads — one more reason to keep `.fdk` files for data only.

## Why does Windows warn about an "unknown publisher"?

The executables are **not code signed**, and SmartScreen flags every unsigned download.
Sign them with a certificate, or build from source yourself (see [Building](#building)).

## Which Windows versions are supported?

The programs are plain Win32 + GDI+ + ntdll (LZNT1) with no runtime dependencies. The docs do not state a minimum version; they are verified on current Windows.
Very old systems (XP era) have never been tested.

## A container will not open, or an exported file looks wrong

Run `fsck` first:

```
fsck
fsck: no errors found (TOC CRC, offsets and all file contents verified)
```

It decompresses every file, recomputes the CRC, and checks offsets for out-of-range and overlapping entries.
If `fsck` reports errors, the structure is damaged — stop writing to it and copy the container somewhere safe first.

## I clicked an edit button in the read-only build and nothing happened

That is the design: a message says "you do not have permission" and no edit flow is entered.
Use `fakedisk-windows-manager.exe` or `fakedisk-dos-manager.exe` to modify anything.

## Why does `dir /docs/*.txt` say "Path does not exist"?

The command line **does not support wildcards**. Use `dir /docs` and read the list, or name the file.

## `copy` says the target directory does not exist

`copy` does not create directories. `mkdir /docs` first, then `copy x /docs/x`.
Or use `xcopy`, which creates its target itself.

## I removed a directory with `rmdir` and the files inside are gone

Known issue. `rmdir` currently performs a recursive removal, deleting everything inside the directory, with no confirmation.
Until that is fixed, `dir` the directory first, or `move` the files elsewhere. See [Command Reference](#command-reference).

## I ran `format` on an existing file name and the old disk is gone

`format` overwrites a file of the same name with an empty disk: no prompt, no backup.
That is normal "create new" behaviour, but misusing it erases a disk — watch the file name, or rename the old container first.

## Do stored files get smaller?

LZNT1 is tried automatically, and **only kept when the result is actually smaller**.
Text and source shrink; images and video are already compressed and stay as they are.

## Can I use it as an archive format?

That is a fair way to think about it — a single-file archive with a directory tree — but it needs the bundled tools to open.
It is not zip or rar, and renaming the extension gets you nowhere.

## How do I switch the language?

- GUI: the **Language** menu switches between 中文 and English instantly, and the choice survives a restart
- Command line: `set FAKEDISK_LANG=en` before starting the tool

## Will it damage my original files?

No. `copy` / `xcopy` only read the external file and never modify it; `export` writes to a new path.
The read/write build does modify the container itself, so copying an important container before working on it is still the safer habit.

## Some messages are still Chinese with FAKEDISK_LANG=en

Correct — a few strings are not localized yet: the duplicate-name refusal, the missing-target-directory message, and the OS detail inside `Open failed:`.
The main interface, help text, directory listings and disk information are localized.

## Other

All rights reserved © aimadeafm - SYSICio.

The default interface language is Chinese; switch it in the “语言” menu.

