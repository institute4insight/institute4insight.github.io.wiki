Configuring **password-less SSH** is crucial for working across multiple (UNIX) systems. Hereby, "password-less" means that SSH authenticates a connection by using private/public key-pairs from the respective hosts, and won't prompt for a password.
Using the CLI users can easy start prorgams on remote machines with commands like
```
$ ssh remote_host run_analysis.py
```
or copy files back and forth between systems
```
$ scp -r my_data remote_host:/local/data/foo
```

## Creating key pairs on Mac OS and Linux
All users need to do is open the Terminal window and type the command 
```
$ ssh-keygen
```
The program prompts for input, hit <Enter> to accept the defaults (which will be just fine).
For detailed https://www.macworld.co.uk/how-to/mac-software/how-generate-ssh-keys-3521606/


## Creating key pairs on MS Windows
The terminal software SmartTTY http://smartty.sysprogs.com will perform the setup automatically when the "password-less" option is checked.

Alternatively, there is a set of PuTTY commands that can be downloaded from https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Instructions can be found at https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows 


## Configure system to allow password-less login
This following outlines the steps to configure password-less login.
1. create a private/public key-pair on the user's workstation (from which to connect to a *remote* server)
2. copy the **public key** (by default the file `.ssh/id_rsa.pub` to the remote system
3. login to the remote system, and 
   1. create a `.ssh` directory on the user's home directory, if it doesn't exist
   2. add the public key from the workstation to the **end** of the file `~/.ssh/authorized_keys` (Make sure not to overwrite any existing entries!)


```
# If `.ssh` doesn't exists
$ ssh-keygen
$ chmod 700 .ssh
$ cat some location/remote_id_rsa.pub >> .ssh/authorized_keys
$ chmod 600 .ssh/authorized_keys
# For systems that use SELinux (like the RedHat workstations)
$ restorecon -R -v ~/.ssh
```