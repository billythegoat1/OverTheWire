Problem: Find the password stored in data.txt. The file is a hexdump of a file that has been repeatedly compressed.

Solution:

First, create a temporary directory and copy data.txt into it so that I don't mess with the original file.

mktemp -d
cp data.txt /tmp/tmp.rwFKSxQfbS
cd /tmp/tmp.rwFKSxQfbS

Since data.txt is a hexdump, I used xxd -r to reverse it and recreate the original binary file.

xxd -r data.txt data.bin

I then used file to identify the file format and determine which decompression tool to use.

file data.bin

The file was compressed multiple times using different formats. I repeatedly identified the format using file and extracted the contents using the appropriate tools:

gzip -d – decompresses gzip files.

bzip2 -d – decompresses bzip2 files.

tar -xf – extracts tar archives.

Some files needed to be renamed with the appropriate extensions before decompressing them.

I repeated this process until I reached data8, which contained the password.

Finally, cat data8

xxd -r reverses a hexdump, file helps identify file formats, and knowing your compression tools makes life a lot 
