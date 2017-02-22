The Computer Version of Social Engineering (Permissions) [teach]
~30 mins

- Convincing a person that you are to be trusted with certain information is one thing.
- Convincing the computer is similar: the computer thinks you have a certain identity (owner, administrator) and allows you to do certain things based on that.
- Permissions for a file can be changed with chmod. (students may be familiar with chmod -x, if they are then introduce the octal system)

Exercise: ~30-45 mins
- Locate any directories or files which use 777 permissions.
  - `$ sudo find / -type d -perm -002`
  - `$ sudo find / -type f -perm -002`


The Root User ~30mins
- The root user on a system can do anything--it can even directly manipulate the hardware, eg. turning on the webcam on its own.
- Without root permissions, some parts of the system can't run. So not having a root user at all isn't an option.
- The next best thing we can do, then, is be smart with the permissions we allow on files and directories, and disallow anyone from logging onto the computer as the root user.
- This is why we have superusers and sudo: this allows us to restrict actions that carry the potential for system control or damage. 
- With a superuser in place, it's a common security practice to remove the root user's shell and login. This isn't foolproof, but it stops any remote attackers from brute-forcing your root password and getting into your system.

Exercise: Have students disable logging in as root on the machines.

Rootkits: ~45mins
- A rootkit is a collection of tools used to bypass detection and perform tasks as the root user on the machine or on the network. 
- In doing this, a rootkit also disguises itself in ways that make it difficult for other users to see. For example, it may alias the `ls` command in a way that hides any files the rootkit doesn't want to be seen.
- Rootkits are often used for tasks like creating a botnet (a network of compromised computers used to perform DDoS attacks on a target), or keeping a saved log of passwords entered into the system.

How to avoid rootkits:
- Keep your system updated.
- Keep your firewall on and know how to look at the logs.
- Always, always, always give users on your machine or network ONLY the permissions they need to do their job!
- Use the immutable flag `chattr +i <filename>` to mark important system files as unchangeable.
- Keep backups of your files regularly in case you lose data.

Exercise (remainder of class):
- Rootkit detection with Tripwire: students will install Tripwire and then, under instructor supervision, install a rootkit. Students will understand how Tripwire knows a file has changed (via MD5 hash).
- Students will remove any processes affected by the rootkit and reinstall them.