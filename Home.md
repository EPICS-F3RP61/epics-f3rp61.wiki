This page is under construction. Please go to http://www-linac.kek.jp/cont/epics/f3rp61/ for the official information.

# Device and Driver Support for Yokogawa's F3RP61

F3RP61 (or e-RT3 2.0) provides an ideal platform of the combination of realtime Linux, digital/analog I/O and embedded EPICS. Vender-supported Linux with PREEMPT_RT ensures the latency less than 100 microseconds. FAM3 I/O bus access enables the integration of various FAM3 I/O modules. Embedded EPICS greatly reduces the system development efforts with standard EPICS facilities without the need for asynchronous driver. Furthermore, the system can accommodate a conventional ladder CPU.

Even customized modules can be fabricated for our specific needs under the support called I/O-Open.

Yokogawa succeeded to develop such an ideal controller based on the request from KEK control groups in 2008. Since then, many controllers in EPICS system were implemented.

Please send your comments and questions to K.Furukawa or J.Odagiri

## Download the latest version

### Version 1.3.0 (2014.03.22)
* Document: [Device and Driver Support for F3RP61 (Version 1.3.0) [pdf]](https://github.com/EPICS-F3RP61/epics-f3rp61/wiki/download/DevSup_F3RP61-1.3.0.pdf)
* Device support: [f3rp61-1.3.0.tgz [tar.gz]](https://github.com/EPICS-F3RP61/epics-f3rp61/wiki/download/f3rp61-1.3.0.tar.gz)
* [Test Reports](https://github.com/EPICS-F3RP61/epics-f3rp61/tree/v1.3.0/f3rp61-test-reports)

## Other information
* [Download old versions](Download)
* Samples applications
    * Sample sequencer for F3YP18 motion controller module: [f3yp18.tar.gz [tar.gz]](http://www-linac.kek.jp/cont/epics/f3rp61/f3yp18.tar.gz)
* Tested software modules on F3RP61
    * [Building and testing procServ-2.5.1 (in Japanese)](http://www-linac.kek.jp/cont/epics/f3rp61/procServ-2.5.1_test.html)
    * [Building and testing autosave_R4-7 (in Japanese)](http://www-linac.kek.jp/cont/epics/f3rp61/autosave.html)
    * [Formating User SRAM (ext2, in Japanese)](http://www-linac.kek.jp/cont/epics/f3rp61/USER_SRAM.html)
    * [Formating disk with ext3](http://www-linac.kek.jp/cont/epics/f3rp61/ext3.html)
    * [Testing ntp](http://www-linac.kek.jp/cont/epics/f3rp61/ntp.html)
    * [Memory-consuming test program](http://www-linac.kek.jp/cont/epics/f3rp61/memory.html)
* [References](References)
* [Pathces](Patches)

## Pictures

### Beam mask controller at KEKB

[[images/rp61-mask4.jpg|]]