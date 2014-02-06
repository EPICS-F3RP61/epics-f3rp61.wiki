If you use the BSP R2.01, that was released in June 2010, with the device support V1.0 (f3rp61_090402.tar.gz), you need to apply the following patch against drvF3RP61.c. This was a minor bug which did not affect anything with the BSP R1.01. (Jul.16.2010.)

    --- drvF3RP61.c.org     2009-01-27 10:20:42.000000000 +0900
    +++ drvF3RP61.c 2010-07-16 12:06:26.000000000 +0900
    @@ -83,7 +83,7 @@
       }
     
       for (i = 0; i < M3IO_NUM_UNIT; i++) {
    -    for (j = 0; j < M3IO_NUM_SLOT; j++) {
    +    for (j = 1; j < (M3IO_NUM_SLOT + 1); j++) {
           f3rp61_module_info[i][j].unitno = i;
           f3rp61_module_info[i][j].slotno = j;
           ioctl(f3rp61_fd, M3IO_GET_MODULE_INFO, &f3rp61_module_info[i][j]);