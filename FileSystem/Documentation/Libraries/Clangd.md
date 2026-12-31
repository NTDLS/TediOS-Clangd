# clangd

[clangd](https://clangd.llvm.org) knows C and C++ like a compiler: an editor asks it for completions, errors, definitions and descriptions. It is version 23.1.8, a part of LLVM. It is in
`\Apps\VisualDev\Development\Compilers\clang\bin`, where an editor starts it, not a person. The setup of Visual Dev installs it.
[Visual Dev](../Guide/VisualDev.md#completing-code) does.

It compiles nothing. The compilers of TightOS are [`gcc`](GCC.md) and [`tcc`](TinyCC.md).

## Building it

It has 2,521 source files, more than all the rest of TightOS, so no `Build.bat` but its own builds it. It is in the repository `TightOS-Clangd`, and builds on the PC and in TightOS:

```bat
Source\Apps\Clangd\Build.bat
```

After that, only what has changed is compiled. The `Build.bat` of `TightOS-VisualDev` runs it, and packages `Clangd.bxe` into the setup of Visual Dev. It is not on the
images.

Like every application, it only starts with the versions of the libraries that it was linked with. When a header of the API or of [Newlib](Newlib.md) has changed,
build the setup of Visual Dev again. Most of that is then only linking.

| Measured | Time |
|---|---|
| On a PC with 22 threads, the first time | 30 minutes |
| The same, when one file has changed. Most of it is linking | 26 s |
| When only the libraries have changed | 18 s |
| In TightOS, in a virtual machine with 16 CPUs and 24 GB. All libraries too, with those of GCC | 47 minutes |

In TightOS it needs 2 GB on the disk, with the source. One process compiles on each CPU and needs up to 1 GB, so with less memory, use fewer CPUs.

Of the 2,498 object files of the library, 2,495 are the same in TightOS and on the PC, byte for byte. The other three have other instructions for the same thing, because
the compiler of the PC is a 32-bit application. GCC 15.2 as a 64-bit application gives the same machine code on the PC as in TightOS.

## Talking to it

It reads JSON from its standard input, and writes the answers to its standard output: the
[Language Server Protocol](https://microsoft.github.io/language-server-protocol/). Before each message is a line with its size:

```
Content-Length: 58

{"jsonrpc":"2.0","id":1,"method":"shutdown","params":null}
```

Start it with a [`PipedProcess`](../API/Applications.md), and give it a `ProcessInput` for the questions. Not with `ssh`: `sshserv` does not send input to a command.
These options are useful:

| Option | What it does |
|---|---|
| `--log=error` | Its log is in the same pipe as the answers. This leaves only the errors |
| `--pch-storage=memory` | Keeps what it knows of the headers in memory instead of in `Clangd.bxe.Temp` next to it. Completions then take about half the time |
| `--completion-parse=always` | Waits until the headers of a file are read. Without it, the first answers are only words of the file itself |
| `--use-dirty-headers` | A header that the editor has open is read as it is there, not from the disk |

It finds its own headers, `stddef.h` and the others, in `..\lib\clang\23\include`, from the directory that it is in.

The options for the compiler come from a file `compile_flags.txt` in the directory of the source or above it, with one option on each line. For an application
with a `main()`:

```
--target=x86_64-elf
-std=gnu++17
-nostdinc++
-D_GNU_SOURCE
-D__TightOS__
-isystemC:/Apps/VisualDev/Development/Includes/c++
-isystemC:/Apps/VisualDev/Development/Includes/c++/x86_64-tightos
-isystemC:/Apps/VisualDev/Development/Includes/Newlib
-isystemC:/Apps/VisualDev/Development/Includes
```

An editor can also send the command of each file, like Visual Dev does with those of its projects: `workspace/didChangeConfiguration`, with
`compilationDatabaseChanges` in the `settings`. Its paths have `/`.

For one of `Source\Apps`, use `-std=gnu++98` and `-ffreestanding` too, as in `Source\Common\Toolchain.bat` of `TightOS-System`.

## What is different in TightOS

- Paths are like those of Windows, `C:\Apps`, and capitals do not matter in the names of files.
- There is no index on a server, and no other processors than x86.

What was changed in the source, and how to update it, is in `Source\Common\Llvm\README.txt`.
