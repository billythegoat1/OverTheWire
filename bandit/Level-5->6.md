Problem: Find a file that is somewhere in the inhere/ directory that is human-readable, 1033 bytes
	in size and is not an executable


In other words, find a text file that is 1033 bytes.

Solution: Utilize the knowledge from the previous challenge. Use find and file to find that file with
	a little twist: the size. It turns out find has an argument (size) we can add to the command
	we used previously.

	find . -type f -size 1033c -exec file {} + | grep "ASCII"

	The c just means character. So -size 1033c matches files that are exactly 1033 bytes in size
