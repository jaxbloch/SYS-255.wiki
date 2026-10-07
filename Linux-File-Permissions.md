To create a group in Linux, use the groupadd command with sudo privileges.
To add users to a group, run usermod -aG (groupname) (username), also with sudo.

Linux file permissions are represented by letters. This is a list of the following permissions:

For users: 
* U (user owner) - This determines the permissions of the user that owns the file.
* G (group owner) - This applies to the permissions of the members of the file-owner group.
* O (other) - This sets the permissions of non-group members.

For permissions:
* R (read) - Allows users to view files.
* W (write) - Gives users the ability to edit files.
* X (execute) - Lets users run the contents of files.

To edit file permissions, run chmod (user(+, -, or =)permission) and specify which file.