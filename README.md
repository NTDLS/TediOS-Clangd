# TediOS: clangd

clangd, which gives editors in TediOS their completions, errors and definitions, and the parts of LLVM that it is made of. The changes to LLVM are in
`Source\Common\Llvm\README.txt`.

This needs the repository `TediOS-System` next to it, or wherever the environment variable `TEDIOS_SYSTEM` says.

- `Source\Apps\Clangd\Build.bat` builds it. It takes long the first time, so no other `Build.bat` does. The result goes to `FileSystem`.
- `BuildEverything.bat` in `TediOS-System` builds all repositories, and makes the images. It keeps the `Clangd.bxe` that is there.

The documentation is in `FileSystem\Documentation`, and in that of `TediOS-System`: see `Guide\Building.md` there.
