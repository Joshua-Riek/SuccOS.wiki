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
* [itoa](String-Functions#itoa) - Converts a 32-bit number and base to a string
* [atoi](String-Functions#atoi) - Converts a string and base to a 16-bit number
* [convertFilename83](String-Functions#convertFilename83) - Convert the filename into a fat formatted filename (8.3 format)
* [padStr](String-Functions#padStr) - Pad a string with Ascii characters
* [parseStr](String-Functions#parseStr) - Split the string into tokens
* [strCmp](String-Functions#strCmp) - Checks to see if the two passed strings are equal to each other or not
* [strLen](String-Functions#strLen) - Get the length of a string
* [charToLower](String-Functions#charToLower) - Convert an Acsii letter to a lowercase character
* [charToUpper](String-Functions#charToUpper) - Convert an Acsii letter to a uppercase character

## [Video Functions](Video-Functions)

Functions relating to the file [`video.asm`](https://github.com/SpookyVerkauferin/SuccOS/blob/master/src/video.asm)
TODO
* [setupVideo](Video-Functions#setupVideo) - Get the cursor position from the BIOS, then save for use
* [videoWriteChar](Video-Functions#videoWriteChar) - Write a character into video memory
* [videoWriteStr](Video-Functions#videoWriteStr) - Write a string into video memory
* [videoWriteNumPadding32](Video-Functions#videoWriteNumPadding32) - Write a 32-bit number into video memory with padding
* [videoWriteNumPadding](Video-Functions#videoWriteNumPadding) - Write a 16-bit number into video memory with padding
* [videoWriteNum32](Video-Functions#videoWriteNum32) - Write a 32-bit number into video memory
* [videoWriteNum](Video-Functions#videoWriteNum) - Write a 16-bit number into video memory
* [videoScroll](Video-Functions#videoScroll) - Scroll the screen up one line, if cursor is on the last available line.
* [videoClearScreen](Video-Functions#videoClearScreen) - Clear the screen of text
* [videoSaveScreen](Video-Functions#videoSaveScreen) - Save the contents of the screen into memory
* [videoRestoreScreen](Video-Functions#videoRestoreScreen) - Restore the contents of the screen from memory
* [videoUpdateBiosCur](Video-Functions#videoUpdateBiosCur) - Update the BIOS cursor
* [videoUpdateCur](Video-Functions#videoUpdateCur) - Update the hardware cursor
