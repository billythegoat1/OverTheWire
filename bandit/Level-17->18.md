Problem: The password for the next level is in passwords.new and is the only line in the file that differs from passwords.old.

Solution:

As suggested in the "COMMANDS YOU MAY NEED" section, we will use the diff command to compare the two files:

	diff passwords.old passwords.new

This prints the differences between the two files.

< shows a line present in passwords.old but not in passwords.new.

> shows a line present in passwords.new but not in passwords.old.

Since the challenge tells us that only one line differs, the line marked with > is the password for the next level.
