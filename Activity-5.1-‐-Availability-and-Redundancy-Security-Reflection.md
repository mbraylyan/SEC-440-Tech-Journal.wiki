Problem 1: Web Server Protocol
* Both Web servers are operating out of port 80, on HTTP. This is an unsafe protocol, and could be easily solved by opening port 443 instead, which is the default port of HTTPS. HTTPS includes verification and encryption, which makes it much more secure than HTTP.

<br>

Problem 2: SSH Credentials
* Currently, if an attacker obtains credentials, they can access almost the entire network through SSH, other than web01, which has 2FA configured on it. This can be remedied in a number of ways, and it is most effective to implement all of them simultaneously. Firstly, credentials should be varied and different, so that a single username/password combination doesn't break the entire network open. Secondly, implementing proper segmentation and/or 2FA on more boxes would make it much more difficult to access the entire network from a single breach. 

<br>

Problem 3: SQL Vulnerabilities
* Currently, the MariaDB database has no protection, and is accessible by any machine on the network through the php page hosted on web01. While there is no sensitive information currently stored in the database, it is still potentially vulnerable to attacks. This could be solved by implemented SQL injection protections on the database and web server.