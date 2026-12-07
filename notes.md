Build Notes

Toolchain

Host: Ubuntu Linux

Target architecture: ARM64 (AArch64)

Compiler: GCC cross-compiler (aarch64-linux-gnu-gcc)

Binary inspection: file, readelf

Build command

aarch64-linux-gnu-gcc -fPIC -shared message.c -o libmessage.so
aarch64-linux-gnu-gcc main.c -L. -lmessage -o hello

Runtime loader

Linkage: Dynamic

Shared library: libmessage.so

Runtime search path: To be confirmed using readelf -d hello

Loader: To be confirmed using readelf -l hello

Problems solved

Built an ARM64 executable.

Built an ARM64 shared library.

Verified ELF architecture using file.

Inspected dynamic dependencies and runtime search path using readelf.

Verified that the executable depends on libmessage.so.