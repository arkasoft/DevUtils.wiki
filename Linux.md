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

# How to “List Disk” in Linux
Any of these commands will work:
```lsblk
   fdisk -l 
   parted -l
```
The ```lsblk``` command has a ```-f``` option, which is very useful:
