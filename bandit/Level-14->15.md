Problem: Submit the password of the current level to localhost:30000


Solution: The password for bandit14, according to the previous level, is at /etc/bandit_pass/bandit14.

	1. So, cat /etc/bandit_pass/bandit14 gives us the password.

	2. Submit the password to localhost:30000

	What does that even mean? We don't. That's why we need nmap to tell us what service
	is running on localhost:30000.

	3. Run nmap: nmap -p 30000 127.0.0.1
		nmap output:
			 PORT      STATE SERVICE
			 30000/tcp open  ndmps
	4. Do a little research what ndmps do and how to connect to it. Apparently, you can
	    test connectivity to it using telnet.
	
	5. So, telnet 127.0.0.1 30000

	6. Paste in the password we got in step 1.
