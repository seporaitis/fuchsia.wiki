# Linker Script

## Load Addresses

[kernel/arch/x86/64/kernel.ld](https://github.com/fuchsia-mirror/magenta/blob/master/kernel/arch/x86/64/kernel.ld)

Variables for the linker script are defined in [kernel/arch/x86/rules.mk](https://github.com/fuchsia-mirror/magenta/blob/master/kernel/arch/x86/rules.mk):

``` makefile
MEMBASE ?= 0
KERNEL_BASE ?= 0xffffffff80000000
KERNEL_SIZE ?= 0x40000000 # 1GB
KERNEL_LOAD_OFFSET ?= 0x00100000
HEADER_LOAD_OFFSET ?= 0x00010000
PHYS_HEADER_LOAD_OFFSET ?= 0
KERNEL_ASPACE_BASE ?= 0xffffff8000000000UL # -512GB
KERNEL_ASPACE_SIZE ?= 0x0000008000000000UL
USER_ASPACE_BASE   ?= 0x0000000001000000UL # 16MB
# We set the top of user address space to be (1 << 47) - 4k.  See
# docs/magenta/sysret_problem.md for why we subtract 4k here.
# Subtracting USER_ASPACE_BASE from that value gives the value for
# USER_ASPACE_SIZE below.
USER_ASPACE_SIZE   ?= 0x00007ffffefff000UL
```

Binary load address is set to `0x00010000`:

``` linker-script
    . = %MEMBASE% + %HEADER_LOAD_OFFSET%;
```

`_start` is located at `0xffffff8000100000`:

``` linker-script
    . = %KERNEL_BASE% + %KERNEL_LOAD_OFFSET%;
    _start = .;
```

Code load address is set to `0x00100000`:

``` linker-script
    .text : AT(%MEMBASE% + %KERNEL_LOAD_OFFSET%) {
        __code_start = .;
        KEEP(*(.text.boot0))
        KEEP(*(.text.boot))
        *(.text* .sram.text)
        *(.gnu.linkonce.t.*)
        __code_end = .;
    } =0x9090
```

Unused region to page boundary is filled in with `0x9090`.

## Entry Point

``` linker-script
ENTRY(_multiboot_start)
```

Which is implemented in [kernel/arch/x86/64/start.S](https://github.com/fuchsia-mirror/magenta/blob/master/kernel/arch/x86/64/start.S).

# Bootstrap

The `_multiboot_start`
in
[kernel/arch/x86/64/start.S](https://github.com/fuchsia-mirror/magenta/blob/master/kernel/arch/x86/64/start.S#L198) first
checks that the expected magic number `0x2BADB002` is in `%eax`
register. If it is not, continues with what would be expected from a
standard kernel bootstrap:

1. load Global Descriptor Table;
2. setup initial kernel paging;
3. load Interrupt Descriptor Table;
4. setup stack guard;
5. call the main module:

``` assembly
    /* call the main module */
    call lk_main
```

**NOTE:** "standard kernel bootstrap" refers to JOS from
the
[MIT 6.828 Operating Systems](https://github.com/seporaitis/xv6-public/wiki). It
is meant as a learning operating system and does pretty much the same
thing, thus - "standard".

# Entry Point to the OS

_TODO: Describe in more detail_

[kernel/top/main.c](https://github.com/fuchsia-mirror/magenta/blob/master/kernel/top/main.c#L46)

``` c
/* called from arch code */
void lk_main(void)
{
    // ...
```
