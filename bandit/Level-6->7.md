Problem: A slightly more version of the previous challenge. Instead of searching a specific
	directory, we are asked to find  a file somewhere in the server.
	The file has 3 characteristics that sets it apart: User, Group, and Size




Solution: find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null


What it means ? "find" is told to start looking at the root directory "/", look for a file
"f" that belongs to a certain "user" AND a certain group, and to direct any error outputs
to /dev/null "2>/dev/null" which is essentially throwing them away.

When searching from /, you might encounter directories where your user doesn't have
permission to read their contents.

You can try without 2>/dev/null and notice the difference. 
