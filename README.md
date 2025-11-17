# greaseweazle-cheatsheet
Handy commands for the greaseweazle.

## Introduction
Theses commands will work when executed from within your `greaseweazle` folder and the examples assume, your disk images reside in a subfolder called `Disks`. Replace the filenames accordingly.

## Reading
### Macintosh
#### Read Macintosh 400k Disk
`gw read --format=mac.400 Disks\test.img`
#### Read Macintosh 800k Disk
`gw read --format=mac.800 Disks\test.img`
#### Read Macintosh HD Disk
`gw read --format=ibm.1440 Disks\test.img`
### PC
#### Read PC HD Disk
`gw read --format=ibm.1440 Disks\test.img`
### Atari ST
#### Read ST Single Sided Disk
`gw read --format=ibm.360 Disks\test.st`
## Writing
### Macintosh
#### Write Macintosh 400k Disk
`gw write --format=mac.400 Disks\test.img`
#### Write Macintosh 800k Disk
`gw write --format=mac.800 Disks\test.img`
#### Write Macintosh HD Disk
`gw write --format=ibm.1440 Disks\test.img`
### PC
#### Write PC HD Disk
`gw write --format=ibm.1440 Disks\test.img`
### Atari ST
#### Write ST Single Sided Disk
`gw write --format=ibm.360 Disks\test.st`
