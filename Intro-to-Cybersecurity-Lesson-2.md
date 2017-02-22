*Before class, have ready at least 1 USB drive with an Ubuntu ISO. It does not have to be bootable - these will be used with VirtualBox*

The Computer Version of Social Engineering (Permissions) [teach]
~30 mins

- Convincing a person that you are to be trusted with certain information is one thing.
- Convincing the computer is similar: the computer thinks you have a certain identity (owner, administrator) and allows you to do certain things based on that.
- Permissions for a file can be changed with chmod. (students may be familiar with chmod -x, if they are then introduce the octal system)
- Never run as root unless first setting up a machine, and never allow more permissions than a program needs to run. You may be familiar with this principle already, but we'll search for badly permissioned files and fix them, and show how to disable root logins.

Exercise: ~15-30 mins
- Locate any directories or files which use 777 permissions. Change them to 755 or 700 as necessary.
  - `$ sudo find / -type d -perm -002`
  - `$ sudo find / -type f -perm -002`
- Have students disable logging in as root on their machines.

Creating a Safe Testing Environment: remainder of class
- Because root is so powerful, attackers and malware constantly try to get access to it, and this can permanently damage your system.
- With a virtual machine, we can keep malicious software contained without harming our host system (with proper precautions, of course). We can also make backups and keep multiple states of a machine at various levels of infection. And when it gets too damaged to use, we can simply delete the virtual machine and make another without ruining anything on our host.
- Next week we'll start working with programs that can run as root and cause serious damage to a system or network, so we'll need to keep them in this virtual machine we're making.
- Make sure to turn off Shared Clipboard and Shared Folders in the virtual machine before starting it.

Students will install VirtualBox for Ubuntu, and create a virtual machine running Ubuntu from the provided .iso file.

If students finish early, have them make a backup/state from their fresh machine. Then create a superuser, switch to that user, and disable logging in as root in the VM.

If there is a significant amount of remaining time, explain the basics of rootkits.

Rootkits: ~30mins

- A rootkit is a collection of tools used to bypass detection and perform tasks as the root user on the machine or on the network.
- In doing this, a rootkit also disguises itself in ways that make it difficult for other users to see. For example, it may alias the ls command in a way that hides any files the rootkit doesn't want to be seen.
- Rootkits are often used for tasks like creating a botnet (a network of compromised computers used to perform DDoS attacks on a target), or keeping a saved log of passwords entered into the system.

How to avoid rootkits:
- Keep your system updated.
- Keep your firewall on and know how to look at the logs.
- Always, always, always give users on your machine or network ONLY the permissions they need to do their job!
- Use the immutable flag chattr +i <filename> to mark important system files as unchangeable.
- Keep backups of your files regularly in case you lose data.
- Using a tool like Tripwire can alert you when certain files have been modified. Tripwire makes a unique identifier called a _hash_ from the contents of important files, and if the hashes don't match a known good copy, it alerts you that the file has changed.