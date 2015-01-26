If you just want to try out Pupil on Ubunutu and you have a Mac/PC with SD-Card slot you can grab our specially prepared image to try it our.

This guide explains how to load our image of Ubunut 14.04 onto an SD-Card.

1. insert SD-Card. (We will erase all contents!)
2. find out its node name
```bash
diskutil list
```
This will print our somethimg like this:
```bash
⌘ ~/ diskutil list
/dev/disk0
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *251.0 GB   disk0
   1:                        EFI EFI                     209.7 MB   disk0s1
   2:                  Apple_HFS Macintosh HD            250.1 GB   disk0s2
   3:                 Apple_Boot Recovery HD             650.0 MB   disk0s3
/dev/disk1
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *16.0 GB    disk1
   1:                      Linux                         6.1 GB     disk1s1
   2:                      Linux                         7.7 GB     disk1s2
   3:                 Linux_Swap                         2.0 GB     disk1s3
```



