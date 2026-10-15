New OS: File Server

File Server (Windows) is an operating system that centrally stores, manages, and shares files across a network using the SMB protocol. It is built on NTFS or ReFS and uses a combination of Share Permissions and NTFS Permissions.

A Remote Server Administration Tool (RSAT) is software that allows an IT administrator or technician to control, configure, and troubleshoot a computer or server from a distant location over a network or the internet. Microsoft's RSAT has built-in and optional features for managing Windows Server roles and Active Directory.

To create a group policy that maps the S:\ drive to the FS\Sales share for all users in the Sales-Users group, I followed these steps:

* Open Group Policy Management - This can be done by opening Server Manager, clicking Tools, and selecting Group Policy Management.
* Create/Link a GPO - Right-click the OU containing your target users and select "Create a GPO in this domain and Link it here". You'll then want to name it; in this case, I chose "Map S Drive".
* Edit the GPO - Navigate to -> User Configuration -> Preferences -> Windows Settings -> Drive Maps
* Create a mapped drive - Right-click Drive Maps, select New, and click Mapped Drive. Configure the following General tab settings: Action - Update, Location - UNC path to the shared folder, Reconnect - Check box, Drive Letter - S
* Apply - Force an update by opening CMD and running gpupdate /force