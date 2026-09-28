There are several benefits and risks associated with giving a user total administrative control over a computer system from an external location. While a remote system like root is efficient, flexible, and easy to troubleshoot, it has poor auditing, is prone to human error, and can easily be exposed to hackers. In this assignment, I was able to secure an SSH server from unauthorized remote access.

I did multiple things to disable root remote access. First, I went into the sshd_config file, where I changed the directives PermitRootLogin and PasswordAuthentication to no. Next, I went into the etc/passwd file and set the root's shell from /bin/bash to /sbin/nologin.

var/log/btmp shows a list of failed login records, while journalctl -u sshd shows login records for the specific user.

