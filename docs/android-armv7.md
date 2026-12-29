# 32-bit Android

`--target android-armv7` builds an `armeabi-v7a` shared library (AAPCS32 `softfp`, NEON) over Bionic. It is new, and `std` was written for 64-bit systems, so check this list first.

```sh
blood build PKG --target android-armv7 --emit cdylib -o libpkg.so   # needs the NDK (ANDROID_NDK_HOME)
```

- **Operating system:** `std` takes the 32-bit paths WebAssembly uses. `std.os.target()` is `.Wasm`, `@target(os: "linux")` code is left out, and `std.os.Errno` names (`EAGAIN` and kin) are not Android's numbers: compare `Errno.code` with Android's own values.
- **Refused at compile time:** `std.sys.Clock`, `std.sys.Random`, much of `std.sys.Fs` (Android's file record is another size), passing a `@repr(C)` record by value when a member needs more than 8-byte alignment, `writev`-style `[[u8]]` arguments, and declaring a known C library function at 64-bit widths. `std` functions over a C function Android lacks fail to link.
- **C types:** a pointer, `size_t`, `long`, `off_t` and `time_t` are 32 bits. In an `extern service`, use `u32`/`i32`, `std.ffi.Ptr<T>`, or `std.ffi.CSize`, `CLong` and `COff`. Only a fixed list of C library functions is checked, so check the rest against the NDK headers.
- **Threads:** memory comes from Bionic's `malloc`, and an `@export` or `@c_fn` may run on any thread. `std.tasks` runs inline with width 1 and Blood starts no thread itself. `std.sync` waits without a timeout block; a wait with a timeout, on several things at once, or that a task can cancel polls once and gives up.
- **Linking:** list libraries in `common: Link { .. }`; no per-system `Link` applies. `.deplibs` names in C objects are ignored.
- **Traps:** a trap is also written to the system log under the tag `blood`. A stack overflow is a plain crash.
