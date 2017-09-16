# Set hostname

The following outlines in detail how to setup hostname for many distros.

[http://www.ducea.com/2006/08/07/how-to-change-the-hostname-of-a-linux-system/](http://www.ducea.com/2006/08/07/how-to-change-the-hostname-of-a-linux-system/)

In a nutshell for CentOS & Amazon Linux, there are two steps:

- Set hostname as root on the commandline
- Change the setting in `/etc/sysconfig/network`

# Configure the sshd server not to disconnect so fast

Edit the `/etc/ssh/sshd_config` file and typically uncomment the following to values:

```
ClientAliveInterval 30
ClientAliveCountMax 100
```

# Setup `scp` to copy from one remote server to another remote server

For `scp` todo this without you having to setup the keys and ports etc. on the remote server and perform the remote server to server copy modify you `~/.ssh/config` file to have entries such the ones shown below for each server:

```
Host remote1.example.org
Port 2222
IdentityFile /path/to/host1-id_rsa

Host remote2.example.org
Port 2222
IdentityFile /path/to/host1-id_rsa
```

Finally to make the command work you need to run the following:

```
scp -3 user1@remote1:/home/user1/file1.txt user2@remote2:/home/user2/file1.txt
```

The `-3` option instructs `scp` to route traffic through the machine on which the command is issued, even though it is a 3rd party to the transfer. This way, authorization credentials must reside only on the issuing PC, the third party.

# Configure SFTP

SFTP can be setup by simply configuring users to use `/usr/libexec/openssh/sftp-server` as their shell.  These users should also ideally belong to the group that you want uploaded files to belong to.

By default in the `/usr/libexec/openssh/sftp-server` file you will find the following line:

```
Subsystem sftp  /usr/libexec/openssh/sftp-server
```

If a new user is setup to have this as their shell then this user will be able to sftp to the machine and his commandset will be restricted to the FTP commands.

Therefore, we can add a user as follows:

```
# groupadd sftpusers
# useradd -g sftpusers -d /upload -s /usr/libexec/openssh/sftp-server kostakisb
# passwd kostakisb
```

In `/etc/passwd` you should see something like this:

```
kostakisb:x:503:501::/upload/:/usr/libexec/openssh/sftp-server
```

With these settings the user should be able to login to the machine with sftp and upload and download files.  However, if the machine has been setup not to allow interactive password logins for ssh, like AWS EC2 machines, then you will need to enable this for users and make sure that empty passwords are not allows.

You will need to make sure you have the following two lines in `/etc/ssh/sshd_config`:

```
PasswordAuthentication yes
PermitEmptyPasswords no
```

This setup now allows the user to login and navigate outside his home folder i.e. `/upload`.  We would want to jail him into his home folder and for this we need to add the following lines to the `/etc/ssh/sshd_config`:

```
Match Group spoken
    ChrootDirectory %h
    ForceCommand internal-sftp
    AllowTcpForwarding no
```
User permissions are preserved and there is no way to force the files and folders to have specific permissions other than those set by the user.  Passing the `-u 0002` option or `-m 775` simply seems to force the permissions to be set to those IF the user has tried to set them to something more than the value.  See this link for a better explanation:
[https://superuser.com/questions/937003/setting-default-group-permissions-via-sftp/937735#937735]()

Basically you have to set the permissions correctly as an end user when you create or upload folders and files.

# Installing Oracle Java

The best outline I have found is this one:

https://gist.github.com/rtfpessoa/17752cbf7156bdf32c59

# How to List Disks in Linux
Any of these commands will work:
```lsblk
   fdisk -l 
   parted -l
```
The ```lsblk``` command has a ```-f``` option, which is very useful:

# How to configure an LVM volume with EXT4
Here as an outline:

https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/High_Availability_Add-On_Administration/s1-LVMsetupnfs-HAAA.html

http://ask.xmodulo.com/mount-lvm-partition-linux.html

# How to set HostName in Linux
On CentOS 7 you can just type:

```hostnamectl```

which will then have an output like:

```
[root@p1 mnt]# hostnamectl
   Static hostname: p1.eccshield.com
         Icon name: computer-vm
           Chassis: vm
        Machine ID: f32e0af35637b5dfcbedcb0a1de8dca1
           Boot ID: c979b89f49d9492cab5392d9dcfd8c0e
    Virtualization: xen
  Operating System: CentOS Linux 7 (Core)
       CPE OS Name: cpe:/o:centos:centos:7
            Kernel: Linux 3.10.0-327.10.1.el7.x86_64
      Architecture: x86-64
```

You can set the hostname with:

```hostnamectl set-hostname "Your-Hostname"```

and check the values:

```hostnamectl status```
## YUM & RPM related
### How list the files installed by YUM or RPM

The following command shows how to list the associated files for the installed ```jenkins``` package.

```repoquery -l jenkins```
## Additional changes for AWS