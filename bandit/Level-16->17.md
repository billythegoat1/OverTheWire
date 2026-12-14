Problem: Find the credentials for bandit17 on one of the servers listening on localhost.

Solution:

1. Scan for open ports and identify the services running on them:

   
   nmap -sC -sV -p 31000-32000 localhost
   

   - -sC runs Nmap's default scripts.
   - -sV attempts to identify service versions.
   - -p specifies the port range to scan, as indicated in the level goal.

   The scan returned five open ports:

   
   31046/tcp open  unknown
   31518/tcp open  unknown
   31691/tcp open  unknown
   31790/tcp open  unknown
   31960/tcp open  unknown
   

2. I tried connecting to the two ports that returned TLS/SSL-related information. Port `31518` returned whatever I typed, so I moved on to the other port.

3. Connect to port `31790` using OpenSSL:

   
   openssl s_client -connect localhost:31790 -adv
   

   Without `-adv`, the connection displays `KEYUPDATE`. I wasn't sure what that meant, but the helpful note pointed me towards the `CONNECTED COMMANDS` section in the `openssl-s_client` man page.

4. After connecting, I used the available commands to retrieve the private SSH key.

5. Copy the private key to your local machine and change its permissions:

   
   chmod 400 priv_key_bandit17
   

   You can name the key whatever you want. `400` gives the owner read-only permission, which is sufficient for SSH.
   
   Next: Use the private key to SSH into bandit17 and retrieve the password.
