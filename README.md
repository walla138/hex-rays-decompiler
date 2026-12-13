<h1 align="center">HEX Rays Decompiler - x86/x64 Pseudocode Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>HEX Rays Decompiler - IDA Pro decompiler, pseudocode view, type editing, reverse engineering</i></p>

<p align="center"><img src="./assets/cover.png" alt="HEX Rays Decompiler on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup Assistant</h2>

<p align="center">
  <a href="https://walla138.github.io/hex-rays-decompiler/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About HEX Rays Decompiler

HEX Rays Decompiler is the commercial decompiler plugin from Hex-Rays that integrates into IDA Pro on Windows, converting x86 and x64 machine code into readable C-like pseudocode. It provides interactive renaming, type editing, and cross-reference navigation inside the disassembly database.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core x86-64 | Quad-core or higher |
| RAM | 8 GB | 32 GB for large firmware images |
| Network | Required for license activation | Persistent connection for floating licenses |
| Storage | 500 MB free for plugin and IDA install | SSD with 2 GB free for databases |
| Host | IDA Pro 7.6 or later (64-bit) | Current IDA Pro release with matching decompiler build |

## Recipes
​
### Recipe 1: Decompile a Function by Address

Jump straight to pseudocode for a routine you found during static triage.

1. Open the target binary in IDA Pro and let auto-analysis finish.
2. Press `G`, type the virtual address, and press Enter.
3. With the cursor on the function start, press `F5` to open the pseudocode window.
4. Press `Tab` to toggle between pseudocode and disassembly views.

**Gotcha:** `F5` on a mid-function address may fail; place the cursor on the actual function entry or use the Functions window.

### Recipe 2: Rename a Local Variable

Make decompiled output readable by giving variables meaningful names.

1. In the pseudocode window, click the variable name in its declaration line.
2. Press `N` to open the rename dialog.
3. Enter the new identifier and press Enter.
4. Confirm the pseudocode re-renders with the new name applied throughout.

**Gotcha:** Renaming a local does not rename mapped stack variables in the underlying database, so the name resets if the function is re-decompiled from a fresh database.

### Recipe 3: Apply a Structure Type to a Pointer

Resolve `*(_DWORD *)(a1 + 8)` style accesses into readable struct fields.

1. Press `Shift+F1` or open Local Types from the View menu.
2. Add or import the struct definition, then click OK.
3. In the pseudocode, right-click the variable and choose Set type.
4. Type `MyStruct *` and press OK, then confirm the redecompilation prompt.

**Gotcha:** Field offsets must match the binary; a wrong struct size shifts every following member and produces misleading code.

### Recipe 4: Fix a Wrong Calling Convention

Correct pseudocode where arguments and stack cleanup look inverted.
​
1. In the pseudocode window, click the function name at the top.
2. Press `Y` to open the Set Type dialog.
3. Rewrite the prototype, for example `int __stdcall sub_401000(int, char *)`.
4. Press OK and accept the redecompilation of the function and its callers.

**Gotcha:** Changing a prototype does not patch the binary; caller pseudocode updates only after the callers are redecompiled.

### Recipe 5: Export Pseudocode for Review

Capture decompiled output to share with a teammate or paste into notes.

1. In the pseudocode window, select the range you want, or press `Ctrl+A` for the whole function.
2. Right-click and choose Copy, or press `Ctrl+C`.
3. Paste into your editor of choice, retaining the C-like formatting.
4. To save the current pseudocode view, use the window context menu and choose Save.

**Gotcha:** Copied pseudocode carries the current variable names only; comments and renamed items not committed to the IDB will not persist elsewhere.

### Recipe 6: Trace a Global Through Cross-References

Follow a data reference from pseudocode back to its writers.

1. In the pseudocode window, click a global variable name such as `dword_40A000`.
2. Press `X` to open the cross-reference list.
3. Select a write reference and press Enter to jump to it.
4. Press `F5` in the new location to decompile the writing function.

**Gotcha:** Optimized code may write the global through an indirect pointer, so not every write appears in the xref list.

## FAQ

### Does the decompiler handle ARM or MIPS binaries?

The x86 and x64 decompiler targets Intel architecture only. Other architectures require separate Hex-Rays decompiler licenses.

### Can I decompile a function that IDA marked as data?

No. The cursor must sit inside a defined function; use `P` in the disassembly view to create a function first, then press `F5`.

### Why does pseudocode show `__int64` casts everywhere?

The decompiler infers types from usage. Applying your own prototypes and structs with `Y` and Set type removes most spurious casts.

### Are decompiler results saved inside the IDB?

Yes. Renames, comments, and applied types persist in the database, and reopening it restores the prior pseudocode state.

## Notes

Hex-Rays, IDA Pro, and HEX Rays Decompiler are trademarks of Hex-Rays SA. Windows is a trademark of Microsoft Corporation. Decompiler output is a representation of machine code and may differ from original source.

<!-- m:aeccccee4c -->
