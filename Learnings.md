Welcome to the VoxelabAries-Comms wiki!

Here's some stuff i learned.
Printer just sends gcode over TCP on port 8899.
Start communication by sending "\~M601 S1\n" after connecting.

You can send regular gcode at this point, but all messages have to be prefixed with "\~"


If you want to save files, things get tricky.

~M28 [filelength] 0:/user/[filename].gcode\n

send entire file in slices of header + 4096 bytes, if there's not enough data for a slice, pad with 00.
Each slice contains a 16 byte header that goes as follows

First four bytes are always "5A 5A A5 A5"

Second four bytes are the number of the slice you're sending, starting at "00 00 00 00"

Third four bytes are the length of the slice.

Fourth four bytes are a CRC-32 0xEDB88320 checksum of the slice you're sending, without the padded 00's.


After this, the rest of the slice is normal gcode.
M29 to save.

The printer uses xgcode 1.0, [this person](https://github.com/slic3r/Slic3r/issues/4869) has a good analysis
