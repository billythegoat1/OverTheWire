Problem: From the previous level, we got a warning that seeing Byebye! is related to Bandit 18.

When we try to SSH into bandit18 and provide the password, we indeed get kicked out with the Byebye! message.

Someone modified the .bashrc file so that users are immediately logged out when an interactive Bash session starts.


The .bashrc file contains shell configuration settings, such as aliases, environment variables and other customisations.


Solution:

We don't actually need to open an interactive SSH session to run cat readme. We can pass the command directly to SSH as an argument. SSH will execute it on the remote machine, display the output and then close the connection.

ssh -p 2220 bandit18@bandit.labs.overthewire.org "cat readme"

Enter the password for bandit18 when prompted, and the command will return the password for the next level.
