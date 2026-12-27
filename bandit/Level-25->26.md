## Problem

We have an RSA private key on bandit25 to connect to bandit26. When we do, we only get an ASCII Art:

```text
  _                     _ _ _   ___   __  
 | |                   | (_) | |__ \ / /  
 | |__   __ _ _ __   __| |_| |_   ) / /_  
 | '_ \ / _` | '_ \ / _` | | __| / / '_ \
 | |_) | (_| | | | | (_| | | |_ / /| (_) |
 |_.__/ \__,_|_| |_|\__,_|_|\__|____\___/
```

Then, we get disconnected. We are told that the shell for user bandit26 is not `/bin/bash`.

## Solution

Find what the shell for bandit26 is, how it works, and how to break out of it.

**1.** Because we get disconnected and see ASCII Art when connecting to bandit26, there must be something that runs when we connect.

**2.** In bandit25, look for the first thing that runs when we connect to bandit26:

```bash
bandit25@bandit:~$ cat /etc/passwd | grep bandit26
bandit26:x:11026:11026:bandit level 26:/home/bandit26:/usr/bin/showtext
```

**3.** What is `showtext`?

```bash
file /usr/bin/showtext
/usr/bin/showtext: POSIX shell script, ASCII text executable
```

**4.** See the content of the `showtext` script:

```bash
bandit25@bandit:~$ cat /usr/bin/showtext
#!/bin/sh

export TERM=linux

exec more ~/text.txt
exit 0
```

`more` is like `cat`, but allows you to scroll through text that can't fit on the screen at once.

**5.** So, when we log in to bandit26, `more text.txt` gets executed.

**6.** Find a way to stay in the `exec more ~/text.txt` line. What happens when `more` can't fit the content (ASCII Art) on the screen?

**7.** Reduce the size of the terminal window you are using when you SSH into bandit26.

**8.** `more` has a lot of commands you can execute inside it. One of them is `vi`, a text editor.

So, inside `more`, we type `vi` and hit Enter.

**9.** Inside `vi`, according to the internet, we can switch the shell we are working with.

Check the shell you are currently using:

```vim
:set shell?
```

It should return:

```text
/usr/bin/showtext
```

**10.** Change the shell we are working in:

```vim
:set shell=/bin/bash
```

**11.** Use the new shell by typing `:shell`, and you will be dropped into bandit26's `/bin/bash` shell.

**12.** Run:

```bash
cat /etc/bandit_pass/bandit26
```

And you get the password for bandit26.
