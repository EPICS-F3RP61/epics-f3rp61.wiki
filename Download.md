## Version 1.2.1 (2012.08.24)
* Document: None (refer to the documentation for version 1.2.0)
* Device support: [f3rp61-1.2.1.tgz [tar.gz]](http://www-linac.kek.jp/cont/epics/f3rp61/f3rp61-1.2.1.tar.gz)
* Note: Only internal implementation related to the configuration procedure of shared memory and FL-net was modified. User application do NOT see any differences between this version and the previous version (1.2.0).

## Version 1.2.0 (2012.02.07)
* Document: [Device and Driver Support for F3RP61 (Version 1.2.0) [pdf]](http://www-linac.kek.jp/cont/epics/f3rp61/DevSup_F3RP61-1.2.0.pdf)
* Device support: [f3rp61-1.2.0.tgz [tar.gz]](http://www-linac.kek.jp/cont/epics/f3rp61/f3rp61-1.2.0.tar.gz)
* Note: Ai/ao now be able to read/write float and double type values, as well as 32-bit long interger (double words) from/to Shared Registers (R) and Link Registers (L). Longin/longout are also able to read/write dobule words from/to those registers. Waveform got supported for reading an array of Shared Registers, Link Registers and 16-bit registers of intelligent I/O modules.

## Version 1.1.1 (2011.03.07)
* Document: [Device and Driver Support for F3RP61 (Version 1.1.1) [pdf]](http://www-linac.kek.jp/cont/epics/f3rp61/DevSup_F3RP61-1.1.1.pdf)
* Device support: [f3rp61-1.1.1.tgz [tar.gz]](http://www-linac.kek.jp/cont/epics/f3rp61/f3rp61-1.1.1.tgz)
* Note: The EPICS device support V1.1.1 should be essentially the same with the previous version (V1.1.0). Makefile under f3rp61-1.1.1/src was modified so that it builds the library only if T_A=linux-f3rp61. CONFIG-related files required to build IOC libraries for the target are included in the .tgz file. The document was revised to remove ( reduce) errors and oversight in writing and make the installation procedure clearer.

## Version 1.1 (2010.10.20)
* Document: [Device and Driver Support for F3RP61 (Version 1.1) [pdf]](http://www-linac.kek.jp/cont/epics/f3rp61/DevSup_F3RP61-1.1.pdf)
* Device support: [f3rp61-1.1.0.tar.gz [tar.gz]](http://www-linac.kek.jp/cont/epics/f3rp61/f3rp61-1.1.0.tar.gz)
* Note: This EPICS device support V1.1 should work with Yokogawa's BSP (Firmware) R2.01 on F3RP61. This version supports more registers such as mode registers and the FL-net communication module. The support for the image processing module will be provided separately.

## Version 1.0 (2009.4.2)
* [Device and Driver Support for F3RP61 (Version 1.0) [pdf]](http://www-linac.kek.jp/cont/epics/f3rp61/f3rp61-devsup_090420.pdf) [ [word]](http://www-linac.kek.jp/cont/epics/f3rp61/f3rp61-devsup_090420.doc)
* [Device support: f3rp61_090402.tar.gz [tar.gz]](http://www-linac.kek.jp/cont/epics/f3rp61/f3rp61_090402.tar.gz)
* Note: This EPICS device support V1.0 should work with Yokogawa's BSP (Firmware) both R1.01 and R2.01 (See [the patch](Patches) for R2.01).

## Misc
* [Board Support Package (BSP) R2.01 from Yokogawa (KEK Internal only)](http://www-linac2.kek.jp/cont/epics/f3rp61/SFRD11JCW_R201/)
* Document: [How to make bootable CF for F3RP61 [html]](http://www-linac.kek.jp/cont/epics/f3rp61/CF/CF.html)


