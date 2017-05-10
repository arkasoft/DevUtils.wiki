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