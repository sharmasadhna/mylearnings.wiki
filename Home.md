**Linux Debug tools & Commands:**
* Readelf
readelf –header a.out : which OS(linux), how many bits(32-64), Little/Big-endian etc.
readelf --symbols a.out : all the symbols sorted with their type, size, loc/glob and values
* Objdump
objdump -s a.out : all sections
objdump -d a.out : dissemble all sections, shows assembly code for all functions
* Nm : 
nm --print-size --size-sort --radix=d a.out : size of all symbols in decimal format
* Strace : system calls
* Ltrace : library calls
**NOTE : **Symbol table: created by all functions and global vars


