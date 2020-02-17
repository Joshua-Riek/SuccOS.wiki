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

Functions relating to the command line interface
## [Cmos Functions](Cmos-Functions)

Functions relating to [`/src/cmos.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/cmos.asm)
* [cmosRead](Cmos-Functions#cmosRead) - Read the contents from a chosen CMOS register
* [cmosWrite](Cmos-Functions#cmosWrite) - Write to the chosen CMOS register
* [cmosReadDate](Cmos-Functions#cmosReadDate) - Get the system date from the CMOS
* [cmosReadTime](Cmos-Functions#cmosReadTime) - Get the system time from the CMOS
* [cmosDelay](Cmos-Functions#cmosDelay) - Use the CMOS to wait a period of time in seconds
* [bcd](Cmos-Functions#bcd) - Convert a value into a binary-coded decimal (BCD)
