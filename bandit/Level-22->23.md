Problem: A cron is running regularly in /etc/cron.d. What commands are being executed by the cron ?



Solution: Since we are looking for bandit23's  password, the cronjob_bandit23 is the one
 		that i directly decide to look at.

1. See the content of the cron (cronjob_bandit23):
	@reboot bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
	* * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null 
	
	The cron perform the same job like the previous challenge. Run a script at reboot and/or every 1 minute.
	
2. Look at the content of the  script the cron is running: /usr/bin/cronjob_bandit23.sh

	#!/bin/bash

	myname=$(whoami)
	mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

	echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

	cat /etc/bandit_pass/$myname > /tmp/$mytarget

	What does the script do ?
	1. It gets the username of the current user with $(whoami) and stores it in the "myname" variable
	2. Print what's in the double quotes after "echo"
	3. It then "cat" the passwprd of "myname" which happens to be the current user's username to  "tmp/$mytarget"

3. Using that same logic, instead of using the username that "whoami" will output which will be bandit22,
	How about we pass bandit23 directly do "myname" in order to get the password of bandit23 in "tmp/$mytarget" ?

4. Take the command that my target is getting the value from by replacing $myname by bandit23.
	echo I am user bandit23 | md5sum | cut -d ' ' -f 1
	
5. Take the output and "cat" the content that is in /tmp/[output_of_prev_cmd]
