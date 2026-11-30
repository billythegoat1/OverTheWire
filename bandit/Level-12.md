SSH into the level: ssh -p 2220 bandit1@bandit.labs.overthewire.org

-I first list the files that are into the directory using "ls".

-Only a file named "-" is there. When you "cat -", the terminal "freezes"

-Why ? I don't know.

-Investigate further with "file -" to see what kind of file it is.

-Nothing, the terminal "freezes" again

- A hint tells us to google search "dashed filename"

- Solution: Use a relative path to see the content. "cat ./-"

What was the problem ? A dash(-) is interpreted by the shell as STDIN
/STDOUT. So "cat -" will cause the shell to wait for input. Hence the
"FREEZE".
