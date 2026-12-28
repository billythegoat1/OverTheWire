Problem: Use git to clone a repo that is at ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo


Solution: Clone the repo and cat the content of the file that is inside

	git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
	
	cd /repo

	$ ls
	 README
	
	$ cat README 
