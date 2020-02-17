* [cli](Cli-Functions)
* [cmos](Cmos-Functions)
* [disk](Disk-Functions)
* [fat](Fat-Functions)
* [kernel](Kernel-Functions)
* [keyboard](Keyboard-Functions)
* [memory](Memory-Functions)
* [serial](Serial-Functions)
* [string](String-Functions)
* [video](Video-Functions)

## [Cli Functions](Cli-Functions)

Functions relating to the file [`cli.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/cli.asm)
TODO

## [Cmos Functions](Cmos-Functions)

Functions relating to the file [`cmos.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/cmos.asm)
* [cmosRead](Cmos-Functions#cmosRead) - Read the contents from a chosen CMOS register
* [cmosWrite](Cmos-Functions#cmosWrite) - Write to the chosen CMOS register
* [cmosReadDate](Cmos-Functions#cmosReadDate) - Get the system date from the CMOS
* [cmosReadTime](Cmos-Functions#cmosReadTime) - Get the system time from the CMOS
* [cmosDelay](Cmos-Functions#cmosDelay) - Use the CMOS to wait a period of time in seconds
* [bcd](Cmos-Functions#bcd) - Convert a value into a binary-coded decimal (BCD)


## [Disk Functions](Disk-Functions)

Functions relating to the file [`disk.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/disk.asm)
TODO

## [Fat Functions](Fat-Functions)

Functions relating to the file [`fat.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/fat.asm)
TODO

## [Kernel Functions](Kernel-Functions)

Functions relating to the file [`kernel.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/kernel.asm)
TODO
## [Memory Functions](Memory-Functions)

Functions relating to the file [`memory.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/memory.asm)
TODO
## [Serial Functions](Serial-Functions)

Functions relating to the file [`serial.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/serial.asm)
* [initSerial](Serial-Functions#initSerial) - Setup the serial (com1) port
* [writeSerial](Serial-Functions#writeSerial) - Write some data to the serial port
* [readSerial](Serial-Functions#readSerial) - Read some data from the serial port
* [writeSerialStr](Serial-Functions#writeSerialStr) - Write a string to the serial port
* [writeSerialNumPadding32](Serial-Functions#writeSerialNumPadding32) - Write a formatted number to the serial port


## [String Functions](String-Functions)

Functions relating to the file [`string.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/string.asm)
TODO
## [Video Functions](Video-Functions)

Functions relating to the file [`video.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/video.asm)
TODO
