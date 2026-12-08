# Homework Notes — Cross-Compiled C Application and Shared Library

## Toolchain & Build Command
- **Toolchain:** Bootlin AArch64 Linux toolchain (`aarch64-linux-gcc` 15.3.0)
- **Build Command:** `CROSS_COMPILE=aarch64-linux- make`

## Answers to Checkpoint Questions

### 1. Position-Independent Code (`-fPIC`)
- **Option:** `-fPIC`
- **Why it is used:** Shared libraries are mapped into the virtual address space of different processes at arbitrary, unpredictable base addresses at runtime. `-fPIC` instructs the compiler to generate relative memory references (via the Global Offset Table / PC-relative addressing) rather than hardcoded absolute addresses, allowing the same physical memory pages of `libmessage.so` to be shared across processes without modifying code sections.

### 2. Cross-Compilation vs. Host Execution
- Compiling on an x86_64 PC succeeds because the cross-compiler (`aarch64-linux-gcc`) runs natively on x86_64 and translates C source code into AArch64 machine instructions.
- However, the resulting `hello` binary cannot execute natively on the x86_64 PC because the host CPU only decodes x86_64 instructions (not ARM64 instructions), and the host filesystem lacks the AArch64 dynamic linker (`/lib/ld-linux-aarch64.so.1`) and ARM64 `libc.so.6`.

### 3. Dynamic Linkage Inspection
- **`NEEDED` entry in `hello`:** `libmessage.so` (alongside `libc.so.6`)
- **`print_message` symbol status:**
  - Undefined (`UND`) in `hello` (resolved dynamically at runtime)
  - Defined (`FUNC`, `GLOBAL`, section `11` / `.text`, address `0x5d0`) in `libmessage.so`
- **Library supplying C output (`printf` / `puts`):** `libc.so.6` (recorded as a `NEEDED` entry in `libmessage.so`)

### 4. Runtime Dynamic Loader Choice (`$ORIGIN`)
- **Choice:** Embedded `RPATH=$ORIGIN` into `hello` using `-Wl,-rpath,'$$ORIGIN'`.
- **Reasoning:** Linking with `-lmessage` only resolves symbols at build time. By setting the runtime search path to `$ORIGIN`, the Linux runtime dynamic loader (`ld-linux-aarch64.so.1`) automatically searches the directory containing the `hello` executable first. Both `hello` and `libmessage.so` can be copied into any directory on an ARM64 target and executed immediately without hardcoding host build paths or requiring `LD_LIBRARY_PATH`.

---

## Verification Outputs

### `file` Output
```text
hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped


readelf -d hello Output

Dynamic section at offset 0xd70 contains 30 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]


readelf -d libmessage.so Output

Dynamic section at offset 0xdb8 contains 27 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]


readelf -s (print_message) Output

# In hello (Undefined):
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    75: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

# In libmessage.so (Defined in section 11 / .text):
     8: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
    63: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message


Ordered Host-Side Reproduction Commands

export CROSS_COMPILE=aarch64-linux-
make clean
make
file hello libmessage.so
${CROSS_COMPILE}readelf -d hello
${CROSS_COMPILE}readelf -d libmessage.so
${CROSS_COMPILE}readelf -s hello | grep print_message
${CROSS_COMPILE}readelf -s libmessage.so | grep print_message


Optional Emulation Run (Not Part of Automated Verification)

SYSROOT=$(aarch64-linux-gcc -print-sysroot)
qemu-aarch64 -L "$SYSROOT" ./hello


Output:

Hello from a shared library!


