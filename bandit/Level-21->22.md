Problem: A program is running automatically at regular intercal from cron. Look in /etc/cron.d/ for its
	configuration and see what command is being executed.


Solution: If we run cron or crontab, we get a permission denied.


	1. Look in /etc/cron.d while only listing files we have permissions to read from.
		ls -l /etc/cron.d/
		
		Only 4 files we can read from. And "cronjob_bandit22" interests us since we are looking
		for the next level password.

	2. When we read the content for "cronjob_bandit22":
		@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
		* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null

		The first line says: At reboot, run "/usr/bin/cronjob_bandit22.sh" as user "bandit22"
		and redirect all the output to /dev/null

		The second line says the same thing as the first except to run "/usr/bin/cronjob_bandit22.sh"
		every minute(* * * * *)

	3. Read the content of the script being executed at reboot and/or every minute.

		cat /usr/bin/cronjob_bandit22.sh

		#!/bin/bash
		chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
		cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv

		The script changes the file permissions of /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv to
		-rw-r--r--. Meaning Everyone in (Others) can read the file. bandit21 happens to belong to Others

		Then, It outputs the password for bandit22(/etc/bandit_pass/bandit22) into the same file It changed its permissions.

	4. Read the content of /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv to get the password for bandit22

