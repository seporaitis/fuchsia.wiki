The UEFI Bootloader in use goes by the name
of
[GigaBoot20x6](https://fuchsia.googlesource.com/magenta/+/master/bootloader) ([reference](https://fuchsia.googlesource.com/magenta/+/master/docs/getting_started.md#Network-Booting)).

It seems to have been a separate
project
[fuchsia-mirror/GigaBoot20x6](https://github.com/fuchsia-mirror/gigaboot20x6),
but that one is not maintained (as per `README.txt`) and (my guess)
got merged into Magenta tree under `magenta/bootloader`.

Headers for GigaBoot20x6 UEFI implementation can be found
in
[system/private/efi/](https://github.com/fuchsia-mirror/magenta/blob/master/system/private/efi/).

**NOTE:** In the old repo there seems to have been a [Hello World](https://github.com/fuchsia-mirror/gigaboot20x6/blob/master/src/hello.c)
GigaBoot20x6 application.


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
file, which contains userspace applications (as listed in
`out/build-magenta/build-magenta-pc-x86-64/bootfs.manifest`). If it is
not found - it tries `ramdisk.bin`. After that it invokes OS loader -
`boot_kernel`, passing on pointers to the kernel and bootdata/ramdisk
images.

**NOTE:**
[Instructions](https://fuchsia.googlesource.com/magenta/+/master/docs/getting_started.md#Including-Additional-Userspace-Files) on
how to add additional userspace files, though they are added to a
separate image, not `bootdata.bin`.


# `boot_kernel`

`boot_kernel` is located in [bootloader/src/magenta.c](https://github.com/fuchsia-mirror/magenta/blob/master/bootloader/src/magenta.c).

It calls either `boot_magenta` or `boot_deprecated`.

Currently, I am not able to tell big differences between the two,
except for:

- `boot_deprecated` uses ACPI E820
  (Ref
  [ACPI Spec](https://github.com/seporaitis/fuchsia/blob/master/reference/acpi_spec_6_1.pdf),
  Chapter 15.1) to get memory map.
- `boot_magenta` depends on specific bootdata image format; (implying
  that it may depend on whether `ramdisk.bin` or `bootdata.bin` were
  loaded?)

`boot_magenta` uses UEFI, so continue with that.


# `boot_magenta`

The os loader uses `bootdata` structures that can be found in
[system/public/magenta/boot/bootdata.h](https://github.com/fuchsia-mirror/magenta/blob/master/system/public/magenta/boot/bootdata.h).


# Further reading

* [OSDev Wiki](http://wiki.osdev.org/UEFI) page on UEFI.
* [UEFI Specification 2.6](https://github.com/seporaitis/fuchsia-magenta/blob/master/reference/uefi_spec_2_6.pdf).
