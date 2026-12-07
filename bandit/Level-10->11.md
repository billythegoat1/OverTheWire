Problem: Find a password that is stored in base64 encoded data.


Solution: After seeing the content of data.txt using cat, we can see that it is base64 encoded.
	If you are not sure which type of encoding you have, visit dcode.fr

	So, one simple way of revealing the ASCII text out of data.txt is using the base64
	command:
			base64 -d data.txt

		-d : decode
