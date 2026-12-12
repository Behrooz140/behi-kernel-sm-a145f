################################################################################
1. How to Build
        - get Toolchain
                get the proper toolchain packages from AOSP or CodeSourcery or ETC.

        - edit Makefile
                edit "CROSS_COMPILE" to right toolchain path(You downloaded).
                        EX)  CROSS_COMPILE=<android platform directory you download>/android/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-android-
                        EX)  CROSS_COMPILE=/usr/local/toolchain/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-android- // check the location of toolchain
                edit "CLANG" to right path(You downloaded).
                        EX)  CC=<android platform directory you download>/android/prebuilts/clang/host/linux-x86/clang-r450784e/bin/clang
                        EX)  CC=/usr/local/toolchain/clang/host/linux-x86/clang-r450784e/bin/clang // check the location of toolchain
                edit "CLANG_TRIPLE" to right path(You downloaded).
                        EX)  CLANG_TRIPLE=<android platform directory you download>/android/prebuilts/clang/host/linux-x86/clang-r450784e/bin/aarch64-linux-gnu-
                        EX)  CLANG_TRIPLE=/usr/local/toolchain/clang/host/linux-x86/clang-r450784e/bin/aarch64-linux-gnu- // check the location of toolchain     
        - to Build
                $ export PLATFORM_VERSION=12
                $ export ANDROID_MAJOR_VERSION=s
                $ export PATH=<toolchain path>/clang/host/linux-x86/clang-r450784e/bin/:$PATH
                $ export PATH=<toolchain path>/build/build-tools/path/linux-x86:$PATH
                $ export PATH=<toolchain path>/prebuilts/gas/linux-x86:$PATH
                $ export TARGET_SOC=exynos850
                $ export LLVM=1 LLVM_IAS=1
                $ export ARCH=arm64
                $ make exynos850-a14dx_defconfig
                $ make

2. Output files
        - Kernel : arch/arm64/boot/Image
        - module : drivers/*/*.ko

3. How to Clean
        $ make clean
################################################################################
