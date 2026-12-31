# TightOS: clangd

clangd, which gives editors in [TightOS](https://github.com/NTDLS/TightOS-System), their completions, errors and definitions, and the parts of LLVM that it is made of.

## Building

This needs the repository `TightOS-System` next to it, or wherever the environment variable `TIGHTOS_SYSTEM` says.

- `Source\Apps\Clangd\Build.bat` builds it. It takes long the first time, so no other `Build.bat` does. The result goes to `FileSystem`.
- It is not part of the images of TightOS: the setup of Visual Dev installs it, see `TightOS-VisualDev`.

The documentation is in `FileSystem\Documentation`, and in that of `TightOS-System`: see `Guide\Building.md` there.
