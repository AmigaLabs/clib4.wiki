# CLIB2 apt repository

clib2 now has a working in progress ubuntu package repository.

To use it you have to:

1) Download the [public key](https://clib2pkg.amigasoft.net/ubuntu/clib2.gpg) using this command `curl -fsSL https://clib2pkg.amigasoft.net/ubuntu/clib2.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/clib2.gpg`
2) Add repository using: `echo "deb https://clib2pkg.amigasoft.net/ubuntu/ focal main" | sudo tee /etc/apt/sources.list.d/clib2.list`.
3) Execute `apt update`

## How to create a package

To create an apt package you have to follow some specific rules. You can find an example [here](https://ivanitlearning.wordpress.com/2019/10/27/writing-your-own-deb-package/)  
However an example of package should have this format:

<img width="338" alt="image" src="https://github.com/afxgroup/clib2/assets/484672/5ab8c555-c381-4122-98c9-369696d0b624">  

### Add control file

In the DEBIAN/control file you have to fill all the informations about package. This is an example of control file:

```
Package: gdbm-clib2
Version: 1.19  
Maintainer: Andrea Palmatè <os4test@amigasoft.net>  
Architecture: amd64  
Section: libdevel  
Description: GNU dbm for clib2  
```

### Use preinst/postrm file

If you want to avoid the classic apt remove script you can use `preinst` and `postrm` files like in this example:

*preinst* example:

```
#!/bin/sh

set -e

case "$1" in
  install|upgrade|abort-upgrade)
    # remove only installed files
    rm -f /usr/ppc-amigaos/SDK/local/clib2/bin/gdbm_dump
    rm -f /usr/ppc-amigaos/SDK/local/clib2/bin/gdbm_load
    rm -f /usr/ppc-amigaos/SDK/local/clib2/bin/gdbmtool
    rm -f /usr/ppc-amigaos/SDK/local/clib2/include/gdbm.h
    rm -f /usr/ppc-amigaos/SDK/local/clib2/include/gdbm.h
    rm -f /usr/ppc-amigaos/SDK/local/clib2/lib/libgdbm.a
    rm -f /usr/ppc-amigaos/SDK/local/clib2/lib/libgdbm.so
    rm -f /usr/ppc-amigaos/SDK/local/clib2/lib/libgdbm.la
    rm -f /usr/ppc-amigaos/SDK/local/clib2/share/info/gdbm.info
    rm -f /usr/ppc-amigaos/SDK/local/clib2/share/man/man1/gdbm_dump.1
    rm -f /usr/ppc-amigaos/SDK/local/clib2/share/man/man1/gdbm_load.1
    rm -f /usr/ppc-amigaos/SDK/local/clib2/share/man/man1/gdbmtool.1
    
;;

*)
    echo "preinst called with unknown argument \`$1'" >&2
    exit 1
;;
esac

#DEBHELPER#

exit 0
```

*postrm* example:

```
#!/bin/sh

set -e

case "$1" in
  purge|remove|upgrade|failed-upgrade|abort-install|abort-upgrade|disappear)
    
;;

*)
    echo "postrm called with unknown argument \`$1'" >&2
    exit 1
;;
esac

#DEBHELPER#

exit 0
```

With this example you can avoid the messages you get using `apt remove` command that warns you it can't remove the directories because they are not empty    

To create a list of file to delete you can use a command like this (execute it in DEBIAN folder):

`find ../usr -type f | sed 's/\//    rm -f \//' | cut -b 3- >files.txt`  

This command will save in `files.txt` all files in _usr_ folder. Then, with **nano** command (for example), you can insert it in the **preinst** file

### Package deb file

After creating the correct tree you can use the `dpkg` to create the `.deb` package. For example:

`dpkg --build gdbm_1.19_amd64`

