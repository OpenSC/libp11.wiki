# libp11 - PKCS#11 wrapper library

_libp11_ is a library implementing a thin layer on top of [PKCS#11 API](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=pkcs11) to make using PKCS#11 implementations easier. 

The official name for PKCS#11 is
"RSA Security Inc. PKCS #11 Cryptographic Token Interface (Cryptoki)".

The official header files for PKCS#11 Standard were released under a non-free license. 
_libp11_ does not include these header files, but instead uses a rewritten pkcs11.h
header file from the [Scute](http://www.scute.org/) project.

### License
_libp11_ is written by an international team.
It is a free software licensed under LGPL license version 2.1 or later:
```
This is free software; you can redistribute it and/or
modify it under the terms of the GNU Lesser General Public License
as published by the Free Software Foundation; either version 2.1 of
the License, or (at your option) any later version.
```

### Important Links
* [Download](https://github.com/OpenSC/libp11/releases) the _libp11_ releases
* [Installation](https://github.com/OpenSC/libp11/blob/master/INSTALL.md) overview
* Important [changes](https://github.com/OpenSC/libp11/blob/master/NEWS)
* [Mailing lists](http://sourceforge.net/p/opensc/mailman/)

### Reporting Bugs
Please file bug reports by creating [GitHub issues](https://github.com/OpenSC/libp11/issues).