Problem: Use git to reveal the password.

Solution:
1. Clone the repo
	git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo

2. List the files in the /repo and read the README.md file
	$ cat README.md 
# Bandit Notes
Some notes for level29 of bandit.

## credentials

- username: bandit29
- password: xxxxxxxxxx


3. Since the password is hidden, let's checkout the logs for git to see different
	states the repo has gone through.
	
	git log --oneline
	
	eaed925 (HEAD -> master, origin/master, origin/HEAD) fix info leak
	26663cf add missing data
	40f8253 initial commit of README.md
4. From the 3 commits, I am interested to the one that comes before the "fix info leak" one. I want to see the "add missing data" commit (26663cf)

5. So, let's switch to that commit and see the content of README.md to its content before it was modified
	git checkout 26663cf
	cat README.md
6. Get the password for user bandit29
	
