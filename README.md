# kernel-cph2269-ksunext

GitHub Actions build untuk **Kernel Linux `4.19.127` + KernelSU-Next (`legacy`)** pada **OPPO A16 (`CPH2269` / `mt6765`)**.

- Source: [`oppo-source/android_kernel_oppo_mt6765`](https://github.com/oppo-source/android_kernel_oppo_mt6765) (`oppo/mt6765_r_11.1.4_a16`)
- Defconfig: `oppo6765_20375_defconfig` (cocok 100% dengan `/proc/config.gz` stok CPH2269)
- Compiler: `clang-r383902` (LLVM 11.0.1, cocok dengan `CONFIG_CLANG_VERSION=110001`)
- Root framework: [`KernelSU-Next/KernelSU-Next`](https://github.com/KernelSU-Next/KernelSU-Next) (`legacy` branch, non-GKI `4.19` + `CONFIG_KPROBES=y`)

> [!WARNING]
> Selalu simpan backup `boot_ORI.img` sebelum menguji kernel hasil build.
