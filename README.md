# riscv_newlib
Documentation about RISCV newlib

## Building RISCV libc (newlib) on Microsoft Windows

1. clone https://github.com/riscvarchive/riscv-newlib

```
git clone https://github.com/riscvarchive/riscv-newlib
cd /c/Users/lapto/dev/riscv/riscv-newlib
```

You should check which branches are available inside the newlib repository.
By default, the main-branch is the default branch and git will put you on 
the main-branch. The main-branch is not always the most current version of the
library. I changed to another branch which contained the latest version of the
riscv newlib. This latest branch was NOT the main branch! So either stick with
main or change to the latest branch, whichever you decide to do the compilation
steps hopefully work on every branch.

2. Install MSYS2 64 bit and open the MSYS2 console so that you have access to the linux command line
utilities that are used by the Makefile of the libc/newlib build system.

If tools are missing, install them via MSYS2 pacman.

3. Install a RISCV GNU toolchain

The toolchain used here was downloaded from https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack

4. Put your toolchain into the PATH variable

``` 
PATH=/c/Users/lapto/Downloads/xpack-riscv-none-elf-gcc-14.2.0-3-win32-x64/xpack-riscv-none-elf-gcc-14.2.0-3/bin:$PATH
```

as a test, the command riscv-none-elf-ar should now execute on the command line

5. Adjust the toolchain

In the folder where you have extracted / installed the xpack toolchain to,
make a copy of riscv-none-elf-gcc.exe and call it riscv-none-elf-cc.exe
because this is how the libc / newlib build system will call the compiler.

6. General Structure

The newlib is built in a separate folder from the folder that contains the libc / newlib source code.
First create that separate folder and perform the configure command in that separate folder.

The source code has been checked out into /c/Users/lapto/dev/riscv/riscv-newlib

The build folder is /c/Users/lapto/dev/riscv/riscv32-unknown-elf

```
cd /c/Users/lapto/dev/riscv
mkdir riscv32-unknown-elf
cd /c/Users/lapto/dev/riscv/riscv32-unknown-elf
```

```
cd /c/Users/lapto/dev/riscv/riscv-newlib
make distclean
rm ./config.cache
```

```
cd /c/Users/lapto/dev/riscv/riscv-newlib
mkdir ../riscv32-unknown-elf
cd ../riscv32-unknown-elf
```

7. Execute configure

Configure will generate a Makefile that matches the settings that you choose.
The Makefile is executed to actually perform the build step.
configure is a preparation to the build step.

NOTE: the --target command has to match the tools installed on your system.
e.g. if you are using the toolchain from https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack,
then specify --target as --target=riscv-none-elf because the generated Makefile will the call the 
tools with correct name such as riscv-none-elf-ar, riscv-none-elf-as and riscv-none-elf-cc

```
/c/Users/lapto/dev/riscv/riscv-newlib

../riscv-newlib/configure --target=riscv-none-elf --enable-languages=c \
--disable-shared --disable-threads --disable-multilib --disable-gdb \
--disable-libssp --with-newlib \
--with-arch=rv32ima --with-abi=ilp32 --prefix=$(pwd)/built
```

1. Edit the makefile:

Different compilers will stop compiling on different warnings.
For the xpack toolchain, to complete the build it is necessary to ignore implicit function and int conversion warnings.

Switch to the /c/Users/lapto/dev/riscv/riscv32-unknown-elf and edit the Makefile there.

```
CFLAGS_FOR_TARGET = -g -O2 -Wno-implicit-function-declaration -Wno-int-conversion
CXXFLAGS_FOR_TARGET = -g -O2 -Wno-implicit-function-declaration -Wno-int-conversion
```

Some code in the newlib codebase is available in two options. The two options are separated by defines.
If you define the symbol PREFER_SIZE_OVER_SPEED you get simpler implementations that use less instructions but
are not as sophisticated and fast as the larger, faster option.

For me, I had more success simulating the smaller, less fast code! for some reason the faster option did 
not produce correct results in all situations for me. If you want to compile the slower code, define the 
PREFER_SIZE_OVER_SPEED symbol. You can define the symbol using the compiler option  -DPREFER_SIZE_OVER_SPEED.

```
CFLAGS_FOR_TARGET = -g -O2 -Wno-implicit-function-declaration -Wno-int-conversion -DPREFER_SIZE_OVER_SPEED
CXXFLAGS_FOR_TARGET = -g -O2 -Wno-implicit-function-declaration -Wno-int-conversion -DPREFER_SIZE_OVER_SPEED
```

8. Disable documentation

The build system contains a step where it builds html, dvi and pdf documentation files for newlib.
On my system, this step fails and prevents a successfull build.
One quick and dirty workaround is to diable the doc folder via a change to the Makefile:

Edit the Makefile in C:\Users\lapto\dev\riscv\riscv32-unknown-elf\riscv-none-elf\newlib\Makefile

and change/remove the doc paths:

```
# DIST_SUBDIRS = libc libm doc . 
DIST_SUBDIRS = libc libm .

# subdirs =  libc libm doc
subdirs = libc libm

#DOCDIR = doc
DOCDIR = 
```

9. Build

If you want to build the entire library from scratch again, rename or delete the folder 

```
C:\Users\lapto\dev\riscv\riscv32-unknown-elf\riscv-none-elf
```

If you keep the older folder, the Makefile build system is smart and it checks if object files
need to be rebuild or if they are younger than the source files and need not be rebuild.

```
PATH=/c/Users/lapto/Downloads/xpack-riscv-none-elf-gcc-14.2.0-3-win32-x64/xpack-riscv-none-elf-gcc-14.2.0-3/bin:$PATH
cd /c/Users/lapto/dev/riscv/riscv32-unknown-elf
make
```

10. Building an Application using the compiled newlib

Source Code:

```
#include "string.h"

int main() {
    return strlen("a");
}
```

Compiling

```
PATH=/c/Users/lapto/Downloads/xpack-riscv-none-elf-gcc-14.2.0-3-win32-x64/xpack-riscv-none-elf-gcc-14.2.0-3/bin:$PATH
cd /c/Users/lapto/dev/riscv/libc_test
/c/Users/lapto/Downloads/xpack-riscv-none-elf-gcc-14.2.0-3-win32-x64/xpack-riscv-none-elf-gcc-14.2.0-3/bin/riscv-none-elf-gcc.exe -O0 -march=rv32im -mabi=ilp32 -ffreestanding -I"/c/Users/lapto/dev/riscv/riscv-newlib/newlib/libc/include" -L"/c/Users/lapto/dev/riscv/riscv32-unknown-elf/riscv-none-elf/newlib" -l:libc.a main.c
```

Looking at the generated code:

```
PATH=/c/Users/lapto/Downloads/xpack-riscv-none-elf-gcc-14.2.0-3-win32-x64/xpack-riscv-none-elf-gcc-14.2.0-3/bin:$PATH
cd /c/Users/lapto/dev/riscv/libc_test
/c/Users/lapto/Downloads/xpack-riscv-none-elf-gcc-14.2.0-3-win32-x64/xpack-riscv-none-elf-gcc-14.2.0-3/bin/riscv-none-elf-objdump --disassemble a.out > mapfile.disasm
```

