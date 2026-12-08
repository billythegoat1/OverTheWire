Problem: Just like the previous level, we get the password for the next level by submitting
	the current level's one to 127.0.0.1:30001.


Solution:

	1. Figure out what's running on 127.0.0.1:30001. To do that we'll run nmap
		nmap -p 30001 127.0.0.1
		output:      PORT      STATE SERVICE
			     30001/tcp open  pago-services1

	2.There is no specific use for pago-services1 that i could find. But on the "Helpful Reading Material" section, There is a 
	OpenSSL Cookbook - Testing with OpenSSL link. On it, It tells you how to connect to a
	TLS server.

	3. Try and connect to the "TLS" server using: openssl s_client -connect 127.0.0.1:30001
	
	4. Paste the password for the current level, and the password for the next level is
		the output.
