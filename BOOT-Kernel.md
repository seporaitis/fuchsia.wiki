# Further pointers

# Linker Script

_TODO: Describe in more detail_

[kernel/arch/x86/64/kernel.ld](https://github.com/fuchsia-mirror/magenta/blob/master/kernel/arch/x86/64/kernel.ld)

``` linker-script
ENTRY(_multiboot_start)
```

# Bootstrap

_TODO: Describe in more detail_

[kernel/arch/x86/64/start.S](https://github.com/fuchsia-mirror/magenta/blob/master/kernel/arch/x86/64/start.S#L198)

``` assembly
    /* call the main module */
    call lk_main
```

# Entry Point to the OS

_TODO: Describe in more detail_

[kernel/top/main.c](https://github.com/fuchsia-mirror/magenta/blob/master/kernel/top/main.c#L46)

``` c
/* called from arch code */
void lk_main(void)
{
    // ...
```
