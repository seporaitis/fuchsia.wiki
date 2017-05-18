Bootloader seems to use custom UEFI implementation, or alternatively,
not [Tianocore EDK II](http://www.tianocore.org/edk2/)
nor [GNU-EFI](http://gnu-efi.sourceforge.net/), as no references to
them could be found. Also, as per
[bootloader/README.txt](https://github.com/fuchsia-mirror/magenta/blob/master/bootloader/README.txt):

> This project contains some experiments in software that runs on UEFI
> firmware for the purpose of exploring UEFI development and bootloader
> development.
>
> Since UEFI images are in PE32+ file format, we require that our binaries be
> position independent executables with no relocations. For the most part this
> does not require any extra effort on x86-64, but it does mean that you cannot
> statically initialize any variables that hold an address. (These addresses may
> be assigned at runtime however.)

Headers for Magenta UEFI implementation can be found in
[system/private/efi/](https://github.com/fuchsia-mirror/magenta/blob/master/system/private/efi/).

# `efi_main`

The UEFI application entry point is `efi_main` function, found
in
[bootloader/src/osboot.c](https://github.com/fuchsia-mirror/magenta/blob/master/bootloader/src/osboot.c).

It loads the kernel image from `magenta.bin`:

``` c
size_t ksz = 0;
void* kernel = xefi_load_file(L"magenta.bin", &ksz, 0);
```

If `kernel` was loaded and network interface - initialized
(`have_network`), it gives an option to load Magenta from device or do
a network boot, or go back to boot menu.

In case of load from device file, it also tries to load `bootdata.bin`
file, which contains various applications (as listed in
`out/build-magenta/build-magenta-pc-x86-64/bootfs.manifest`). If it is
not found - it tries `ramdisk.bin`. After that it invokes OS loader -
`boot_kernel`, passing on pointers to the kernel and bootdata/ramdisk
images.


# `boot_kernel`

`boot_kernel` is located in [bootloader/src/magenta.c](https://github.com/fuchsia-mirror/magenta/blob/master/bootloader/src/magenta.c).

It calls either `boot_magenta` or `boot_deprecated`.

Currently, I am not able to tell big differences between the two,
except for:

- `boot_deprecated` seems to use different memory map setup routines;
- `boot_magenta` depends on specific bootdata image format; (implying that it may depend on whether `ramdisk.bin` or `bootdata.bin` were loaded?)

`boot_magenta` sounds more exciting, so will continue with that.


# `boot_magenta`

The os loader uses `bootdata` structures that can be found in
[system/public/magenta/boot/bootdata.h](https://github.com/fuchsia-mirror/magenta/blob/master/system/public/magenta/boot/bootdata.h).


# Further reading

* [OSDev Wiki](http://wiki.osdev.org/UEFI) page on UEFI.
* [UEFI Specification 2.6](https://github.com/seporaitis/fuchsia-magenta/blob/master/reference/uefi_spec_2_6.pdf).
