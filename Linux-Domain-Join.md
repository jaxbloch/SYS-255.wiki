To allow a Linux computer to join a Windows domain, you need to first:
* Configure the Linux system's DNS to point to the Windows Domain Controller, ensuring that it can resolve the domain's FQDN.
* Sync the Linux system's clock time with the DC's.
* Grant the Active Directory account permissions to allow computers to join the domain.

Once these things are done, you will need to install the required packages that will allow the process to succeed.

For this specific Linux OS, run this command: sudo yum install realmd oddjob oddjob-mkhomedir sssd adcli krb5-workstation samba-common-tools

