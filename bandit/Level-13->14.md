GNU nano 8.7.1                          Level-13->14.md                                     
Problem: The password for the next level is stored in /etc/bandit_pass/bandit14. But, we
        won't get to use it like we did earlier. This time we will use a ssh private key
        to log onto the next level.


Solution:

1. Copy the content of "sshkey.private" in the home directory to our machine.

2. ssh -p 2220 bandit14@bandit.labs.overthewire.org -i priv_key

We ssh into the next level like we would, and add "-i" to tell ssh we are using a private key>

I saved the private key into a file called priv_key(You can name however you want)

3. Get an error
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0640 for 'priv_key' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "priv_key": bad permissions
bandit14@bandit.labs.overthewire.org's password:


SSH is telling you that the private ssh key file permissions are too open and can't let you i>

4. Use chmod to change the permissions of the file: chmod 600 priv_key

600 means we are only allowing the owner of the file to read and write to the file, group mem>

If you are not too familiar with file permissions in linux, Zeroes&Ones have an amazing video>


5. Try the previous again with the file's permissions changed and it should let you in
