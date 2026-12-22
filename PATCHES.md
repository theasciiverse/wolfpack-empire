# Changes for the Asciiverse catalog

- `src/lib/w32/getrusage.c` includes `<errno.h>` (since v4.4.1-2): it sets
  errno, and llvm-mingw's `<windows.h>` does not bring the header in.
- Windows ARM64 (aarch64-pc-windows-gnu) since v4.4.1-2: the client
  cross-built on Linux with llvm-mingw 20261202 (pinned), beside the x64
  MinGW-w64 build.
- macOS archives in v4.4.1-2 are carried over unchanged from v4.4.1-1 (Mac
  runners oversubscribed; no Mac-side change). The workflow's macos-carry
  job downloads them; the real macos job is kept, switched off.
