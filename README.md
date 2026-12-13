<h1 align="center">Hxd - Raw Binary Hex Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3178c6?style=flat" alt="Version 2026.1"></p>
​
<p align="center"><i>Hxd - hex editor, binary file editor, byte inspection, raw disk editing, Windows hex tool</i></p>

<p align="center"><img src="./assets/cover.png" alt="Hxd on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download and Install</h2>

<p align="center">
  <a href="https://bearproxy295.github.io/hxd/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Hxd

Hxd is a hex editor for Windows from the HxD project that opens raw binary files and lets you inspect and modify bytes in place. It works directly on files, memory, and disks without any conversion step.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1 GHz dual-core | 2 GHz quad-core |
| RAM | 2 GB | 4 GB or more |
| GPU | DirectX 9 capable | DirectX 11 capable |
| Storage | 100 MB free space | 500 MB free space |
| File access | Read/write permissions on target files | Run as Administrator for raw disk access |

## Recipes

### Recipe 1: Patch a single byte in a game config file

Change one byte inside a binary config to flip a setting.

1. Go to **File > Open** and select the config file, choosing "Open as binary" if prompted.
2. Click the **Find** button (or Ctrl+F) and switch the search type to **Hex values**.
3. Type the byte sequence you want to locate and press **Find Next**.
4. Click the target byte in the hex pane and type the new value in the data inspector.
5. Press **Ctrl+S** to write the change back to disk.

**Gotcha:** Hxd keeps a backup only if you enable it in **Tools > Options > Backup**, so make a manual copy first.

### Recipe 2: Search and replace across a large binary

Swap every occurrence of one byte pattern for another.

1. Open the file with **File > Open**.
2. Press **Ctrl+R** to bring up **Replace**.
3. Set the search type to **Hex values**, enter the old pattern and the new pattern.
4. Click **Replace All** and confirm the count.
5. Save with **Ctrl+S**.

**Gotcha:** Replacement patterns of unequal length shift all following offsets, so verify file size expectations before saving.

### Recipe 3: Inspect and edit a raw disk sector

Read bytes straight off a physical drive.

1. Choose **Extras > Open disk** and pick the physical drive from the list.
2. Select the sector range or leave the full disk selected.
3. Use **Ctrl+G** to jump to a specific offset.
4. Edit bytes in place in the hex pane.
5. Click **Save** and confirm the write warning.

**Gotcha:** Writing to a mounted system disk can corrupt the filesystem, so work on unmounted or removable drives.

### Recipe 4: Compare two firmware images

Find the exact bytes that differ between two builds.

1. Open the first image with **File > Open**.
2. Go to **Analysis > File compare**.
3. Browse to the second image and set the compare options.
4. Review the highlighted differences in the results pane.
5. Double-click any difference to jump to that offset in the editor.

**Gotcha:** Files of different lengths report a length mismatch at the end, which is not a byte difference.

### Recipe 5: Locate and decode a string inside a DLL

Find where a message string lives in a compiled binary.

1. Open the DLL with **File > Open**.
2. Press **Ctrl+F** and switch the search type to **Text string**.
3. Enter the text, set encoding to **ASCII** or **UTF-16**, and click **Find Next**.
4. Inspect surrounding bytes in the hex pane and the decoded text pane.
5. Use **Ctrl+G** to jump to a related offset if needed.
​
**Gotcha:** UTF-16 strings are interleaved with null bytes, so searching ASCII will miss them.

### Recipe 6: Export a byte range to a new file

Cut a section out of a binary and save it separately.

1. Open the source file and click the first byte of the range.
2. Hold **Shift** and click the last byte, or use **Edit > Select block**.
3. Go to **Edit > Copy** and open a new file with **File > New**.
4. Paste the block into the new file.
5. Save with **File > Save as** and name the output.

**Gotcha:** Large selections consume RAM in full, so export in chunks for files over a few hundred megabytes.
​
## FAQ

### How does Hxd handle files larger than available RAM?

Hxd memory-maps files and streams only the visible portion, so you can open multi-gigabyte images without loading them fully into memory.
​
### Can Hxd edit the memory of a running process?

Yes. Use **Extras > Open RAM** to attach to a process and inspect or patch its address space live.

### What encodings does Hxd support in the data inspector?

The data inspector displays bytes as signed and unsigned integers, floats, and text in ANSI, ASCII, UTF-8, and UTF-16 variants.

### Does Hxd keep an undo history for disk edits?

Undo applies to in-editor changes, but raw disk writes bypass undo, so confirm each disk save carefully.

## Notes

Hxd is a product of the HxD project. Windows is a trademark of Microsoft Corporation. File formats, drive access, and permission behavior depend on the operating system version and user account rights.

<!-- m:63fc6f05b1 -->
