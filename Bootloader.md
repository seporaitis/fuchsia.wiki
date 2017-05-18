Operating System entry point can be found in
`[bootloader/src/magenta.c](https://github.com/fuchsia-mirror/magenta/blob/master/bootloader/src/magenta.c)`

The bootloader uses bootdata structures that can be found in
`[system/public/magenta/boot/bootdata.h](https://github.com/fuchsia-mirror/magenta/blob/master/system/public/magenta/boot/bootdata.h)`.

The bootloader runs on UEFI firmware as per `[bootloader/README.txt](https://github.com/fuchsia-mirror/magenta/blob/master/bootloader/README.txt)`:

> This project contains some experiments in software that runs on UEFI
> firmware for the purpose of exploring UEFI development and bootloader
> development.
>
> Since UEFI images are in PE32+ file format, we require that our binaries be
> position independent executables with no relocations. For the most part this
> does not require any extra effort on x86-64, but it does mean that you cannot
> statically initialize any variables that hold an address. (These addresses may
> be assigned at runtime however.)

To better understand bootloader, things to look into next:
* Deeper dive into source code, of course.
* [UEFI Specification](http://www.uefi.org/specifications) - to get idea what it is and how it works and how bootloader uses it.
* [Intel Architecture Manuals](http://www.intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html)
* [Tianocore UEFI Open Source Community](http://www.tianocore.org/)
