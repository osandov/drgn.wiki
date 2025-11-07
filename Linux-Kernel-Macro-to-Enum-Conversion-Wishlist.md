## Background

Macros are not included in debugging symbols by default (GCC and Clang only include them if `-g3` is given explicitly, which is rare). Unfortunately, the Linux kernel uses macros for some important constants, which means that debuggers like drgn are not usually able to determine their values. On the other hand, enums are included in debugging symbols.

## Wishlist

This is a list of macros in the Linux kernel that would ideally be converted to enums. Feel free to send patches for these upstream and cc linux-debuggers@vger.kernel.org.

Note: beware that the underlying integer type of an enum is implementation-defined, which may be different from the type that the original macro evaluates to. Take care that this does not affect users of the macro. See https://lore.kernel.org/all/ZJX27JDyrgvdeCe4@slm.duckdns.org/ for a relevant discussion.

* `TIF_*` thread info flags: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/asm-generic/thread_info_tif.h?h=v6.18-rc4. Architectures also define their own `TIF_` flags in `arch/*/include/asm/thread_info.h`.
* `PF_` per-process flags: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/sched.h?h=v6.18-rc4#n1732
* `pageblock_order` and/or `pageblock_nr_pages`: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/pageblock-flags.h?h=v6.17#n62

## In Progress

* `MEM_*` memory block states: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/memory.h?h=v6.17#n93

## Done

These are conversions that were previously done which can be used for inspiration.

* sunrpc `RPC_TASK_*` values: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=0b108e83795c9c23101f584ef7e3ab4f1f120ef0
* `DCACHE_*` flags: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b2b4483b5d05026218127fc8f38c69adf69c235b
* `MNT_*` flags: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=101f2bbab541116ab861b9c3ac0ece07a7eaa756

