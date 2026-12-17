Problem: There is a setuid binary in the ~ directory that: 
	1. connect to the localhost to a port you will specify as its argument
	2. Reads a line on the connection to that connection and compares it to the bandit20's password.
	3. If there is a match, it will prints the password for the next level out.


Solution: 
	1. Run ./suconnect to see what happens.
	It needs the user to specify a port

	2. Using "nc" we will create a server that will listen to a specific port and will read
	   bandit20's password.

		echo -n "[bandit20's_password]" | nc -l -p 9876 &
		
		-n: tells echo to print a message without the trailing newline
		| : will take the message as input to the program on the right.
		nc : is a networking utility that reads and writes data across TCP or UDP connections
		    (In this case it is acting like a server)
		-l: Listen (Act like a server)
		-p: The port the server is going to listen on
		 &: Tells nc to continue running in the background

	3. Run ./suconnect with the port "nc" is listening on (9876)
		./suconnect 9876

	
	
	suconnect connects to Netcat on port 9876, receives the password, 
	and checks whether it matches bandit20's password.
