Problem: Use the setuid binary in ~ to get the password in /etc/bandit_pass


Solution: There is an executable in ~ called bandit20-do. 

1. "ls -l bandit20-do" to see what permissions do the binary have 
	-rwsr-x--- 1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do
The bandit20 has the "s", meaning the setuid set for this binary. What that means is that another user
can run it with the owner's permissions. So the question becomes what can the binary do and how can we use that as user bandit19 ?


2. "./bandit20-do" to see what the binary can do. And it says to run "./bandit20-do whoami" and it outputs
	bandit20. Meaning, I ran "whoami" as bandit20.

3. so i can "cat /etc/bandit_pass/bandit20" as bandit20 using the "bandit20-do" binary
	./bandit20-do -- cat /etc/bandit_pass/bandit20

