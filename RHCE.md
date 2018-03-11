
-------------------------
RHCSA : CHAPTER 1-9
RHCE  : CHAPTER 10-17
-------------------------

-----------------------------------------------------------
CHAPTER I : PREPARE FOR REDHAT CERTIFICATION: INSTALLATION 
-----------------------------------------------------------

# A “rebuild” is software that is built by a third party from the same source
# code as the original “build.” On the other hand, a “clone” is built from different
# source code.The source code is released in Source RPM package format, which means the RPM
# packages can be built using the rpmbuild command.


rpm --query --all  # lists all packages currently installed on the local system
rpm --query -all   # lists all files in all packages on the local system

Installation of RHEL 7 is supported only on systems with 64-bit CPUs

/usr/share/doc/ # During exams:  man pages and as well as documentation in these dirs avalable

/proc/cpuinfo  , vmx(Intel) or svm (AMD) flags
# To configure VMs on RHEL 7, be sure to choose a system that supports hardware-assisted virtualization, 
# along with Basic Input/Output System (BIOS) or Universal Extensible Firmware Interface (UEFI) menu options
# that allow you to activate hardware-assisted virtualization. A configuration that supports hardware-assisted
# virtualization will have either the vmx (Intel) or svm (AMD) flags in the /proc/cpuinfo file.


HDD : # need both a UEFI firmware and a GPT-partitioned disk to boot from a drive larger than 2TB


■ Virtual Machine Options

# Hosted vs. bare-metal hypervisor Applications such as VMware Player and VirtualBox are hosted hypervisors
# because they run on a conventional operating system such as Microsoft Windows 8. Conversely, bare-metal
# virtualization systems, such as VMware ESXi and Citrix XenServer, include a minimal operating system
# dedicated to VM operations.

# Paravirtualization vs. full virtualization Full virtualization allows a guest OS to run unmodified on a hypervisor,
# whereas paravirtualization requires specialized drivers to be installed in the guest OS.

sha256sum rhel-server-7.0-x86_64-dvd.iso # calculates the SHA256 checksum for the initial RHEL 7 DVD iso

# The Red Hat virtualization product is KVM

VM Setup for exams : 16 GB HDD , 1 GB RAM and swap.

/boot 500MB  regular partition only
/     10GB 
/home 1024MB 
Swap  1024MB

server1 => # Main server to practice with the labs in this book, configured as server1.example.com on the 192.168.122.0/24
# network. This book assumes a fixed IP address of 192.168.122.50. 
tester1 => # Secure shell server that supports remote access, configured as tester1.example.com on the 192.168.122.0/24 network.
# May include servers for client testing, such as the Domain Name Service (DNS). This book assumes a fixed IP address of 192.168.122.150
outsider1 => # Workstation on a third IP address, configured as outsider1
# .example.org. Some services should not be accessible from that workstation. This book assumes a fixed IP address of 192.168.100.100

ip address show # vibr0 vibr1


■■ BOOT OPTIONS:

#Boot from a RHEL 7 Binary DVD.
#Boot from a USB drive containing the RHEL 7 Binary DVD image.
#Boot from a minimal RHEL Boot CD.
#Boot from a USB key containing a minimal RHEL Boot CD image.
#Boot from a Kickstart server using a PXE network boot card.

dd if=name-of-image.iso of=/dev/sdc bs=512k # create a bootable USB key

# To force installation in text mode if you wish. To do so, highlight the Install Red Hat Enterprise Linux 7.0 option and press the tab key.
# When you do, the following options are revealed on that screen, on one line:

> vmlinuz initrd=initrd.img inst.stage2=hd:LABEL=RHEL-7.0\x20Server.x86_64 quiet #  add inst.text to the end of this line.

Two partitioning schemes are available on modern PCs: 
the traditional Master Boot Record (MBR) and the newer GUID Partition Table (GPT) scheme.
MBR supports 3 + 12 (extended) = 15 partitions , GPT upto 128 

Installation Software Categories

Minimal Install : #Includes a minimal list of packages for the operating system
Infrastructure Server : #Installs basic packages for Red Hat as a server
File and Print Server : #Configures a system with Samba, NFS, and CUPS
Basic Web Server : #Sets up a system with the Apache web server
Virtualization Host : #Configures a system for running virtual machines using the KVM hypervisor
Server with GUI : #Same as the Infrastructure Server, plus a GUI   QQ yum groupinstall "Server with GUI" 


Package Groups # The details of the RPMs associated with each package group are stored in an XML file in a /repodata directory.
# <grouplist> section are all mandatory, those listed under <optionlist> are optional in the XML file

 yum group info base # base is the grouplist

# For the boot process, RHEL 7 includes systemd, which replaces the SysVinit-based Upstart system available on RHEL 6

sestatus # Default Security Settings,  SELinux is enabled in enforcing mode by default. You can confirm

firewall-cmd --list-all # lists the network interfaces in the default firewall zone, along with the allowed inbound services.

iptables -L # On a physical host running the KVM hypervisor, you may notice additional firewall rules

/proc/sys/net/ipv4/ip_forward # If the content of this file is set to 1, IPv4 forwarding is active.

/etc/sysctl.conf ==> net.ipv4.ip_forward=1 , sysctl -p # To permanently activate IP forwarding.

%% CONFIGURE DEFAULT FILE SHARING SERVICE [ HTTP or FTP ]

mount /dev/cdrom /media OR
mount -o loop rhel-server-7.0-x86_64-dvd.iso /media
cp -a /media/. /path/to/dir

yum -y install httpd # The Apache web server uses the /var/www/html | config file in the /etc/httpd/conf/httpd.conf 
systemctl start httpd # http://127.0.0.1/ to verify
systemctl enable httpd

Configure Apache as an Installation Server: #in addition to the above steps do the following:

mkdir /var/www/html/inst ; cp -a /media/. /var/www/html/inst/
chcon -R --reference=/var/www/html /var/www/html/inst #  ensure files have the right SELinux context
firewall-cmd --permanent --add-service=http ; firewall-cmd --reload  # Open port 80
systemctl restart httpd ; systemctl enable httpd.   # http://127.0.0.1/inst verify


Share Copied Files via FTP Server # vsFTP server includes the /var/ftp/pub directory for published files

yum install vsftpd ; chcon -R -t public_content_t /var/ftp/ # apply appropriate selinux context.
systemctl start vsftpd ; systemctl enable vsftpd # ftp://127.0.0.1/. -> pub default.

firewall-cmd --permanent --add-service=ftp
firewall-cmd --reload


------------------------------------------------------------------------------------
CHAPTER II : VIRTUAL MACHINES (USING KVM) AND AUTOMATED INSTALLATION (KICKSTART)
------------------------------------------------------------------------------------

Configure KVM for Red Hat

To install any s/w : Applications | System Tools | Software (Virtualization tab) or

yum group install "Virtualization Host" "Virtualization Client" 
lsmod | grep kvm # kvm_intel or kvm_amd | svm or vmx flag is listed in the contents of the /proc/cpuinfo | # modprobe kvm_amd/intel

qemu-kvm       - The main KVM package
libvirt        - The libvirtd service to manage hypervisors
libvirt-client - The virsh command and clients API to manage virtual machines
virt-install   - Command-line tools for creating VMs
virt-manager   - GUI VM administration tool
virt-top       - Command to display virtualization statistics
virt-viewer    - Graphical console to connect to VMs
virt-clone     - Clone a VM

Configure the Virtual Machine Manager # Applications | System Tools | Virtual Machine Manager | part of the virt-manager package.

Part of virt-manager package # Applications | System Tools | Virtual Machine Manager. File | Add Connection
>Configuration by Hypervisor # Right-click the localhost (QEMU)
>Virtual Networks on a Hypervisor 
# 1. assigned addresses are configured to be translated using Network Address Translation (NAT)
# when traffic is forwarded to a physical network adapter.
# 2. If enabled : (DHCP), it’s automatically given an IP address from the noted range.
# 3. To add addn virtual adapters: Click the plus sign in the lower-left corner of the Virtual Networks tab
>Virtual Storage on a Hypervisor
/var/lib/libvirt/images # directory for virtual images

 $ mkdir /home/michael/KVM # dedicate a partition or logical volume
 $ su - root
 semanage fcontext -a -t virt_image_t '/home/michael/KVM(/.*)?' # set the appropriate SELinux contexts
 restorecon /home/michael/KVM # retains the default SELnx settings for the file_contexts file in the /etc/selinux/targeted/contexts/file
 rmdir /var/lib/libvirt/images
 ln -s /home/michael/KVM /var/lib/libvirt/images

>Network Interfaces on a Hypervisor # Bridge Bond Ethernet or VLAN (+ icon)


*Configure a Virtual Machine on KVM

# QEMU hypervisor
virt-manager # Virtual Machine Manager in the GUI. Another way to do so is from a GUI-based command line tool. Step by Step [self explained]

Add Virtual Hard Drives: # Run Virtual Machine Manager or virt-manager command.

/etc/libvirt  | /var/lib/libvirt # #KVM-based VMs are normally configured in these two different directories.  
/etc/libvirt/qemu  # When a KVM VM is configured, it is set up in files in XML format in here
/var/lib/libvirt/images # VM inages

systemctl restart libvirtd # After editing the above dirs libvertd needs to be restarted.

*Control Virtual Machines with CLI: # virt-install, virsh, and virt-clone

virt-install --help # install VM's
virsh destroy tester1.example.com # to recreate VM first destroy.
rm /etc/libvirt/qemu # Delete the associated XML configuration file.
rm /var/lib/libvirt/images # Delete associated image.
virsh undefine tester1.example.com --remove-all-storage

virt-install -n(--name) outsider1.example.org \
-r(--ram) 1024 -vcpus=2 \
--disk path=/var/lib/libvirt/images/outsider1.example.org.img,size=16 \
-l ftp://192.168.122.1/pub/inst \
-x ks=ftp://192.168.122.1/pub/ks1.cfg
--os-type=Linux \
--os-variant=rhel7


*VIRSH COMMAND

virsh list --all

#Id Name State
#----------------------------------
#- server1.example.com shut off
#- tester1.example.com shut off

virsh start server1.example.com
virsh shutdown server1.example.com
virsh destroy server1.example.com
virsh autostart tester1.example.com # creates a soft linked file in the /etc/libvirt/qemu/autostart directory
virsh autostart --disable tester1.example.com # or remove the soft link.

*The virt-clone Command

virt-clone --original=server2.example.com \
--name=tester1.example.com \
--file=/var/lib/libvirt/images/tester1.example.com.img \ #specify a path to a virtual disk using the --file switch
--file=/var/lib/libvirt/images/tester1.example.com2.img #for every disk of the original virtual machine that you want to clone

* Automated Installation Options

- 2 methods for creating the required Kickstart configuration file:
#Start with the anaconda-ks.cfg file from the root user’s home directory, /root
#Use the graphical Kickstart Configurator, accessible via the system-config-kickstart

Set Up Local Access to Kickstart
# edit the anaconda-ks.cfg file as desired (needs read pers for all users)
mount /dev/sdb1 /mnt , cp ks.cfg /mnt # mount local media and copy this file on it.

> vmlinuz initrd=initrd.img inst.stage2=hd:LABEL=RHEL-7.0
\x20Server.x86_64 quiet

#Append to the above the following
ks=hd:sdb1:/ks.cfg # OR
ks=cdrom:/ks.cfg

*Network Access to Kickstart

# assume there’s a ks.cfg file in the FTP server’s /var/ftp/pub directory

ks=ftp://192.168.122.1/pub/ks.cfg # OR adding the following directive to the end of the vmlinuz line
ks=nfs:192.168.122.1:/ks.cfg # OR
ks=http://192.168.122.1/ks.cfg

*Sample Kickstart File
# retain the order of the directives, do not need to use all the options

#version=RHEL7 # file was created for RHEL 7
authconfig --enableshadow --passalgo=sha512 # sets up the Shadow Password Suite | SHA512 algorithm starts with a $6:
cdrom # install media
nfs --server=192.168.122.1 --dir=/inst  # source of the installation files OR
url --url http://192.168.122.1/inst  # OR
url --url ftp://192.168.122.1/pub/inst
harddrive --partition=/dev/sda10 --dir=/tmp/michael/  # If ISO file that represents the RHEL 7 DVD exists on a local hard drive partition
firstboot --disabled # if enabled setup agent during the first installation
ignoredisk --only-use=vda # specifies volumes only on the noted vda drive

network --device eth0 --bootproto dhcp # if there’s a DHCP server for the local network.

network --bootproto static --device=eth0 --gateway=192.168.122.1 # Define local all configs "must be on one line"
--ip=192.168.122.150 --netmask=255.255.255.0 --noipv6
--nameserver==192.168.122.1 --activate
network --hostname tester1.example.com

rootpw --iscrypted $6$5UrLfXTk$CsCW0nQytrUuvycuLT317/
user --groups=wheel name=michael --password=... --iscrypted --gecos="MJ" # create a user during the boot process
firewall --service=ssh # services that are allowed through the firewall
selinux --enforcing # --enforcing, --permissive, or --disabled
bootloader --location=mbr --boot-drive=vda 
clearpart --all --initlabel –-drives=vda # clears all partitions | --initlabel initializes that drive. | 
#--onpart directive specifies partition device files

part /boot --fstype="xfs" --size=500
part swap --fstype="swap" --size=1000
part / --fstype="xfs" --size=10000
part /home --fstype="xfs" --size=1000

# other options such as logical volumes configure physical volumes (PVs), volume groups (VGs), and logical volumes (LVs), in that order.
part pv.01 --fstype="lvmpv" --ondisk=vda --size=11008
part /boot --fstype="xfs" --ondisk=vda --size=500
part swap --fstype="swap" --ondisk=vda --size=1000
volgroup rhel --pesize=4096 pv.01
logvol / --fstype="xfs" --size=10000 --name=root --vgname=rhel
logvol /home --fstype="xfs" --size=1000 -name=home --vgname=rhel

#point to the FTP network installation source
repo --name="Red Hat Enterprise Linux" --baseurl=ftp://192.168.122.1/pub/inst --cost=100

reboot, shutdown, halt, or poweroff. # Final step

%packages # list of package groups that are installed
@base
@core
...
@print-client
@x11
%end

%post

ksvalidator ks.cfg #  utility to verify the syntax of the Kickstart file

## Exercise:Create and Use a Sample Kickstart File

#/root/anaconda-ks.cfg file on server1.example.com. Copy it to ks.cfg
# url --url ftp://192.168.122.1/pub/inst
# ksvalidator
#  copy and : chmod +r /var/ftp/pub/ks.cfg  , Copy the ks.cfg file to the base directory of the installation server
# restorecon /var/ftp/pub/ks.cfg
# firewall-cmd --permanent --add-service=ftp
# firewall-cmd --reload

# ks=ftp://192.168.122.1/pub/ks.cfg # At the Red Hat Installation menu, highlight the first option and press tab and append this.


**The Kickstart Configurator # Red Hat GUI tool

yum install system-config-kickstart


system-config-kickstart # To launch GUI

system-config-kickstart /root/anaconda-ks.cfg # To start it with the default configuration for the local system
# Basic Configuration
# Installation Method    : NFS, HTTP, or FTP. or DVD , name or IP address of the NFS server
# Boot Loader Options    : Linux boot loader GRUB are normally installed on the MBR
# Partition Information  : Clear Master Boot Record option allows you to wipe the MBR from an older 
						  #hard disk that might have a problem there; it includes the zerombr command in the Kickstart file
# Network Configuration  : IP , etc or configure the use of a DHCP server
# Authentication         : NIS, LDAP, Kerberos5 SMB , etc
# Firewall Configuration : configure a default firewall
# Display Configuration
# Package Selection
# Installation Scripts : add pre-installation and post-installation scripts

**SSH

~/.ssh/config # Host * # applies to all hosts

GSSAPIAuthentication yes  # provides support for Kerberos authentication
ForwardX11Trusted yes

telnet localhost 21 # Checking Ports with telnet

nmap localhost # port scanning tool. detects and reveals those services that are running on the local system

#Not shown: 999 filtered ports
#PORT STATE SERVICE
#22/tcp open ssh ...snip

*Configure an E-mail Client

mutt -f pop://username@host # POP3 
mail -s 'hosts file' < /etc/hosts root@server1.example.com # SMTP , sending mail
mail # no. to read, d to delete Reading Mail Messages

*Text and Graphical Browsers

elinks http://www.google.com
elinks http://192.168.122.1/inst # If we have set up an Apache file server on the /var/www/html/inst directory

*lftp to Access URLs
ftp ftp.redhat.com # Connect to a server such as ftp.redhat.com
lftp 		       # It automatically attempts an anonymous login !pwd !ls commands on local end.



-----------------------------------------------------------
CHAPTER III : FUNDAMENTAL CLI SKILLS
-----------------------------------------------------------

/usr/share/doc # Locate, read, and use system documentation including man, info, and files in here

**SHELLS: bash default
*Virtual Terminals: # access to the console of a RHEL system, you can use six virtual terminals to open six independent login sessions.

/etc/systemd/logind.conf # Virtual terminals are defined by this file. /dev/tty1-/dev/tty6

*Text Streams and Command Redirection # stdin stdout stderr
  dmesg | less ; ls > filelist # redirect each of these streams to or from a file.
  database < datafile # contents of that datafile can be sent to the database program
  program 2> /dev/null # redirecting the error stream to the special device file /dev/null
  program &> output-and-error # sends both the standard output and error to a file or device

*Environment PATHs # echo $PATH
~/.bash_profile, ~/.profile, /etc/profile[.d] # PATH is determined globally by current settings in these file or by scripts in the directory

ls -Z # returns SELinux contexts : system_u, object_r, var_t, and s0 output demonstrates the current SELinux context
cp -a /home/mc/. /mnt/ # -a switch, supports recursive changes and preserves all file attributes, such as permissions, ownerships, and tstamp
ln /etc/samba/smb.conf smb.conf # ln source-file link-name , Hard links are directory entries that point to the same inode
ln -s /etc/samba/smb.conf smb.conf # span multiple FS, source removed , file is lost
rm -rf / root/rpmbuild/BUILD/kernel-3.10.0-123.el7 # -r switch works recursively, and the -f switch overrides any safety precautions
# mkdir/rmdir -p test1/test2/test3 # recursively create / delete dir
alias cp='cp -i'

# Wildcards :  
* # Any number of characters
? # One single character
[] # A range of options.

# Find stuff:
find /usr -name named.conf ; 
locate  # locate command database is normally updated only once each day, as documented in the /etc/cron.daily/mlocate script.
/etc/cron.daily/mlocate # update lcoate database manually.

# Text Files
cat, more , less
less /usr/share/man/man1/cat.1.gz # can read text files compressed in gzip format like zcat.
tail -n 15 /etc/passwd # default n=10 to head and tail.

grep # -E option enables the use of extended regular expression syntax
.   : # Any single character
[]  : # Match any single character included within the square brackets
?   : # Match the preceding element zero or one time
+   : # Match the preceding element one or more times
*   : # Match the preceding element zero or more times.
^,$ : # Match the beginning and end of line resp.

# sed 's/Windows/Linux/' opsys > newopsys
# awk -F : '/mike/ {print $4}' /etc/passwd

* Edit Text Files at the Console
vipw    # edit /etc/passwd
vigw    # edit /etc/group
visudo  # edit /etc/sudoers
vipw -s # edit /etc/shadow
vigr -s # edit /etc/gshadow

export EDITOR=/bin/nano # If vi not preferred.
echo 'export EDITOR=/bin/nano' >> /etc/environment # change the default editor for all users
gedit # Text Files in the GUI , yum install gedit

* Local Online Documentation : # Many packages include extensive documentation in the 

/usr/share/doc dir | # whatis , man , cmd --help , cmd -h , etc
apropos nfs  # find the man pages with nfs in the description
/etc/cron.daily/man-db.cron   # updates the database of man pages in /var/cache/man directory

* The info Manuals : /usr/share/doc ; /usr/share/info , pinfo man 

* A NETWORKING PRIMER
# IP addresses were categorized into different classes, which defined the size of the network and the host part of the address.
Class A, B, C, D # classless logic now with VLSM. IP range 224.0.0.0–239.255.255.255 is used for multicast addresses.
Private reserved IP range # 10.0.0.0–10.255.255.255, 172.168.16.0–172.168.31.255, and 192.168.0.0–192.168.255.255

Linux 7 names network interfaces based on their physical location (enoX and emX for onboard network interfaces, 
and enpXsY and pXpY for PCI slots). RHEL 7 will use the traditional enumeration method of eth0, eth1, ... only as a fallback choice
eno1   # first onboard network interface
enp3s0 # interface located on PCI bus 3, slot 0 would be named 


ip -s link # obseletes ifconfig 
ip addr # Shows the link status and IP address information for all network interfaces [ifconfig]
ip addr add 192.168.122.150/24 dev eth0 # Assigns an IP address and netmask to the eth0 iface [ifconfig eth0 192.168... netmask 255..] not perm.
ip neigh   # Shows the ARP table [arp -a]
ip route   # Displays the routing table [ netstat -r , route -r ]
ss -tupna  # Shows all listening and non-listening sockets, along with the program to which they belong [ netstat -tupan]

traceroute -n <IP> # traceroute relies on UDP probe packets with an increasing TTL value in the IP header in order to find the route path.
# -I or -T option to enable ICMP or TCP probe packets, respectively.

tracepath <IP> #traceroute command options require root privileges. tracepath is not subjected to this limitation.

* Current Network Adapters with ip
ip link show # -s addn stats.
ip addr show  # OR ip a s
ip addr show eth0 

* Configure a Network Adapter with ip

ip addr add 192.168.122.150/24 dev eth0 # for perm change add to /etc/sysconfig/network-scripts .. 

* Activate and Deactivate Network Adapters
ip link set dev eth0 down
ip link set dev eth0 up 

ifdown eth0 ; ifup eth0 # activates the Ethernet network adapter named eth0, based on the ifcfg-eth0 
				 		# configuration file and the ifup-eth script in the /etc/sysconfig/network-scripts

ip addr flush dev device 		  # Removes all IP addresses from the specified interface.
ip link set dev device txqlen N   # Changes the length of the transmit queue for the specified interface.
ip link set dev device mtu N 	  # Sets the maximum transmission unit as N, in bytes.
ip link set dev device promisc on # Activates promiscuous mode. This allows the network adapter to read all packets received, not just
#  the packets addressed to the host. Can be used to analyze the network for problems or to try to decipher messages between other hosts.
ip link set dev device promisc off # Deactivates promiscuous mode.

* ip as a Diagnostic Tool

ip neigh show # ARP entries in the local database, like [arp -a]
#192.168.122.150 dev eth0 lladdr 52:a5:cb:54:52:a2 REACHABLE
#192.168.100.100 dev eth0 lladdr 00:a0:c5:e2:49:02 STALE
#192.168.122.1 dev eth0 lladdr 00:0e:2e:6d:9e:67 REACHABLE

* Routing Tables with ip route
ip route # netstat -r , route -r [ -r switch will do DNS lookup for results]

Dynamically Configure IP Addresses with dhclient
dhclient eth0 # calls a Dynamic Host Configuration Protocol (DHCP) server for an IP address and more.

Display Network Connections with ss
ss -tuna4 # show listening and nonlistening TCP and UDP sockets.
# (-a) network sockets using IPv4 (-4)
# TCP (-t) and UDP (-u) protocols in numeric (-n) format. 
# If the -p switch is specified, ss will also show the PID of the process using each socket

* NETWORK CONFIGURATION (FILES) AND TROUBLESHOOTING

systemctl status network # restart if needed. If that doesnt work investigate the /etc/sysconfig/network-scripts files

nmcli dev status # RHEL 7 uses a service known as the Network Manager to monitor and manage network settings. nmcli interacts with it.
				 # above cmd lists configured and active devices

If connection is down : nmcli device connect enoxxx ; nmcli conn down enoxxx ; nmcli conn up enoxxx

/etc/sysconfig/network # contains GATEWAY info 
/etc/sysconfig/network-scripts/ifcfg-lo # DEVICE=<name> (IPADDR), (NETMASK), network IP addr (NETWORK), broadcast addr(BROADCAST), ONBOOT=yes
/etc/sysconfig/network-scripts/ifcfg-eth0 # contains HWADDR TYPE BOOTPROTO="none"/"dhcp" NAME,UUID,ONBOOT,IPADDR0,PREFIX0,GATEWAY0,DEFROUTE,DNS1 
systemctl status NetworkManager # Network Manager includes nmcli, a command-line tool to control the status of the service

nmcli con reload    # notify Network Manager of the changes of the above config files.
nmcli con down eth0 # 
nmcli con up eth0   #

nmtui # GUI substitute of nmcli OR nm-connection-editor

* nmcli Configuration Tool # Network Manager can store different profiles, also known as connections for the same net conn.

nmcli con show
#NAME UUID TYPE DEVICE
#eth0 394f6436-5524-4154-b26e-6649b4d29027 802-3-ethernet eth0

nmcli con add con-name "eth0-work" type ethernet ifname eth0 # set up a different connection profile
nmcli con mod "eth0-work" ipv4.address "10.12.2.5/24 10.12.2.1"
nmcli con show <connection-id>  # display the current settings for a connection
nmcli con mod "eth0-work" +ipv4.dns 192.168.20.1
nmcli con up "eth0-work" # Finally, to switch to the new connection profile.
nmcli con mod "eth0-work" connection.autoconnect no # disable at boot for this conn to take effect.

EXERCISE: Configure a Network Card

1. Backup n/w config files
2. Run nmtui # Fille edit config with tab and return
3. ifdown eth0; ifup eth0  # reactivate interface
4. ip addr show ; ip route # verify config

* Network Manager Connections Editor # default graphical network management tool for RHEL 7, the Network Manager Connections Editor tool
 nm-connection-editor # fill in as required

* Configure Name Resolution # before /etc/hosts now DNS service via /etc/resolv.conf
/etc/nsswitch.conf # defines search order for various name-service databases, including hostnames

/etc/hostname # local hostname
/etc/host.conf # The resolver library also uses information in the  file. The entry in this file is simply :
multi on # tells the sys to return all IP addrs in /etc/hosts that are mapped to the same hostname, instead of returning only the first entry.

/etc/resolv.conf # search example.com , search directive appends the example.com domain name to searches for simple hostnames
				 # nameserver 192.168.122.1

dig @192.168.122.1 mheducation.com

# Not wise to edit the /etc/resolv.conf file directly. If you have configured DNS servers with another
# tool such as nmcli, the Connections Editor, or with a DNS1 directive in a device configuration file, the
# Network Manager will overwrite any changes you make when directly editing that file unless you override 
# this behavior with PEERDNS in the ifcfg file.

* Hostname Configuration Options

/etc/hostname # During the boot process, the network service looks to this file to define the value of the local hostname 
hostname <newname> # only temp
hostnamectl set-hostname <name> # Perm.


-----------------------------------------------------------
CHAPTER IV : RHCSA-LEVEL SECURITY OPTIONS
-----------------------------------------------------------

yum install firewall-config # firewall-config graphical utility //  firewall-cmd command tool

Access Control Lists : #set up a file that can be read by a limited number of other users and groups.

"." # A dot in the end of permissions specifies that the file has a SELinux security context
"+" # ACL permissions on a file
"s" # SUID , SGID , in permissions sceme -> SUID = 4, SGID = 2, and sticky bit = 1 , alpha repr is s and t, eg. u+s, g+s o+t 
"t" # sticky bit

Special File Attributes : chattr/lsattr

chattr +i /etc/fstab # protects /etc/fstab from accidental deletion, even by the root , perm is "i" - immutable
chattr -i /etc/fstab # to unset the attribute. Other attributes append only (a) , no dump (d) , extent format (e).

umask # user accounts with UIDs of 200 and above is 002. In contrast, the umask for UIDs below 200 is 022 , for
# files perms - umask bound by 666, cannot have 777 on files even if umask is 000.

*ACL: # selected users read, write, and execute permissions to selected files, discretionary access control.

tune2fs -l /dev/sda1 # to check if acl option is used.
mount # o/p /dev/sda3 on /home type ext4 (rw,acl) - verify ACL support.
mount -o remount -o acl /home # enable ACL support.

getfacl /home/examprep/TheAnswers :
# file home/examprep/TheAnswers
# owner: examprep
# group: proctors
# user::rw-
# group::r--
# other::---

setfacl -m u:michael:rwx /home/examprep/somefile # -m modify. 
setfacl -x u:michael /home/examprep/TheAnswers   # deletes the previously put acl.
setfacl -m g:teachers:r /home/examprep/TheAnswers # gives group teacher read perm to file.
setfacl -m u:michael:- /home/examprep #  Remove access to user michael
setfacl -b /home/examprep/TheAnswers  # --remove-all , removes all ACL entries; retains standard ugo/rwx permissions
setfacl -m o:rwx /home/examprep/TheAnswers # too dangerous perms.

Configure a Directory for ACLs # chmod 701 /home/examprep, The right approach is to apply the setfacl to the /home/examprep directory.

setfacl -m u:michael:x /home/examprep
setfacl -d -m u:michael:rx /home/examprep # all new files and directories in /home/examprep to inherit 
										  # an ACL that grants read and execute permissions to the user michael

* ACLs and Masks # limits the permissions available on a file for named users and groups.
setfacl -m mask:r-- /home/examprep/TheAnswers # user:michael:rwx #effective:r--

# Use ACLs to Deny a User (Exercise):
setfacl -m u:michael:- /etc/sysconfig/network-scripts/ifcfg-eth0  # te restore permissions 'setfacl -b' 
restorecon -F <file > # OR rm file and restore from bkp. [ restorecon may be needed for SELinux ].

NFS Shares and ACLs - nfs4_getfacl # command can display the ACLs associated with files on a shared directory.

* Basic Firewall Control # The Linux kernel comes with a powerful framework, the Netfilter system which enables other kernel modules
# to offer functionalities such as packet filtering, network address translation (NAT), and load balancing : 

iptables ip6tables # Netfilter
firewall-cmd       # CLI , forward traffic, firewalld is “zone-based,”
firewall-config    # GUI


/etc/services # Different services use certain ports and protocols by default.

iptables # "based on chains" : specifies the conditions a packet must meet to match the rule, and it specifies the action if the packet matches


iptables  -t  tabletype           <action_direction>                         <packet_pattern>                             -j <what_to_do>
          	  # filter [default]  # -A (--append) rule INPUT/OUTPUT/FORWARD  # -s ip_address [for src] -p TCP/UDP -d port DROP (no msg)
          	  # nat [NAT]		  # -D (--delete) rule INPUT/OUTPUT/FORWARD  # -d ip_address [for dest]	  or ICMP		  REJECT(err msg)
          						  # -L (--list)																		      ALLOW (-A act_dir)
          						  # -F (--flush)

iptables -L # return chain rules in at least three different categories: INPUT, FORWARD, and OUTPUT /etc/sysconfig/iptables
systemctl firewalld status # RHEL 7 

systemctl stop iptables    # run only 1 of the service at a time.
systemctl disable iptables
systemctl enable firewalld
systemctl start firewalld 

-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT # ESTABLISHED option continues to accept incoming packets related to inbound network
-A INPUT -p icmp -j ACCEPT #  allow ping requests
-A INPUT -i lo -j ACCEPT   # adds (-A) a rule to an INPUT chain, associated with the network interface (-i)
-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT # match (-m) for a NEW connection state (--state NEW), for matching TCP pkt.

-A INPUT -j REJECT --reject-with icmp-host-prohibited # reject all other packets, with an icmp-host-prohibited msg sent to the originating sys.
-A FORWARD -j REJECT --reject-with icmp-host-prohibited # reject all other packets, with an icmp-host-prohibited msg sent to the orig sys.

* firewalld Service # In zone-based firewalling, networks and interfaces are grouped into zones,
# with each zone configured with a different level of trust.eg block, dmz, public (defauly) home, trusted, etc

firewall-config # GUI firewall-config Tool | GNOME :-=> Applications | Sundry | Firewall | edit config in Runtime or Permanent mode

firewall-cmd --get-default-zone
firewall-cmd --set-default-zone=internal
firewall-cmd --list-all 

firewall-cmd --zone=<zonename> --add-service=http # if no zone specified , default is used.
firewall-cmd --zone=<zonename> --change-interface=enoXYZ # change zone interface.
firewall-cmd --permenant --new-zone=<zonename> # create a custom zone , needs firewall-cmd --reload to take effect.

# Port forwadding:
firewall-cmd --permenant --add-masquerade
firewall-cmd --permenamt --add-forward-port=port=5555:proto=tcp:toport=80  # firewall-cmd --help | grep forward | --add-port first

firewall-cmd --permenant # make change persistent
firewall-cmd --reload 

** Securing SSH with Key-Based Authentication # private keys perms : 600 | public keys perms : 644 

ssh-agent # program to hold private keys used for DSA, RSA authentication.
ssh-add   # Adds private key identities to the authentication agent.

ssh-keygen -b 8192 -t <dsa/rsa/ecdsa> , ssh-copy-id -i .ssh/id_rsa.pub michael@tester1.example.com , # to remote ~/.ssh/authorized_keys

** A Security-Enhanced Linux Primer :: # model is based on subjects (process or app), objects (file,device,socket), 
#and actions (action done by the subject to the object)

ls -Z

There are three available modes for SELinux: 
# 2 policies associated with enforcing.
1. enforcing  -> targeted #(default) , fine grained control.
		      -> MLS # /etc/selinux/targeted/setrans.conf file, supports layers of security between levels c0 and c3 (c1023), Multi Level sec
2. permissive # SELinux rules that are violated are logged, but the violation does not stop any action.
3. disabled   # disabled.

/etc/sysconfig/selinux # [ linked to /etc/selinux/config ] change the default SELinux mode, change the SELINUX param in this file + REBOOT

getenforce  # returns enforcing, permissive, or disabled.
sestatus    # more detailed policy and mode of operation.

setenforce permissive  # This changes the /sys/fs/selinux/enforce boolean , provided SElinux is enforcing.
setenforce enforcing   #  -do- for perm. change /etc/sysconfig/selinux

Configure Regular Users for SELinux

semanage login -l # review the status of current SELinux users
# o/p:
# Login Name  SELinux User  MLS/MCS Range  Service
# __default__ unconfined_u  s0-s0:c0.c1023 *        # regular “default” users have the same SELinux user context of the root admin user
# root 		  unconfined_u  s0-s0:c0.c1023 *
# system_u 	  system_u 		s0-s0:c0.c1023 *

id -Z # unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023

A label is made up of several context strings, separated by a column:
# a user context (which ends with a _u), 
# a role context (which ends with _r),
# a type context (which ends with _t),

semanage login -a -s user_u michael  # adds (-a) regular user michael, specifying (-s) the user_u context for confinement.(user_u cannot su,sudo)
semanage -d michael # reverse the above.

# Available user contexts
guest_u      # No GUI, no networking, no access to the su or sudo command, no file execution in /home or /tmp
xguest_u     # GUI, networking only via the Firefox web browser, no file execution in /home or /tmp
user_u       # GUI and networking available
staff_u      # GUI, networking, and the sudo command available
sysadm_u     # GUI, networking, and the sudo and su commands available
unconfined_u # Full system access

semanage login -m -S targeted -s "user_u" -r s0 __default__ # modifies (-m) the targeted policy store (-S), 
															# with SELinux user (-s) user_u, with the MLS s0 range (-r) for the default user.
semanage login -m -S targeted -s "unconfined_u" -r s0-s0:c0.c1023 __default__ # reverse above.

* Manage SELinux Boolean Settings # Once set, the booleans can be retrieved from the /sys/fs/selinux/booleans directory

getsbool # eg. getsbool user_exec_content , allows users to execute scripts either in their homedir or /tmp based on value 0 or 1
setsbool # eg. setsebool user_exec_content off  (or =0 for off)

getsebool -a 			# full list of available booleans
semanage boolean -l    

List and Identify SELinux File Contexts: ls -Z # o/p -rw-------. root root system_u:object_r:admin_home_t:s0 anaconda-ks.cfg
#            		                         user  usually system_u or unconfined_u :role   :type (changes mostly)       :MLS level

ls -Z /var/ftp/
#drwxr-xr-x. root root system_u:object_r:public_content_t pub
ls -Zd /ftp # drwxr-xr-x. root root unconfined_u:object_r:root_t /ftp

chcon -R -u system_u -t public_content_t /ftp # change the context
chcon -R -u system_u -t public_content_rw_t /ftp # support uploads to your FTP server

chcon -R --reference /var/ftp /ftp # uses user, role, and context from the /var/ftp directory and applies the changes recursively.

# CHCON : what happens if a filesystem gets relabeled? The changes made with chcon won’t survive a filesystem relabeling because
# all file contexts will be reset to the default values defined in the SELinux policy. Using restorecon is the preferred way to change file 
# contexts because it sets the contexts to the values configured in the SELinux policy. Modify contexts in the SELinux policy with semanage
# fcontext and use restorecon to change file contexts.

Restore SELinux File Contexts

/etc/selinux/targeted/contexts/files/file_contexts # Default contexts are conf. here. eg. "/ftp(/.*)? all files system_u:object_r:default_t:s0"

restorecon -F /ftp # restores those settings based on the file_contexts configuration file.
ls -Zd /ftp   # drwxr-xr-x. root root system_u:object_r:default_t ftp

semanage fcontext -l # list all default file contexts rules in file_contexts.
semanage fcontext -a -t public_content_t '/ftp(/.*)?' # assigns a default type context of public_content_t to the /ftp dir.

restorecon -RF /ftp # Once you have defined a new default policy context for a filesystem path (above cmd) , you can run 
					# the restorecon  command to set the contexts to the corresponding default policy values.

* Identify SELinux Process Contexts
ps -eZ  # command, which lists every (-e) process SELinux context (-Z)

* Diagnose and Address SELinux Policy Violations # SELinux Audits

/var/log/audit/audit.log  # SELinux Audits
ausearch -m avc -c sudo # lists all SELinux events associated with the use sudo command.
sealert -a /var/log/audit/audit.log

-SELinux Label and Context Issues # sudo related error , grep su audit.log | audit2allow -M mypol
-SELinux Boolean Issues  #  After deactivating the user_exec_content boolean unable to run  script  grep su audit.log | audit2allow -M mypol

* The GUI SELinux Administration Tool
system-config-selinux # SELinux Administration tool.


The SELinux Troubleshoot Browser # To start the browser from the GNOME desktop,
 								 # click Applications | Sundry | SELinux Troubleshooter or run sealert -b from a GUI-based command line


------------------------------
CHAPTER V : BOOT PROCESS
------------------------------

# After POST the BIOS/UEFI points to a specific media device. Assuming it’s a local hard drive, the GUID Partition Table (GPT)
# or Master Boot Record (MBR) of that device points to the GRUB 2 bootloader.
# GRUB 2 and the associated commands point to and initialize the Linux kernel, which then starts systemd, the first Linux process
# which takes it to the systemd target.

The BIOS and the UEFI # performs a series of diagnostics to detect and connect the CPU and key controllers called POST, 
# also used to change boot order from its startup menu.

Access to Linux Bootloaders

# GRUB 2, and the first part of it (known as stage 1) is installed in the MBR or GUID table of the default drive. 
# Normally, the BIOS should automatically start the bootloader, with a message similar to
# Red Hat Enterprise Linux Server, with Linux 3.10.0-123.el7.x86_64 ..highlighed will boot in n secs...

# some older BIOSes could not find your bootloader unless it was located within the first 1024 cylinders of the hard disk 
# hence /boot is a separate primary partition. MBR partitioning scheme supports a maximum size of 2TB per disk. GPT needs UEFI

Boot into Different Targets from GRUB: # emergency target, which runs a rescue shell. exit for normal boot.

press e append line stated linux16 at end with systemd.unit=emergency.target (ctrl+x)  # name.target like graphical.target
											   systemd.unit=multi-user.target
											   systemd.unit=rescue.target
											   init=/sysroot/bin/sh          # Starts a shell and mounts the root fs in RO, no passwd.
											   rd.break # same as above


systemctl reboot | systemctl poweroff | systemctl reboot | systemctl halt # Linked to normal commands.

systemctl get-default # ls -l /etc/systemd/system/default.target linked to /usr/lib/systemd/system

# changing root passwd , e at GRUB
rd.break 
mount -o remount,rw /sysroot
chroot /sysroot
passwd # change pw
touch /.autorelabel # exit exit


* Modify the System Bootloader # /etc/grub2.cfg linked to /boot/grub2/grub.cfg or or /boot/efi/EFI/redhat/grub.cfg

grub2-mkconfig  # tool to interact with grub, based on /etc/default/grub and /etc/grub.d/
grub2-mkconfig -o /boot/grub2/grub.cfg # Once /etc/default/grub is modified, generate the new GRUB configuration file with this cmd.

/boot/grub2/grubenv # file contains name of default saved kernel.
grub2-set-default 1 # sets the second menu entry in /etc/grub2.cfg as the default kernel , [count from 0]


* How to Update GRUB | CLI 

grub2-install # if previously installed a different bootloader to the MBR like BOOTMGR or NTLDR use this cmd to install grub2

grub> # An error in grub.cfg can result in an unbootable system, to access grub press the c key when the menu is displayed. use help, tab, etc

grub> ls # o/p (proc) (hd0) (hd0,msdos1) (hd0,msdos2) i.e (disk,partition) format 
         # ls finds all detected hard drives on a standard PC from the BIOS/UEFI menu

grub>ls (hd0,msdos1)/grub2/grub.cfg 
grub> search.file /grub2/grub.cfg  # hd0,msdos1 result
grub> cat (hd0,msdos2)/etc/fstab
grub> insmod lvm  # if “error: unknown filesystem” message|then grub> ls (proc) (hd0) (hd0,msdos2) (hd0,msdos1) (lvm/rhel-root) (lvm/rhel-swap)

grub> cat (lvm/rhel-root)/etc/fstab

# EXERCISE
grub> insmod lvm
grub> ls
grub> cat (lvm/rhel-root)/etc/fstab
grub> set root=(lvm/rhel-root)
linux (hd0,msdos1)/vmlinuz-3.10.0-123.el7.x86_64 root=/dev/mapper/rhel-root # load kernel
initrd (hd0,msdos1)/initramfs-3.10.0-123.el7.x86_64.img
boot

Reinstall GRUB 2 # rpm -qc grub2-tools  | DO # rm -f /etc/default/grub | # rm -f /etc/grub.d/*

yum reinstall grub2-tools
grub2-mkconfig -o /boot/grub2/grub.cfg


* An Option for Booting from GRUB 2: Rescue Mode # if booting directly from the grub> prompt described earlier does not work.
# Select Troubleshooting -> Rescue a Red Hat Enterprise Linux system |  mounts all detected volumes as subdirs of the /mnt/sysimage directory.
chroot /mnt/sysimage 

* Between GRUB 2 and Login # loading of Linux depends on a temporary filesystem, known as the initial RAM disk.
# Kernels and the Initial RAM Disk - 
Kernels and the Initial RAM Disk :
# Linux loads that temporary filesystem into the RAM. Linux then loads hardware drivers and starts the first process, systemd.
# Next, systemd activates all the system units for the initrd.target and mounts the root filesystem under /sysroot
# Finally, systemd restarts itself in the new root directory, dmesg for details

journalctl #  log information in the systemd journal

The First Process, Targets, and Units # init linked to systemd | Units are the basic building blocks of systemd. 
systemctl list-units --type=service --all  # The most common are service units a set of which form a target unit, list units.
systemctl list-units --type=target --all   # used to group together other system units and to transition the system into a different state.
										     # multi-user.target graphical.target emergency.target rescue.target

ls -l /usr/lib/systemd/system/runlevel?.target # linked to runlevel<no#>
ls -l /etc/systemd/system # Although the default target is defined in /etc/systemd/system/default.target

0.    poweroff.target    # Halt the system
1.    rescue.target      # Single-user mode for maintenance and repair
2.    multi-user.target  # Multiuser, without NFS
3.    multi-user.target  # Full multiuser mode
4     multi-user.target  # Not used in RHEL 6
5.    graphical.target   # X11 GUI with networking
6.    reboot.taget       # Reboot the system

systemctl list-dependencies graphical.target  

systemctl get-default 
systemctl set-default multi-user.target # rm '/etc/systemd/system/default.target' ; 
										# ln -s '/usr/lib/systemd/system/multi-user.target' '/etc/systemd/system/default.target'

Switch Between Targets

systemctl get-default  # o/p graphical.target
systemctl isolate multi-user.target  # move to a different target
systemctl isolate poweroff.target

* systemd Replaces Upstart and SysVinit # parallelizes the initialization of services.

systemd-analyze time # Startup finished in 506ms (kernel) + 1.144s (initrd) + 6.441s (userspace) = 8.092s.
					 # time required to initialize the kernel + time to load the initial RAM disk (initrd) + activate systemd units (userspace).
systemctl-analyze blame # detailed account of the time required to activate each systemd unit

* Logging # journalctl temp stored in /run/log/journal directory in RAM for permenant store :-

mkdir /var/log/journal
chgrp systemd-journal /var/log/journal
chmod 2775 /var/log/journal
systemctl restart systemd-journald.service

journalctl -b 0 # log messages since the last boot
journalctl -b 1 # log messages since the last to last to last boot.
journalctl -p warning # -p log-level

* cgroups # group processes together and control or limit their resource usage.

systemd-cgls # displays the cgroup hierarchy in a tree format, systemd labels processes associated with a service using cgroups

systemctl list-dependencies   # Dependencies
systemctl list-dependencies rsyslog.service 

/etc/systemd/system && /usr/lib/systemd/system  # configuration files used by systemd

The systemd Unit Types

Target     A group of units. It is used as a synchronization point at startup to define a set of units to be activated.
Service    A service, such as a daemon like the Apache web server.
Socket     An IPC or network socket, used to activate a service when traffic is received on a listening socket 
		   #(similar to the activation of services on demand performed by the xinetd daemon).
Device     A device unit, such as a drive or partition.
Mount      A filesystem mount point controlled by systemd.
Automount  A filesystem automount point controlled by systemd.
Swap       A swap partition to be activated by systemd.
Path       A path monitored by systemd, used to activate a service when the path changes.
Timer      A timer controlled by systemd, used to activate a service when the timer elapses.
Snapshot   Used to create a snapshot of the systemd run-time state.
Slice      A group of system resources (such as CPU, memory, and so on) that can be assigned to a unit via the cgroup interface.
Scope      A unit for organizing and managing resource utilization of a set of system processes.


systemctl list-units [ --all ] #  gives a run-time snapshot of the state of each unit
systemctl list-unit-files # shows whether a unit is enabled or disabled at startup

* Virtual Terminals and Login Screens  # 6 standard command-line virtual terminals in RHEL

# In RHEL 6, virtual terminals were configured in files in /etc/sysconfig/init and the /etc/init directory. 
logind.conf file in the /etc/systemd  # Now that systemd has replaced Upstart, they are defined in this directory.


* Control by Target # Linux service management is customized by target.
- Functionality by Target

systemctl get-default  # graphical.target

cat /etc/systemd/system/default.target

#[Unit]
#Description=Graphical Interface
#Documentation=man:systemd.special(7)
#Requires=multi-user.target
#After=multi-user.Target 					# means a target can be a superset of another target.
#Conflicts=rescue.target
#Wants=display-manager.service
#AllowIsolate=yes

ls /etc/systemd/system/graphical.target.wants
accounts-daemon.service rtkit-daemon.service

* The Innards of systemd Units

/usr/lib/systemd/system/<service-name>.service has a "Needed" and "Wanted By" section.

Service Configuration:

systemctl list-unit-files --type=service
systemctl list-unit-files | grep postfix.service # name od src and enabled o/p
systemctl is-enabled postfix.service # o/p enabled

systemctl mask postfix.service # in addition to enable or disable, mask will disable permenantly.
ln -s '/dev/null' '/etc/systemd/system/postfix.service'

* Time Synchronization # two NTP daemons: ntpd and chronyd.

/etc/localtime # time zone configured in this file. eg this points to /usr/share/zoneinfo/America/Los_Angeles

timedatectl list-timezones
timedatectl set-timezone America/Los_Angeles

Sync the Time with chronyd : /etc/chrony.conf

chronyc sources -v # information about the current time sources.

Sync the Time with ntpd:
# systemctl stop chronyd.service
# systemctl disable chronyd.service

yum install ntp

systemctl start ntpd.service
systemctl enable ntpd.service

---------------------------------------------
CHAPTER VI : LINUX FILESYSTEM ADMINISTRATION
---------------------------------------------

Storage Management and Partitions : fdisk, gdisk, and parted, # check with fdisk -l and df , findmnt , mount  
mount # o/p /dev/mapper/rhel_server1-home on /home type xfs (rw,relatime,seclabel,attr2,inode64,noquota)

# fdisk works with partitions created using the traditional Master Boot Record (MBR) partitioning scheme.
# On newer systems that run UEFI firmware rather than a traditional BIOS, you may see a different partitioning standard: the GUID PART Table.
# The fdisk support of GPT is considered experimental. The preferred tools to manage GPT partitions are gdisk and parted.

fdisk /dev/vda #  type m to list basic fdisk commands on start , q to quit. n -new partition , q - new GPT partition (experimental)
#create a new (n) partition. Generally, partitions are either primary (p) or logical (l) or extended partition (e)

MBR scheme  # upto 4 primary partitions, or 3 + 12 logical partitions

fdisk /dev/vdb
#Select (default p): p
#Partition number (1-4, default 1): 1
#First sector (2048-2097151, default 2048): return
#Last sector, +sectors or +size{K,M,G} (2048-2097151, default 2097151): +500M
#Partition 1 of type
#Command (m for help): a
#Selected partition 1
#Command (m for help): p
#Disk /dev/vdb: 1073 MB, 1073741824
w write

partprobe /dev/vdb # the kernel will read the new partition table and use the newly created partition.

* Using fdisk: Many Partition Types # t command to change the partition system identifier.

Command (m for help): t # To select partition type like Linux, logical volumes, RAID arrays, or even swap space
Selected partition 1
Hex code (type L to list all codes): L # eg 5,82,83,85,88,8e,fd  

* Delete a Partition

fdisk /dev/vdb

Command (m for help): p
Command (m for help): d
Selected partition 1
Partition 1 is deleted
Command (m for help): w # if the partition is recreated using the same layout (same start/end sectors) data will still be there.

* Create a Swap Partition

fdisk /dev/vdb 
Command (m for help): n
#Command action
#e extended
#p primary partition (1-4)
Select (default p): p
Partition number (1-4, default 1): 1
#First sector (2048-2097151, default 2048): 2048
#Last sector, +sectors or +size{K,M,G} (2048-2097151, default 2097151): +900M
#Partition 1 of type Linux and of size 900 MiB is set
Command (m for help): p
#Disk /dev/vdb: 1073 MB, 1073741824 bytes, 2097152 sectors
...
#Device Boot Start End Blocks Id System
#/dev/vdb1 2048 1845247 921600 83 Linux
Command (m for help): t
#Selected partition 1
Hex code (type L to list all codes): 82
#Changed system type of partition 'Linux' to 'Linux swap / Solaris'
Command (m for help): w

* GDISK # fdisk has g option for GPT partitions.

# MBR partitioning scheme supports a maximum of 15 partitions for data (3 primary and 12 logical), 32-bit logical addr, so disk drives up to 2TB.
# GPT partitioning scheme can hold up to 128 partitions 

gdisk /dev/vdb
...
#***************************************************************
#Found invalid GPT and valid MBR; converting MBR to GPT format.
#THIS OPERATION IS POTENTIALLY DESTRUCTIVE! Exit by typing 'q' if
#you don't want to convert your MBR partitions to GPT format!
#***************************************************************

# Command (? for help): ?

gdisk /dev/vdc

#Creating new GPT entries
Command (? for help): n
Partition number (1-128, default 1): 1
First sector (34-2097118, default = 2048) or {+-}size{KMGTP}: 2048
Last sector (2048-2097118, default = 2097118) or {+-}size{KMGTP}: +500M
#Current type is 'Linux filesystem'
#Hex code or GUID (L to show codes, Enter = 8300):
#Changed type of partition to 'Linux filesystem'
Command (? for help): w


* PARTED  # GUI counterparts are  : GParted and QtParted

(parted) help 
(parted) print  # list the current partition table
mkpart          # make a new partition , (parted) help mkpart # gives details.
mkpartfs        # make and format the filesystem 
 
Using parted: on a new HDD with No Partitions # Error: /dev/vdb: unrecognised disk label

(parted) mklabel
New disk label type? msdos # for MBR else gpt

(parted) mkpart
Partition type? primary/extended? primary
File system type? [ext2]? xfs
Start? 1MB
End? 500MB

(parted) print
#Model: Virtio Block Device (virtblk)
#Disk /dev/vdb: 1074MB
..snip 
#Number Start 	End 	Size   Type File system Flags
#1 		1049kB  500MB 	499MB  primary

mkfs.xfs /dev/vdb1

(parted) rm 10 # delete partition /dev/vdb10

(parted) mkpart # Create a Swap Partition
Partition type? primary/extended? primary
File system type? [ext2]? linux-swap
Start? 501MB
End? 1000MB

mkswap /dev/vdb2
swapon /dev/vdb2

* Set Up a Different Partition Type

parted /dev/vdb

(parted) set
Partition number? 1
Flag to Invert? lvm     # similar steps to configure a partition or a component of a RAID array , substitute raid for lvm
New state? [on]/off on
print 
# Number Start End Size Type File system Flags
# 1 1049kB 500MB 499MB primary xfs lvm
# 2 501MB 1000MB 499MB primary linux-swap(v1)

parted /dev/vdb print #like  fdisk -l /dev/sdb

* Graphical Options
gnome-disks #Disk Utility, available from the gnome-disk-utility package. Once appropriate packages are installed, run this cmd.

* Filesystem Formats
1. Standard formatting |  2. Journaling  # While this is an oversimplification FS formats can be classified into two broad categories.

Standard Formatting Filesystems # ext3 and ext4 are journaling filesystems which are resilient to failure. 
# Some eg. of std FS (non journaling) : tmpfs, devpts, proc & sys, ISO 9660, MS-DOS/VFAT, swap ext, ext2

Journaling Filesystems # faster for Linux to check, if a crash occurs, a journaling filesystem has a log called journal. XFS default for RHEL7.
					   # Feature includes B-tree indexing and dynamic allocation inodes. Possible FS size in theory is 8 exabytes (EB)

Filesystem Format Commands # mkfs.ext3, mkfs.ext4, and mkfs.xfs.

mkfs -t xfs /dev/sdb5  # or mkfs.xfs /dev/sdb5 | formats a partition after creating it 
					   # (including setting partition ID type) with fdisk or parted. 

* Swap Volumes

cat /proc/swaps # swap space currently configured. conf. with mkswap && swapon commands.

umount /var; fsck -t xfs /dev/sda7 ; mount /var # Filesystem Check cmd, or fsck.xfs, fsck.ext4-3-2 and e2fsck are same command. 

# EXERCISE Format, Check, and Mount Different Filesystems

parted /dev/vdb print OR fdisk -l /dev/vdc 
mkfs.ext2 /dev/vdb1
dumpe2fs -h /dev/vdb1 | grep features
fsck.ext2 /dev/vdb1
mount /dev/vdb1 /mnt # mount to check details eg. /dev/vdb1 on /mnt type ext2 (rw,relatime,seclabel)

* Basic Linux Filesystems and Directories # The Filesystem Hierarchy Standard (FHS) is the official way to organize files in *nix dirs.
* Logical Volume Management (LVM) # creates an abstraction layer between physical devices, such as disks and partitions, and volumes.

Physical volume (PV) # A PV is a partition or a disk drive initialized to be used by LVM.
Physical extent (PE) # A PE is a small uniform segment of disk space. PVs are split into PEs.
Volume group (VG)    # A VG is a storage pool, made of one or more PVs.
Logical extent (LE)  # Every PE is associated with an LE, and these PEs can be combined into a logical volume.
Logical volume (LV)  # An LV is a part of a VG and is made of LEs. An LV can be formatted with a fs and then mounted on any dir.

pvcreate /dev/sda1 # set up partitions to match the Linux LVM identifier with fdisk or parted, then run pvcreate.
pvcreate /dev/sda1 /dev/sda2 /dev/sdb1 /dev/sdb2

vgcreate volumegroup /dev/sda1 /dev/sda2 # Create a Volume Group vgcreate <vgname> <PE-name1..> <PE-name2..> 
vgextend volumegroup /dev/sdb1 /dev/sdb2 # extend VG

lvcreate -l number_of_PEs volumegroup -n logvol # creates a device named /dev/volumegroup/logvol
												# vgdisplay -s command to display the size of the PEs

lvcreate -L 200M volumegroup -n flex # creates an LV named flex of 200MB

* Commands to control and configure LVM

pvchange / vgchange / lcvhange  # Changes attributes of a PV: the pvchange -x n /dev/sda10 
pvck / vgck    						 # Checks the consistency
pvdisplay / vgdisplay / lvdisplay	# Displays currently configured PVs
pvremove  / lvremove / vgremove		# Moves PEs in a VG from the specified PV to free locations
pvs / lvs / vgs   					   # Lists configured PVs and the associated VGs
pvscan / lvscan / vgscan   # Scans disks for physical volumes
                      
vgcfgbackup vgcfgrestore vgconvert  vgexport vgimport  vgextend vgmerge vgmknodes vgreduce  vgrename vgsplit
lvchange lvconvert  lvextend lvreduce  lvrename lvresize

lvm, lvmconf, lvmdiskscan, and lvmdump # Other lvm* commands are obsolete
lvmconf # modify the default settings in /etc/lvm/lvm.conf

* Remove a Logical Volume

umount /dev/vg_01/lv_01
lvremove /dev/vg_01/lv_01 # now have the LEs from this LV free

* Resize Logical Volumes # add the PEs to the VG associated with a /home directory mounted on an LV

vgextend vg_00 /dev/sdd1
vgdisplay vg_00
lvextend -L 2000M /dev/vg_00/lv_00 #  EXTEND TO , for extend by use +2G
xfs_growfs /dev/vg_00/lv_00 # resize2fs for ext2-3-4 type FS


* Filesystem Management #  /etc/fstab|/etc/mtab in RHEL 7 the default is to use UUIDs to mount non-LVM filesystems
/etc/fstab # Device(dev or UUID) 	 "mount Point" 		Filesystem Format  Mount Options.  	Dump Value 	Filesystem Check Order (1 for /, othes2)

* UUID, a unique 128-bit number
blkid /dev/rhel_server1/root  # /dev/rhel_server1/root: UUID="2142e97a-dbec-495c-b7d9-1369270089ff" TYPE="xfs"
xfs_admin -u /dev/rhel_server1/root # --do--
xfs_admin -u /dev/vda1 # OR dumpe2fs /dev/mapper/rhel_server1-test | grep UUID


* mount  # some egs. below

mount -a # mounts all in fstab
mount -o remount,ro /boot 
mount -o remount,acl /dev/vda5 /home 
mount -o loop rhel-server-7.0-x86_64-dvd.iso /mnt
mount OPTIONS  -o : # async atime auto defaults dev exec noatime noauto nodev noexec nosuid nouser remount ro rw suid sync user 

* Virtual Filesystems # tmpfs tmpfs proc cgroups sysfs 

* Removable Media and /etc/fstab  #  process is based on configuration files in the /usr/lib/udev/rules.d dir. 
								  # mount -t iso9660 /dev/sr0 /mnt manual option.


* Networked Filesystems # NFS and Samba 
mount -t nfs server1.example.com:/pub /share # mount option for NFS looks like - : server1:/pub  /share  nfs rsize=65536,wsize=65536,hard,udp 0 0
SMB share looks like : # //server1/pub  /share  cifs rw,username=user,password=pass, 0 0 | /etc/secret username/password needed.

* The Automounter # The automount daemon, also known as the automounter or autofs, automatically mounts a specific filesystem as needed.
# Relevant configuration files are auto.master, auto.misc, auto.net, and auto.smb, all in the /etc directory. 
# Keep the /misc and /net directories free if using autofs

/etc/sysconfig/autofs # Default automounter settings TIMEOUT=300 unmounted if nothing happens on that mount | BROWSE_MODE="no/yes" search mounts

1. /etc/auto.master
# /misc /etc/auto.misc				# refers to the /etc/auto.misc file as the configuration file for the /misc directory.
# /net  -hosts						# specify the host to automount a network directory as specified in /etc/auto.net
# +dir:/etc/auto.master.d
# +auto.master

# /smb  /etc/auto.smb 				# for shared Samba or CIFS
# /home /etc/auto.home 				# configure user home directories on remote servers mounted on demand. /shared /etc/auto.home

2. /etc/auto.misc                   						# automount directives
#cd    -fstype=iso9660,ro,nosuid,nodev   :/dev/cdrom  		# ls /misc/cd to access cdrom   [ remove comment to use]       
#linux   -ro,soft,intr      ftp.example.org:/pub/linux      # set up a /misc/linux mount point from a shared NFS directory, /pub/linux
#boot    -fstype=ext2      :/dev/hda1						# automount the filesystem in /misc/boot.
#removable   -fstype=ext2       :/dev/hdd					# access a removable hard drives via /misc/removable


3. /etc/auto.net 

# /etc/auto.net 192.168.122.1 -fstype=nfs,hard,intr,nodev,nosuid \
# /srv/ftp 192.168.122.1:/srv/ftp                        
ls /net/192.168.122.1/srv/ftp 								# tells that the /srv/ftp directory on the 192.168.122.1 system is shared via NFS.

4. /etc/auto.smb              # shared Samba or CIFS directory, only work with directories shared without a username or a password.

# /etc/auto.smb server1.example.com

* Activate the Automounter
systemctl stop autofs ; systemctl start autofs ; systemctl restart autofs ; systemctl reload autofs

# Exercise : Configure the Automounter
systemctl start autofs
Review the /etc/auto.master # defaults are sufficient to activate the configuration options in /etc/auto.misc and /etc/auto.net.
/etc/auto.misc # should have this ->   cd    -fstype=iso9660,ro,nosuid,nodev   :/dev/cdrom
systemctl reload autofs
ls /misc/cd

LUKS: Create an encrypted file system:

create a disk with fdisk
cryptsetup -v -y luksFormat /dev/sdb2 # enter 8+ char passphrase
cryptsetup luksOpen /dev/sdb2 imp_drive # ls /dev/mapper/imp_drive  -> ../dm-0
mkfs.xfs /dev/mapper/imp_drive  # and then mount mount 
cryptsetup -v /dev/mapper/imp_drive status # status ADD to /etc/crypttab : imp_drive /dev/mapper/imp_drive none 

---------------------------------------------
CHAPTER VII : PACKAGE MANAGEMENT
---------------------------------------------

penguin-3.4.5-26.el7.x86_64.rpm # is version 3.4.5, release 26.el7 , x86_64 CPU arch cat /proc/cpuinfo uname -p/i

/var/lib/rpm # RPM database tracks the version, location and MD5 checksum of every file in each RPM.
rpm -V <package> # determine whether any file from that RPM package has changed.

/etc/someconfig.conf.rpmnew # During pkg upgrade RPM will preserve the original configuration file.
/etc/someconfig.conf.rpmsave # Alternatively, the RPM creator can build the RPM in such a way that it will back up
							 # the original /etc/someconfig.conf file.

* Repo # include groups of packages with different functions

Red Hat Enterprise Linux Server # Main repo, includes both the packages associated with the original installation + updates.
RHEL Server Optional			# large group of open-source packages
RHEL Server Supplementary		# Packages released under licenses other than open source, such as the IBM Java
RHEL Extras						# Docker , container, etc
RHN Tools						# Client tools to subscribe to the Red Hat Network via a Satellite server.


repodata/ 						# Each repository includes a database of packages in this subdirectory.
/etc/yum/ pluginconf.d 	# access to the RH repos is enabled in the product-id.conf and subscription-manager.conf files.

* Install an RPM Package

rpm -i policycoreutils-gui-2.2.5-11.el7.x86_64.rpm # error: Failed dependencies: -nodeps : leads to other problems. 

#-i : install |  -v : verbose | -h : hash | -e : erase | --force : to downgrade eg. # rpm -ivh packagename-version.arch.rpm
#-U  : upgrade or install
#-F  : upgrade only

yumdownloader policycoreutils-gui # download that package directly from the Red Hat Portal.

* Install RPMs from Remote Systems

rpm -ivh ftp://ftp.rpmdownloads.com/pub/foo.rpm # rpm logs on to the FTP server anonymously and downloads the file,
ftp://username:password@hostname:port/path/to/remote/package.rpm # no wild card supported | port if ftp on non std port.

* RPM Installation Security

# The key is GNU Privacy Guard (GPG), which is the open-source implementation of Pretty Good Privacy (PGP). 
# If an RPM file is signed using a private GPG key, the integrity of the package can be verified with the
# corresponding public GPG key. A valid signature also ensures that the package has 
# been signed by an authorized party and does not come from a malicious hacker.

/etc/pki/rpm-gpg # GPG keys are stored in the 
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release # To use the key to verify packages, it has to be imported.

* Special RPM Procedures with the Kernel

rpm -ivh newkernel  # DO NOT "rpm -U newkernel" | rpm can be found in /boot i.e. config-*|grub2/|initramfs-*|vmlinuz-*, etc
yum install kernel  # safe to install a new kernel by running yum update kernel. In fact, by default,
					# yum is configured to always install a kernel package and leave any old kernel in place.


* More RPM Commands

rpm -q systemd 			       # or --query | Package Queries
rpm -qa 	   			       # Lists all installed packages.
rpm -qf /path/to/file          # Identifies the package associated with /path/to/file.
rpm -qc packagename            # Lists only configuration files from packagename.
rpm -qd packagename            # Lists only documentation files from packagename.
rpm -qi packagename 	       # Displays basic information for packagename.
rpm -ql packagename            # Lists all files from packagename.
rpm -qR packagename.           # Notes all dependencies; you can’t install packagename without them.
rpm -q --changelog packagename # Displays change information for packagename.

rpm -qlp epel-release-7-5.noarch.rpm # -p : query an RPM package file rather than the local RPM database

rpm --checksig pkgname 		  # or -K  query package Signature. o/p pkg-1.2.3-4.noarch.rpm: rsa sha1 (md5) pgp md5 OK

File Verifcation # Verification of an installed package compares info about that package with info from the RPM dbase.

rpm --verify –a 			  # Verify all files, rpm -Va 
rpm --verify -p package.rpm   # Verify all files within a package against a downloaded RPM
rpm --verify --file /bin/ls   # Verify a file associated with a particular package 
							  # Error code : 5-md5,S-size,L-link,T-mod time,D-dev,U-user,G-group,M-mode

* Dependencies and the yum

rpmbuild -ba kernel.spec # An Example of Dependency Hell, lot of failed deps. try to mount /dev/cdrom and rpm -ivh gcc- tab..

Basic yum Configuration # /etc/yum.conf ; /etc/yum and /etc/yum .repos.d directories.
yum-config-manager 	 	# list of yum configuration directives and their current values

* yum.conf

[main]     # all directives that follow apply globally to yum.
cachedir   # where caches of packages, package lists, and related databases are to be downloaded 
keepcache  # boolean, whether yum actually stores downloaded headers and packages in the dirs specified by cachedir.
debuglevel/errorlevel/logfile # 0-10 
exactarch  # arch match CPU
gpgcheck   # GPG sign check
obsoletes  # yum update removes obsolete pkgs.
plugins    # provides a necessary link to Python-based RHN plugins      
installonly_limit=3 # how many of the packages listed (usually the kernel) can be installed 
metadata_expire # to ensure header data is upto date.

# PUT YOUR REPOS HERE OR IN separate files named file.repo  	     # last comments in file
# in /etc/yum.repos.d

* /etc/yum/pluginconf.d # configure a connection between yum and the Red Hat Portal or a local Satellite server.
						# eg. rhnplugin.conf  subscription-manager.conf contains mostly [main] ; enabled=0 or 1


* /etc/yum.repos.d  # refer /etc/yum.conf to setup a new repo in this dir. OR "man yum.conf" 
				
	# designed to connect systems to actual repositories. All files have extension (.repo) 
	# name of repo :[base],[updates] ; then. name=<> documentation purposes only.
	# mirrorlist/baseurl eg. mirrorlist=http://mirrorlist.centos.org/?release=$releasever?&arch=$basearch&repo=os
	# enabled=0 OR 1 (active or disabled)
	# gpgcheck=0 OR 1 , gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

eg. whatever.repo
#[test]
#name=something random
#baseurl=ftp://192.168.1.2/pub/inst 

yum clean all  # clear out databases from previously accessed repositories and then to update the local
yum makecache  # database cache from  the repository newly configured in the /etc/yum.repos.d/whatever.repo file.


# Exercise: Create a yum Repo
cp  -a /etc/yum.repos.d /root/
rm –f /etc/yum.repos.d/*.repo
   mount /dev/cdrom /mnt # OR /dev/sr0 or /dev/dvd for /dev/cdrom
OR mount -o loop rhel-server-7.0-x86_64-dvd.iso /mnt
mkdir -p /opt/repos/rhel7
cp -a /mnt/. /opt/repos/rhel7
#create /etc/yum.repos.d/rhel7.repo with title [rhel] | name | baseurl set to file:///opt/repos/rhel7/. | enabled=1
#/etc/yum/pluginconf.d directory and set enabled=0
yum clean all
yum update

# one liner 
yum [upgrade|update] -y --disablerepo=\'*\' --enablerepo=redhat6 --enablerepo=redhat6-updates

* Basic yum Commands 	 # yum | less  # helpful usage

yum list 		 # list of all packages, whether they’re installed or available
yum repolist all # show all the configured repositories,
yum info <pkg>   # like rpm -qi <pkg>
yum install packagename # install or update
yum update packagename  # if pkg not installed doesn’t add
yum remove packagename  # remove
yum update 				# all installed packages are updated to the latest stable versions
yum list updates 	 	# list of available updates?  | yum list installed | yum list all | yum list available | yum list kernel
yum check-update 		# --do--
yum search <pgs> 	    # search matvhing packages 

yum whatprovides “*evince*”  # search for pkg where operational command includes the term “evince,”

* Security and yum

yum install samba  # following is displayed ..Importing GPG key 0xFD431D51: .. From : /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

* Package Groups and yum  # /repodata : XML files at the start of those stanzas, 
						  # <id> and <name> XML directives list two identifiers for each of those groups.
yum group list # groups are divided into installed and available groups, eg “Basic Web Server
yum group info "Basic Web Server" # 1. Regular groups: which include standard RPM packages|2. Environment groups: which are made of other groups.
yum group list hidden # information about one of the regular groups.
yum group info "Remote Desktop Clients" # Optional Packages are not installed as part of "group install" 
yum group info "Print Server" # Mandatory and Default packages | using -x some packages from default packages can be excluded.
yum group install "Print Server"
yum group install "Print Server" -x paps -x gutenprint-cups
yum group remove "Print Server"
yum-config-manager # display all current settings for each repository.
yum-config-manager --add-repo="http://192.168.122.1/inst" # add repo.
yumdownloader      # download individual RPM packages.
yumdownloader cups

O/P of "yum group info "Print Server"" contains markers:
(=) # This means that the corresponding package was installed using the yum group install command.
(-) # Package was excluded from installation and will not be installed if we upgrade or install the group.
(+) # Package is not installed, but it will be added to the system if we install or upgrade the group.


#To create a customized repository, collect desired packages in a specific directory. Then,
createrepo # processes all packages in that directory.  The database is created in XML files in a repodata/ subdirectory


* More Package Management Tools
GUI-based package management tools rely on PackageKit # yum install gnome-packagekit

* GNOME Software Update Tool
gpk-update-viewer # Alternatively, from the GNOME Desktop Environment, click Applications | System Tools | Software Update.

* Automated Updates
gpk-prefs # Software Update Preferences tool available from GUI also

* GNOME Software Tool
gpk-application # Applications | System Tools | Software # can install more than one package or package group at a time

#Exercise : Installing More with yum and the GNOME Software Tool : main commands to learn
repoquery -l iptables
yum deplist iptables

* Red Hat Subscription Manager

Red Hat Network (RHN) # OBSELETE
Red Hat Customer Portal Subscription Management (RHSM)

# Benefit of Red Hat Satellite (or an alternative such as Spacewalk or Katello) 
# is the ability to manage all RHEL and rebuild distribution systems remotely over a web-based interface.

# If access to the Red Hat Customer Portal Subscription Management (RHSM) is available,
# take the following steps to register and subscribe to a RHEL 7 system.

subscription-manager --username=USERNAME --password=PASSWORD [ -force ] # register a system with RHSM
subscription-manager attach --auto # finds the most appropriate subscription
subscription-manager list --available # list all available subscriptions
subscription-manager attach --pool=8a85f98146f719180146fd9593b7734c # use the pool id from the last cmd to attach a system to a subscription
subscription-manager list
subscription-manager repos
subscription-manager repos --enable=REPOID

subscription-manager-gui # GUI || Applications | System Tools | Red Hat Subscription Manager.



---------------------------------------------
CHAPTER VIII  : USER ADMINISTRATION
---------------------------------------------

Administrative (root), regular, and service # 3 basic types of Linux user accounts.
	
* Shadow Password Suite

/etc/passwd, /etc/group, /etc/shadow, and /etc/gshadow # Defaults in these files are driven by the /etc/login.defs file.

/etc/passwd # The only accounts with a real login shell are user accounts. Service accounts are false /sbin/nologin shell.
/etc/group  # Every user gets his own private group. eg.   mj:x:1000:mj,vp,ao
/etc/shadow # encrypted password in the 2nd col. If pass starts with $1 the password is hashed to the Message Digest 5 (MD5) algorithm, 
            # the standard through RHEL 5. If $6, the password is protected with the 512-bit Secure Hash Algorithm (SHA-512)
/etc/gshadow # includes the group administrators, which can add other group members using the gpasswd. newgrp - to become member of a grp.
/etc/login.defs # baseline for a number of parameters in the shadow eg. MAIL_DIR /var/spool/mail | PASS_MAX_DAYS, PASS_MIN_DAYS, PASS_MIN_LEN
# User ID (UID) and Group ID (GID) numbers for regular users and groups start at 1000. 
# also defined in login.defs is UID_MIN 1000 UID_MAX 60000 , GID_MIN 1000 , GID_MAX 60000, ENCRYPT_METHOD SHA512
# SYS_UID_MIN 201 SYS_UID_MAX 999 , SYS_GID_MIN 201 , SYS_GID_MAX 999, CREATE_HOME yes, UMASK 077, USERGROUPS_ENAB yes (user priv. grp)

* Add Users.

vipw # else if editing files manually mkdir homedir and copy /etc/skel to homedir

useradd # proper automated way. option -G group1, group2 : Makes the user a member of group1 and group2
passwd <username> # sets pw.
userdel username  # doesn't delete homedir
userdel -r username # deletes homedir

# GUI based tools : Red Hat User Manager, click the Add User button, or choose File | Add User

* Add Users to a Group Directly

vigr # edits /etc/group  | eg. project:x:60001:michael,elizabeth,stephanie,tim
vigr -s # edits /etc/gshadow
gpasswd # set up a password for administering the group. associated with the newgrp and sg cmd.

* Add Groups

groupadd -g 60001 project
groupdel project

# EXERCISE: summary
To disable user login :Change the default shell to /sbin/nologin in passwd file

User and Group Management #  usermod, groupmod, and chage
# Start User Manager, select a currently configured user, and then click Properties to open the User Properties dialog box.

usermod -e 2016-06-08 test1 # sets account to expire on date stated. -a -G group1 (add to another group), -L -U : lock/unlock, -l newlogin
usermod -G special test1    # makes user test1 a member of the special group.
groupmod -g 60002 project   # changes the GID number of the group
groupmod -n secret project  # changes the name of the group named project to secret.

chage 
-d YYYY-MM-DD # Sets the last change date for a password; output shown in /etc/shadow as the number of days after January 1, 1970.
-E YYYY-MM-DD # Assigns the expiration date for an account; output shown in /etc/shadow as the number of days after January 1, 1970.
-I num        # Locks an account num days after a password has expired; can be set to -1 to make the account permanent.
-l            # Lists all aging information.
-m num        # Sets a minimum number of days that a user must keep a password.
-M num        # Sets a maximum number of days that a user is allowed to keep a password; can be set to -1 to remove that limit.
-W num        # Specifies when a user is warned to change her password, in number of days before the password expiration date.


/etc/securetty # contains access directives for 11 virt consoles. Determine the consoles where the root admin user is allowed to log in directly.
			   # Although only six virtual consoles are enabled in the /etc/systemd/logind.conf.

/etc/security/access.conf # regulates access by all users | disallow (with the -) ; allow (with the +)
						  # -:ALL EXCEPT root:tty1     							  # disallow all users but root
						  # -:ALL EXCEPT (wheel) shutdown sync:LOCAL              # disallow all but users of group wheel. 
						  # +: root : 192.168.200.1 192.168.200.4 192.168.200.9   # allow root only from these source IP's.

su # temporarily open a shell with root administrative privileges
su - # opens a login shell for the root it navigates to the root home, /root, and sets an environment as if the root user had logged in directly.
su -c '/sbin/fdisk /dev/vda' # assume administrative privileges for one command.
sg project -c 'cp important.doc /home/project' # allows you access to files and directories owned by the group named project.

* Limit Access to su 
# Make the users who should have access to the su part of group say wheel.
/etc/pam.d/su # # auth required pam_wheel.so use_uid

* SUDO

root ALL=(ALL) ALL    # root user full access
boris ALL=(ALL) ALL   # boris full administrative access.
%wheel ALL=(ALL) NOPASSWD: ALL # all users who are members of the wheel group to run admin commands without a password.
%users localhost=/sbin/shutdown -h now # users who are members of the %users group to shut down the local system

%sys ALL = NETWORKING, SOFTWARE, SERVICES, STORAGE, DELEGATING, PROCESSES, LOCATE, DRIVERS
%admin ALL = PROCESSES # users in the admin group, are allowed to run PROCESSES
Cmnd_Alias PROCESSES = /bin/nice, /bin/kill, /usr/bin/kill, /usr/bin/killall

* User and Shell Configuration # Setting user environment

/etc/skel  # During user creation default set of conf files are copied to homedir from this dir |eg .bashrc .bash_logout .bash_profile.kde.mozilla
/etc/bashrc  # It assigns a value of umask, assigns and defines a prompt, includes settings from *.sh files in the /etc/profile.d/
/etc/profile   # system-wide environments and startup files, sets the PATH for searching for commands - pathmunge.
/etc/profile.d # contain scripts to be executed in a login eg. 256term.csh colorls.csh PackageKit.sh 256term.sh colorls.sh vim.csh

* Users and Network Authentication # Network Information Service (NIS) | Lightweight Directory Access Protocol (LDAP) | IPA ( FreeIPA)

LDAP Client Configuration # openldap-clients, openldap (default with Server with GUI”), and nss-pam-ldapd RPM packages. Conf files are:

/etc/nslcd.conf  # file applies Pluggable Authentication Modules to LDAP auth. [similar to /etc/pam_ldap.conf file from RHEL 6]

# uri : Configures the URI for the LDAP server in the format ldap://hostname on TCP port 389 ,ldaps:// SSL (on TCP port 636).
# base dc=example,dc=com #  Sets the default base distinguished name
# ssl start_tls		# encrypted communication over TCP port 389|(ssl off) and using LDAP over SSL via the ldaps:// URI scheme
# tls_cacertdir /etc/openldap/cacerts # (CA) is stored.
# nss_initgroups_ignoreusers root 
systemctl enable nslcd
systemctl start nscld

/etc/openldap/ldap.conf
#URI ldap://127.0.0.1
#ASL_NOCANON on
#BASE dc=example,dc=com
#TLS_CACERTDIR /etc/openldap/cacerts

/etc/nsswitch.conf # Name service switch files, governs how a computer searches for key files such as password db. eg. hosts: files ldap dns

* System Security Service Daemon # provides caching and offline auth. services to allow users to auth even when a remote auth is not avail.

yum install sssd -y # conf file /etc/sssd/sssd.conf

#id_provider = ldap
#auth_provider = ldap
#chpass_provider = ldap
#ldap_uri = ldap://127.0.0.1
#ldap_id_use_start_tls = True
#ldap_tls_cacertdir = /etc/openldap/cacerts
#[sssd]
#services = nss, pam
#config_file_version = 1
#domains = default

Whereas the ldap directive in /etc/nsswitch.conf tells the system to use the nslcd daemon sss keyword uses SSSD instead

/etc/nsswitch.conf
#passwd: files sss
#shadow: files sss
#group: files sss

systemctl enable sssd
systemctl start sssd

* GUI Tools

system-config-authentication OR # setup LDAP with kerberos or LDAPS
authconfig-gtk OR
authconfig-tui OR 
authconfig 			# 	 CLI tool

* IPA Client # Identity management suite that includes an LDAP 389 Directory Server, a MIT Kerberos KDC, 
			 # a Dogtag certification authority, an NTP service, and an optional DNS service.

yum install ipa-client
authconfig-gtk # conf via GUI add - IPA realm , IPA domain, IPA servers, 

# Configure autofs for ldap user to have dir on login:
yum -y install autofs
auto.master # add ->    /home  /etc/auto.misc
auto.misc   # add - >   *      -fstype=nfs,rw,nosuid,soft server1.example.com:/home/&

* Special Groups

Setting up shared Directories: 

mkdir /home/accshared
/etc/group # accgrp:x:70000:robertc,alanm,victorb,roberta,alano,charliew
chown nobody.accgrp /home/accshared
chmod 2770 /home/accshared # OR chmod g+s /home/accshared

# Any user who is a member of the accgrp group can now create files in and copy files to the /home/accshared directory
# When an SGID bit is set on a directory, any files created in that directory automatically have their group ownership 
# set to be the same as the group owner of the directory


--------------------------------------------------------
CHAPTER IX : RHCSA-LEVEL SYSTEM ADMINISTRATION TASKS
--------------------------------------------------------

* System Resource Management Commands

ps, top, nice, renice, sar, iostat 

pgrep -a firefox # same as ps aux | grep firefox | UNIX or POSIX style commands with dashes, without the dash are known as BSD style.
ps -u username   # processes associated with a username.
pstree           # 
ps axl			 # identify the parent of a process, known as the PPID. l not compatible with u
top  			 # PR NI VIRT - virt mem used RES - RSS pth mem used  SHR - Shared Mem usage  S - Status  %CPU - cpu usage
sar, iostat      # snapshots over long periods of time.
sar -A           # default settings measure CPU load at 10-min intervals.Job in the /etc/cron.d drives this with data collected in /var/log/sa
				 # /etc/sysconfig/sysstat drives archive/retention parameters of these log files.
iostat 5 12      # CPU and storage device statistics every 5 seconds and stops after a minute (12 reports)

/etc/cron.d/sysstat : sa1 # collect system activity report data 
/etc/cron.d/sysstat : sa2 # 

nice   # start a process with a different priority –20 (highest priority) to 19 (lowest priority).
renice # change the priority of a currently running process

nice -n 19 ./intensivescript #  starts the noted script with the lowest possible priority

renice -n 10 1234 # change the nice number of a PID to 10, which gives that process a lower priority than the default of 0

kill a process from top # press k from the top task browser. The k command reveals the PID To Signal/Kill: prompt, enter PID to kill
kill -1 2059 			# systemctl reload httpd # 


Archives and Compression

gzip big.doc 	# adds a .gz  suffix to the file , # gzip -d big.doc.gz   # decompress
bzip2 big.doc   # adds a .bz2 suffix to the file , # bzip2 -d big.doc.bz2 # decompress

tar czvf home.tar.gz /home # creates (c) an archive, compresses (z) it, in verbose (v) mode, with the filename (f) | extract (x)
tar xzvf home.tar.gz /home # extract. | 
						   # compression specified (z) is associated with the gzip
						   # bzip2 compression, substitute the j switch

star -xattr -H=exustar -c -f=home.star /home/ # create an archive, with all SELinux contexts, from current /home | star -x -f=home.star -extract

* cron and at #cron system is configured to check the /var/spool/cron directory for jobs by user.
# In addition, it incorporates jobs defined in the /etc/anacrontab file, based on the 0anacron script in the /etc/cron.hourly directory.
# It also checks for scheduled jobs for the computer described in the /etc/crontab file and in the /etc/cron.d directory.

minute       # 0–59. 0,5,10,15 same as */5
hour         # Based on a 24-hour clock; for example, 23 = 11 p.m.
day of month # 1–31.
month 		 # 1–12, or Jan, Feb, Mar, and so on.
day of week  # 0–7 (where 0 and 7 are both Sunday), or Sun, Mon, Tue, and so on.
command 	 # The command to be executed

45 10 * * Fri mail -s "Project Update" employees@example.com
%Can I have a status 											# set up new lines with a percent (%)

0hourly script in the /etc/cron.d # Certain jobs associated with the cron daemon are run every hour based on this.
/etc/cron.hourly:anacron0 # reviews the contents of the /var/spool/anacron/cron.daily file to see if the anacron has been run in the current day.
# /usr/sbin/anacron -s command is executed, which runs scripts defined in the /etc/anacrontab configuration file
*/10 * * * * root /usr/lib64/sa/sa1 1 1
53 23 * * * root /usr/lib64/sa/sa2 -A


/etc/anacrontab # #period in days>  <delay in minutes>  <job-identifier> <cmd> eg. scripts in the /etc/cron.daily man-db.cron, logrotate, mlocate

* AT

at now + 10 minutes # In 10 minutes
at now + 2 hours    # In 2 hours
at now + 1 day      # In 24 hours
at now + 1 week     # In 7 days
at teatime 			# At 4:00 p.m.
at 3:00 12/21/16    # On December 21, 2016, at 3:00 a.m.

at now + 1 hour
at> /home/michael/797.sh
at> Ctrl-D

at now + 1 hour < /home/michael/797.sh

atq # 1 2016-12-21 03:00 a michael , checks the status of the current at jobs
atrm 1

* Secure cron and at 

/etc/cron.allow && /etc/cron.deny  || /etc/at.allow && /etc/at.deny 
# If neither of these files exist, cron usage is restricted to the root user
# If /etc/cron.allow file exists, only users named in that file are allowed to use cron.
# If there is no /etc/cron.allow file, only users named in /etc/cron.deny can’t use cron.

* Local Log File Analysis # 2 logging systems: traditional logging service, rsyslog, and an enhanced logging daemon known as systemd-journald

/etc/rsyslog.d # /etc/rsyslog.conf, set of rules for different facilities: authpriv, cron, kern, mail, news
# different levels of logging, known as the priority. In ascending order, log priorities are debug, info, notice, warn, err, crit, alert, emerg.

*.info;mail.none;authpriv.none;cron.none /var/log/messages # sends logs to /var/log/messages , all facility messages of info level and higher, 
#except for log messages related to the mail, authpriv (authentication), and cron services

/etc/logrotate.d # /etc/logrotate.conf for log file management.

* View systemd Journal Log Entries # /run/log/journal

journalctl -p err # -p switch to display messages whose priority is the same or higher than the one specified
journalctl --since yesterday
journalctl --until "2015-03-28 11:59:59"
journalctl --since 04:00 --until 10:59

journalctl -n 20 # looking at the most recent journal entries via the -n
journalctl _UID=1000
journalctl _COMM=nslcd



PART II = RHCE

-------------------------------------
CHAPTER X: SECURITY PRIMER : 
-------------------------------------
# Packet filtering and NAT with firewalld + Configure host-based and user-based security

Best Defenses with Security Updates:

gpk-update-viewer  # Software Update tool. You can start that tool in a GUI.
gpk-prefs   # set up automatic security updates with the Software Updates Preferences tool.

Information security vulnerabilities are tracked in a standardized format system known as Common Vulnerabilities and Exposures (CVE)

Service-Specific Security 
# 1. HTTP/HTTPS Service-Specific Security :
# Limits can be created on the server or on individual virtual hosts.
# Different limits can be created on regular and secure websites.
# In addition, Apache supports the use of secure certificates.

# 2. DNS Service-Specific Security :
# RHEL 7 includes the bind-chroot package, which configures the necessary files, devices, and libraries in an isolated subdirectory.
# That subdirectory provides a limit for any user who breaks through DNS security known as a chroot jail

# 3. NFS Service-Specific Security : 
# With NFSv4, it is now possible to set up Kerberos authentication to support user-based security.

# 4. SMB Service-Specific Security :
# CIFS : Microsoft / Samba : Linux 
# RHEL 7, you can use Samba to authenticate via Microsoft Active Directory.
# Samba supports the mapping of such users and groups into a Linux authentication database.
# Samba also supports both user- and host-based security on the global and shared directory levels,

# 5. SMTP Service-Specific Security : 
# The service normally only listens on the localhost address, which is one level of security.
# Other levels of security are possible based on hosts, usernames, and more.

# 6. SSH Service-Specific Security
# Remote logins to the root account do not have to be allowed.

Host-Based Security # Access limits, not only by the system hostnames, but also by their fully qualified domain names and IP addr.
#eg. match IP or FQDN

192.168.122.0/255.255.255.0
192.168.122.0/24
192.168.122.*

*.example.com
.example.com
example.com

User-Based Security # eg @ or +. for fererring to groups / /etc/cron.allow to specify users' access.

Console Security # console security is managed by the /etc/securetty

NSA Recommendations: # developers of SeLinux
# Encrypt transmitted data whenever possible.
# Minimize software to minimize vulnerability.
# Run different network services on separate systems. 
# Configure security tools to improve system robustness.eg. zone-based firewalls, SELinux
# Use the principle of least privilege.

The PolicyKit # Most administrative tools started in the GUI from a regular account will prompt for the root password with a window
/usr/share/polkit-1/actions # PolicyKit stores its policies in this directory

* Firewalls and Network Address Translation:

# While IP masquerading is usually referred to as “source NAT,” another form of NAT that works in the reverse direction
# and is known as port forwarding or destination NAT. Port forwarding can hide the internal port and IP address of a service.

Ports         # Destination TCP or UDP ports that are allowed through a zone, such as 8080/tcp
Masquerade    # Specifies whether source network address translation (masquerading) is enabled
Forward ports # Port forwarding rules (map traffic sent to a local port onto another port on the same or another host)
Rich rules    # Advanced firewall rules

Structure of firewalld : # Firewalld is based on zones. A zone defines the level of trust of network connections.

firewall-cmd --get-zones # block dmz drop external home internal public trusted work | list zones.
firewall-cmd --list-all --zone=public  # zone info. if --zone not specified default zone is referred. | or --list-all-zones.
# o/p : 
# public (default, active)  # An active zone is a zone associated with at least one nic or source IP
# interfaces: eth0          # defauly zone : any network interfaces added to the system will be automatically assigned to that zone.
# sources:
# services: dhcpv6-client ssh

RULES :
# 1. If the source address of the packet matches the source addresses associated with a zone, 
#     then the packet is processed according to the rules of that zone.
# 2. If the packet comes from a network interface associated with a zone, then the packet is processed according to the rules of that zone.
# 3. Otherwise, the packet is processed according to the rules of the default zone.

firewall-cmd --get-default-zone  # 
firewall-cmd --get-active-zones  # o/p ~ work interfaces: virbr0 virbr1 wlp4s0
firewall-cmd --set-default-zone=work   #

firewall-cmd --add/change/remove-source/interface=NETWORK/INTERFACE [--zone=ZONE] # options to set iface or src IP.

firewall-cmd --change-interface=vibr1 --zone dmz
firewall-cmd --add-source 192.168.1.24/24 --zone public 
firewall-cmd --get-active-zones 
#dmz
#interfaces: virbr1
#work
#interfaces: virbr0 wlp4s0
#public
#sources: 192.168.99.0/24

USE --permenant flag && firewall-cmd --reload 

* Services and Ports Configuration
# To allow traffic through firewalld is by adding to a zone a pre-defined service, or a port and protocol combination, such as 8080/tcp

--get-services # http, etc listed in /usr/lib/firewalld/services/ like http.xml contains <port protocol="tcp" port="80"/>
--list-[services|ports] # services associated with zone eg. dhcpv6-client ftp http ssh
--[add|remove]-service=SERVICE [--zone=ZONE]
--[add|remove]-port=PORT/PROTOCOL [--zone=ZONE]
--timeout=SECONDS # Applies a configuration change only for the specified number of seconds. To test a critical change and prevent lockout.

firewall-cmd --permenant --add-service=ftp --zone=myzone  # Add service to a zone
firewall-cmd --reload 
firewall-cmd --list-services # dhcpv6-client ftp http ssh

firewall-cmd --permanent --add-port=81/tcp # # Add port/protocol to a zone
firewall-cmd --reload
firewall-cmd --list-ports # The next command confirms the change: 81/tcp

* Rich Rules : # Specifies the conditions a packet must meet to match the rule, and it specifies the action to execute if the packet matches.
# FORMAT
rule [family=<rule_family i.e. ipv4/ipv6>] [source address=<address/netmask> [invert=true]] [destination address=<address/netmask> [invert=true]] 
service |port/protocol  |icmp-block                    |   masquerade|forward-port [log] [audit] [accept|reject|drop] limit value=rate/duration
					     #firewall-cmd --get-icmptypes                             # what happens to matched packets- logged, dropped, accepted.

--list-rich-rules --zone=<zonename>
--[add|remove|query]-rich-rules rule='<RULE>' --zone=<ZONE>


# EXERCISE: Configure Rich Rules:
# allow all web traffic from all hosts in the network, except the tester1.example.com host.
# deny tester1.example.com access with an ICMP error message.
# host oustider1.example.org should be allowed to connect to the web server running locally / log connections to syslog @ 2/min
# default (public) & assign the 192.168.100.0/24 network segment to the dmz zone.

systemctl stop/disable/mask ip[6]tables.

systemctl status httpd
elinks --dump http://127.0.0.1
firewall-cmd --get-default-zone
firewall-cmd --set-default-zone=public
firewall-cmd --list-all # List the settings associated with the default zone with two interfaces : virbr0 and virbr1
ip addr show # confirm which iface is in 192.168.100.0 network to move it to dmz zone.
firewall-cmd --permenant --change-interface=virbr0 --zone=dmz  # assign the 192.168.100.0/24 network segment to the dmz zone.
firewall-cmd --permenant --add-service=httpd # add HTTP service to the firewalld configuration.
# rich rule to reject web connections from server1.example.com (chap 2 for example VM IP's) :-
firewall-cmd --permenant --add-rich-rule='rule family=ipv4 source address=192.168.122.50 service name=http reject'
# rich rule to log all connection attempts from outsider1.example.org (192.168.100.100) and rate-limit at 2/min
firewall-cmd --permanent --zone=dmz --add-rich-rule='rule family=ipv4 source address=192.168.100.100 service name=http log limit value=2/m'
firewall-cmd --reload
elinks --dump http://192.168.122.1 && elinks --dump http://192.168.100.1

* Further Recommendations from the NSA
# Regulate the ping Command flooding with -f switch
firewall-cmd --add-icmp-block=echo-request # limit ICMP messages

* Block Suspicious IP Addresses

#Black hat hackers who want to break into a system may hide their source IP address 
#firewalld would drop packets sourced from the specified IPv4 network private nets.

firewall-cmd --add-rich-rule='rule family=ipv4 source address=10.0.0.0/8 drop'
firewall-cmd --add-rich-rule='rule family=ipv4 source address=172.16.0.0/12 drop'
firewall-cmd --add-rich-rule='rule family=ipv4 source address=192.168.0.0/16 drop'
firewall-cmd --add-rich-rule='rule family=ipv4 source address=169.254.0.0/16 drop'

* Regulate Access to SSH

firewall-cmd --add-rich-rule='rule service name=ssh accept limit value=3/m' # limit to 3 per minute.

* IP Masquerading (NAT) # Often used to allow Internet access from multiple internal hosts, while sharing only a single public IP.
# IP masquerading maps multiple internal IP addresses to that single valid external IP address. (ipv4 pub ip's are all allocated)

firewall-cmd --permenant --zone=dmz --add-masquerade # enables masquerading.
firewall-cmd --permenant --zone=dmz --add-rich-rule='rule family-ipv4 source address=192.168.0.0/24 masquerade' # Rich Rule to enable masquerade.

# On the “external” zone, masquerading is enabled by default.

* IP Forwarding # Routing.

net.ipv4.ip_forward = 1 # /etc/sysctl.conf ; sysctl -p
sysctl net.ipv4.ip_forward

* The Red Hat Firewall Configuration Tool

firewall-config # opens GUI (Applications|Sundry|Firewall) Use "Permanent & Runtime mode - tab" after making change -? Options | Reload Firewalld.

# All operations can be performed with this like assign interfaces to zones,
# select which services and ports are allowed through a zone, enable masquerading, Port Forwarding (destination NAT), ICMP Filter, Rich rules.

# PORT F/WING : src 80 / dst 192.x.x.x 8008 : would redirect traffic destined for TCP port 80 on the public zone to a remote destination,
# with an IP address of 192.168.122.150. The port on that remote system is 8008.

# RICH RULE : eg block all SSH connections from the host 192.168.100.50. Connection attempts are rejected with a ICMP Host Prohibited message 
# and are logged to /var/log/messages with an “SSH” prefix. Log messages are limited to a maximum of five per minute.

* TCP Wrappers # TCP Wrappers protects those services that communicate using the TCP protocol
# The protection can apply to all services statically and dynamically linked to the associated library wrapper file, libwrap.so.0.
# The way TCP Wrappers protects a service is defined in the /etc/hosts.allow and /etc/hosts.deny configuration files.

strings -f /usr/sbin/* | grep hosts_access # identify daemons protected by 1. TCP Wrappers by listing printable chars sequences included in bin.
ldd /usr/sbin/sshd | grep libwrap.so.0     # 2. confirm a link to the TCP Wrappers library, libwrap.0.so

* TCP Wrappers Configuration Files

# When a system receives a network request for a service linked to the libwrap.so.0 library, it passes the request on to TCP Wrappers. 
# This system logs the request and then checks its access rules.
# If there are no limits on the particular host or IP address, TCP Wrappers passes control back to the service.

/etc/hosts.allow # users and clients listed in hosts.allow are allowed access, eg options are .example.com , 172.16. , ALL, IP/NETMASK
/etc/hosts.deny  # users and clients listed in hosts.allow are denied access, If the host not found in either file, access is automatic. granted

eg. sshd : 192.168.122.50 # allows the client with an IP address of 192.168.122.50 to connect to the local system through the Secure Shell

ALL : .example.com # opens ALL services to all computers in the example.com domain
sshd : 192.168.122.0/24 EXCEPT 192.168.122.150 # 
vsftpd : 192.168.100.100

sshd : 127. 192.168.122.0/24 EXCEPT 192.168.122.150
vsftpd : 127. 192.168.100.100

# eg. /etc/hosts.deny
ALL EXCEPT vsftpd : .example.org
sshd : ALL EXCEPT 192.168.122.150
ALL : ALL

# Configure TCP Wrappers EXERCISE
yum install -y vsftpd
systemctl start vsftpd ; systemctl enable vsftpd
/etc/hosts.deny -> add -> ALL : ALL
/etc/host.allow -> add -> vsftpd : 127.0.0.1


* Pluggable Authentication Modules # includes a group of dynamically loadable library modules that govern how individual apps verify their users.

/usr/lib64/security # location of pam modules. descriptions in /usr/share/doc/pam-versionnumber, in the txts/ and html/ dirs.

Control Flags # associated with four different types of PAM rules:
Authentication management (auth) # Validates the identity of a user
Account management (account)     # Allows or denies access according to the account policies.
Password management (password)   # Manages password change policies
Session management (session)     # settings for an application session

type control_flag module_name [arguments] 
# type - > auth, account, password, or session
# control_flag -> determines what PAM does if the module succeeds or fails, it has the following options:
required
requisite
sufficient
optional
include

rpm -qd pam # full list of the installed PAM man pages in your system

/etc/pam.d/login :: auth [user_unknown=ignore success=ok ignore=ignore default=bad] pam_securetty.so #limits root user access to secure
# terminals as defined in the /etc/securetty file:

auth sufficient pam_unix.so nullok try_first_pass
# set up environment variables and check password authentication against the local /etc/passwd and /etc/shadow databases (pam_unix.so)
# The sufficient flag associated with the second module means that authentication succeeds if a valid password has been entered, 
# and no further rules from the auth section are processed

account required pam_nologin.so # /etc/pam.d/login  # module disables user logins if the file /etc/nologin exists:
account required pam_unix.so # checks in /etc/shadow whether the account is valid and has not expired
account sufficient pam_localuser.so # if the username is listed in /etc/passwd, no further directives are processed.
password requisite pam_pwquality.so try_first_pass local_users_only retry=3 authok_type= # performs a password strength check.
session required pam_selinux.so open # sets up a few SELinux security contexts
session required pam_limits.so # sets limits (pam_limits.so) on individual user resources through /etc/security/limits.conf.

# EXERCISE : Configure PAM to Limit root Access

/etc/securetty # file governs the consoles from which you can log in as the root user.
 # Therefore, the changes that were made do not affect regular (non-root) users.

* PAM and User-Based Security

/etc/pam.d/vsftpd # installed the vsFTP server, the /etc/pam.d/vsftpd file includes an example of this module.

auth required pam_listfile.so item=user sense=deny file=/etc/vsftpd/ftpusers onerr=succeed
# If the item is found in the specified file, take the noted action. For example, if the user is listed in /etc/special and sense=allow,
# then this command grants the user permission for the specified tool.

Use PAM to Limit User Access # account required pam_nologin.so IN etc/pam.d/login

*Secure Files and More with GPG2 # standard for file encryption and signature services is known as Pretty Good Privacy (PGP). 
# The open-source implementation of PGP is known as the GNU Privacy Guard (GPG)
# generate private and public keys and then use those keys to encrypt and decrypt selected files, as used with packages.

gpg2 # GPG2 encryption and signing tool
gpg-agent # key management daemon 
gpgconf # modify the directory with associated configuration files , --list-components |  -check-programs
gpg-connect-agent gpg-error gpgsplit gpgv gpgv2 gpg-zip


gpg --gen-key # generate keypair
#Please select what kind of key you want:
#(1) RSA and RSA (default)
#(2) DSA and Elgamal
#(3) DSA (sign only)
#(4) RSA (sign only)
# What keysize do you want? (2048)
# Please specify how long the key should be valid.

gpg --list-key # make sure the public and private keys were actually written.

#/home/michael/.gnupg/pubring.gpg
#--------------------------------
#pub 2048D/9F688440 2015-04-28 [expires: 2015-06-27]
#uid Michael Jang (DSA and ElGamal) <michael@example.com>
#sub 2048g/306A91C0 2015-04-28 [expires: 2015-06-27]

* Use a GPG2 Key to Encrypt a File

gpg --export Michael Jang > gpg.pub # export pub key to remote.
scp gpg.pub tester1.example.com:
gpg --list-key # on remote 
gpg --import gpg.pub # remote

gpg --out underthe.radar --recipient 'Michael Jang' --encrypt keepthis.secret  # encrypt
gpg --out keepthis.secret --decrypt underthe.radar # decrypt with passphrase set during keypair creation.


------------------------------------------
CHAPTER XI:  SYSTEM SERVICES & SELINUX 
-------------------------------------------

* Red Hat System Configuration # daemons are executable files, normally stored in the /usr/sbin | custom params in /etc/sysconfig
* Service Management # daemons are in /usr/sbin, systemd unit files call the daemons with params in their unit files in /lib/systemd/system
# service command in the /usr/sbin directory is a wrapper to the systemctl, Old-style init scripts are still located in /etc/rc.d/init.d
/lib/systemd/system # unit configuration files located here.

* Bigger Picture Configuration Process # 1. install service pkg. 2. edit config 3. Modify SELinux boolean 4. Start/enable service.
# 5. Test servie locally 6. Set firewall policies, based on firewalld, TCP Wrappers, and service-specific config. 7. Test remotely.

system-config-* # Most of config tools are accessible from a GUI command-line interface. 

gpk-application                            # Front end to the yum command; manages current software configuration
authconfig*, system-config-authentication  # Configuration of user/group databases and client authentication
system-config-date                         # Management of the current time zone, NTP client
firewall-config                            # Configuration of firewalld-based firewalls, masquerading, and forwarding
system-config-language                     # Language selection within the GUI
nm-connection-editor                       # Detailed network device configuration tool
nmtui									   # Network device/DNS client configuration at the console
system-config-selinux					   # Configuration of SELinux booleans, labels, users, and so on
gpk-update-viewer						   # Used to review and install available updates to installed packages
system-config-users						   # Management and configuration of users and groups



* Security-Enhanced Linux # SELinux assigns a context to each object, such as a file, a device, or a network socket. 
# The context of the object tells which actions a process, key tools are getsebool, setsebool, chcon,restorecon, ls -Z, and the SELinux Mgt Tool.
getsebool and setsebool # these commands set boolean options in the files of the /sys/fs/selinux/booleans directory


* Options in the SELinux Booleans Directory

/sys/fs/selinux/booleans # boolean settings for SELinux ~ 300 files approx. eg. cat /sys/fs/selinux/booleans/httpd_enable_homedirs  | = 0
getsebool httpd_enable_homedirs # o/p httpd_enable_homedirs --> off
setsebool httpd_enable_homedirs 1 # not permenant.
setsebool -P httpd_enable_homedirs 1 # permenant

Service Categories of SELinux Booleans 

$ ls /sys/fs/selinux/booleans | grep http
$ ls /sys/fs/selinux/booleans | grep samba
$ ls /sys/fs/selinux/booleans | grep nfs

semanage boolean -l # list all

man -k selinux # service-related SELinux booleans are described in local documentation.

system-config-selinux # SELinux Management tool in a GUI , categories are shown in the left pane like file labelling, user mapping.

# In some cases, a boolean is associated with a requirement for a SELinux file context, the httpd_anon_write boolean works only if
# associated files and directories are labeled with the public_content_rw_t type
chcon -R -t public_content_rw_t /var/www/html/files # semanage fcontext .. for perm change.

Boolean Settings # boolean + config file context both are needed for proper functioning system.

Regular and Secure HTTP Services # also in /sys/fs/selinux/booleans dir

httpd_anon_write         # Allows the web service to write to files labeled with the public_content_rw_t type
httpd_builtin_scripting  # Permits access to scripts, normally associated with PHP
httpd_can_check_spam     # Supports the use of SpamAssassin for web-based e-mail applications.
httpd_enable_ftp_server  # Allows Apache to listen on the FTP port (21) and work as an FTP server.
httpd_enable_homedirs    # Allows Apache to serve content from user home
# and many more like httpd_can_network_connect httpd_can_network_connect_cobbler httpd_can_network_connect_db httpd_can_network_memcache
# httpd_can_network_relay  httpd_can_sendmail  httpd_dbus_avahi   httpd_enable_cgi httpd_read_user_content httpd_unified


Name Service # (named) is based on the Berkeley Internet Name Domain (BIND) software, which is the default RHEL 7 DNS service
named_write_master_zones # set this bool if DNS auth zone is conf.

MariaDB
mysql_connect_any  # Allows MariaDB/MySQL to connect to all ports
selinuxuser_mysql_connect_enabled # Allows SELinux users to connect to a local MariaDB/MySQL server using a Unix domain socket

NFS
nfs_export_all_ro # Allows shared NFS directories to be exported with read-only
nfs_export_all_rw # Allows shared NFS directories to be exported with read/write
use_nfs_home_dirs # Supports access of home directories from remote NFS systems
virt_use_nfs      # Enables access from virtual guests to NFS mounted filesystems

Samba

samba_create_home_dirs   # Allows Samba to create new home directories, such as for users who connect from other systems
samba_domain_controller  # Enables the configuration of the local Samba server as a local domain controller
samba_enable_home_dirs   # Supports the sharing of user home directories
samba_export_all_ro      # Allows files and directories to be shared in read-only mode.
samba_export_all_rw      # Allows files and directories to be shared in read/write mode.
samba_run_unconfined     # Allows Samba to run unconfined scripts stored in the /var/lib/samba/scripts directory.
samba_share_fusefs       # Supports sharing of filesystems mounted under FUSE filesystems (fusefs).
samba_share_nfs 		 # Supports sharing of filesystems mounted under NFS.
smbd_anon_write # Allows Samba to modify files on public dirs configured with the public_content_rw_t and public_content_r_t SELinux contxt.
use_samba_home_dirs 	 # Supports the use of a remote Samba server for local home directories
virt_use_samba  		 # Allows virtual machines to use files shared from Samba.

SMTP  # postfix_local_write_mail_spool Allows Postfix to write to the local mail spool.

SSH

ssh_chroot_rw_homedirs # Allows a chroot-enabled SSH service to read and write files from user home directories.
allow_ssh_keysign      # Allows host-based authentication; would not require usernames or public/private passphrase-based authentication.
ssh_sysadm_login       # Supports access by users configured with the sysadm_r role. This does not include the root user.

* SELinux File Contexts  # Changes made with the chcon are not permanent. survivies a reboot but not a relabel(SELinux is disabled/enabled)
						 # hence use semanage

/etc/selinux/targeted/contexts/files # configured SELinux contexts are stored in this directory.

file_contexts          # Baseline file contexts for the entire system
file_contexts.homedirs # File contexts for the /home directory and all subdirectories
media                  # File contexts for removable devices that may be mounted after installation

# Change to file system contexts to survive a relabel
semanage fcontext -a -t httpd_sys_content_t "/www(/.*)?"

SEMANAGE FCONTEXT:
-a #Add
-d #Delete
-D #Delete all
-f #File type
-l #List
-m #Modify
-n #No heading
-r #Range
-s #SELinux user name (used for user roles)
-t #SELinux file type

* SELinux Port Labeling
# The SELinux policy controls every action that a process can execute on a certain object, such as a file, a device, or a network socket. 
# Opening a TCP socket and listening to a network port is one of those actions you can control and restrict via the SELinux policy.
# If one of the services covered in the previous section is configured to listen to a nonstandard port, by default the SELinux 
# targeted policy will deny this action. In fact, SELinux uses labels to control not only access to files or devices, but also to network ports

semanage port -l # list all SELinux port labels by running | semanage port -l | grep ssh <|> ssh_port_t tcp 22

semanage port -l | grep http
#http_cache_port_t tcp 8080, 8118, 8123, 10001-10010
#http_cache_port_T udp 3130
#http_port_t tcp 80, 81, 443, 488, 8008, 8009, 8443, 9000

semanage port -a -t http_port_t -p tcp 444 # to change from 80, etc to 444

# EXERCISE : set up a new directory, /ftp, with SELinux contexts that match the standard directory for FTP servers.
Create the /ftp directory. Use the ls -Zd /ftp
chcon -R --reference /var/ftp /ftp
restorecon -Rv /ftp # see what happens when SELinux is relabeled, label is changed to default.
semanage fcontext -a -s system_u -t public_content_t "/ftp(/.*)?"


* The Secure Shell Server # In /etc/ssh ssh_config - client config | sshd_config - server config 

Port 2222 # to set a nonstandard port for the SSH service, you could change the commented directive, | ssh -p 2222 server1.example.com
AddressFamily inet/inet6 # IPv4 or 6
ListenAddress 0.0.0.0 # network to listen for connections
SyslogFacility AUTHPRIV # all messages associated with the AUTHPRIV facility are logged to the /var/log/secure file. INFO and above.
#LogLevel INFO ; LoginGraceTime 2m , etc
PermitRootLogin no # if root user can login remotely.
StrictModes yes # checks that appropriate permissions are set on the user’s home directory and SSH keys, before authorizing a login
HostbasedAuthentication no # support the use of the /etc/hosts.equiv
GSSAPIAuthentication = yes # Generic Security Services Application Programming Interface (GSSAPI) library is used for Kerberos auth.
AllowTCPForwarding yes     # TCP communications can be forwarded over an SSH.
X11Forwarding yes          # To open GUI apps remotely.
PidFile /var/run/sshd.pid  # contains the process ID number of the running SSH server process

# EXERCISE Run an SSH Server on a Nonstandard Port

semanage port -l | grep ssh
semanage port -a -t ssh_port_t -p tcp 2222
/etc/ssh/sshd_config : Port 2222 # replace 22
firewall-cmd --permanent --add-port 2222/tcp
firewall-cmd --reload
systemctl reload sshd
ssh -p 2222 alex@192.168.122.50

* User-Based Security for SSH

AllowUsers michael donna # limit the users allowed to access a system via SSH
AllowUsers michael@192.168.122.50 donna@192.168.122.150 # more refined.

* Host-Based Security for SSH

/etc/hosts.allow :: sshd : 127. 192.168.122. # access is limited to systems on the noted networks

* Security and Configuration Checklist

# Packages for group install
File and Storage Server
E-mail Server
Network Infrastructure Server # DNS, rsyslog, Samba, FTP, and other services
Network File System Client    # automounter, Samba, and NFS
Web Server
MariaDB Database Server

* Make Sure the Service Survives a Reboot

systemctl list-unit-files --type=service # lists all service units and whether they are activated at boot.

# systemctl enable httpd/iscsi/mariadb/nfs-server/nmb/ntpd/rsyslog/smb/sshd/target/unbound

* Troubleshoot SELinux Issues
# Boolean settings
# SELinux file contexts

* Troubleshoot Zone-Based Firewall Issues
firewall-cmd --list-all # default zone config.
firewall-cmd --list-all-zones # To review the configuration for all zones

nmap -p 80 192.168.122.50 # like telnet on port 80 <IP>

Troubleshoot TCP Wrappers Firewall Issues
# Error type : ssh_exchange_identification: Connection closed by remote host : check /etc/hosts.allow and hosts.deny

# EXERCISE: Review the Different Effects of firewalld and TCP Wrappers

/etc/hosts.allow # file and include the following entry: vsftpd : localhost 127. 192.168.122.50
/etc/hosts.deny # file and include the following entry: vsftpd : ALL


--------------------------------------------------------------------------------------------------------------------------------
CHAPTER 12 : RHCE ADMINISTRATION TASKS : SHELL SCRIPT, BONDING & AGGR, ROUTING , IPv6, TUNING, SAR,  KERBEROS
--------------------------------------------------------------------------------------------------------------------------------

/proc/sys # Different run-time parameters configured in this dir. and can be changed with sysctl.


/etc/cron.daily # directory, starting with rhsmd, part of Red Hat Subscription Manager
rhsmd # contains /usr/libexec/rhsmd -s 

# Quick Shell script tips : 

day=$(date +%d)
month=`date +%b`
echo "The current date is $month, $day"

if [ -e /etc/fstab]; # or if test -e /etc/fstab ; 
  then
    cp /etc/fstab /etc/fstab.bak
  else
    echo "Don't reboot, /etc/fstab is missing!"
fi

* FOR Loop

for n in 1 2 3; do
  echo "I love Linux #$n"
done

# If crypto-utils package is installed : script checks whether apache cert is about to expire. If so, it sends an alert.

for c in $certs; do   # $certs variable contains a list of all the certificate files used by the Apache.
# Check whether a warning message is needed, then issue one if so.
 /usr/bin/certwatch $CERTWATCH_OPTS -q "$c" && /usr/bin/certwatch $CERTWATCH_OPTS "$c" | /usr/bin/sendmail -oem -oi -t 2>/dev/null
done

* Script Arguments # $# , $* $1, $2, $3 ,etc
* Set Up System Utilization Reports # top and dstat

* System Activity Report Tool # needs sysstat package
/etc/cron.d/sysstat # cron scripts defined here that run on params defined in /etc/sysconfig/sysstat.ioconf, eg HISTORY=28,COMPRESSAFTER=31

/etc/cron.d/sysstat => 
*/10 * * * * root /usr/lib64/sa/sa1 1 1 # 1,1 means to be run once 1 sec after job is started. save in /var/log/sa/sadd dd is day on month.
53 23 * * * root /usr/lib64/sa/sa2 -A # writes a daily report on most system activity | -A is summary of sar -bBdqrRSuvwWy
# -I SUM -I XALL -n ALL -u ALL -P ALL

* Prepare a System Status Report
sadf # used to specify information to filter from the log files in the /var/log/sa such as sa10
sadf -s 00:00:01 -e 23:59:59 /var/log/sa/sa10 > activity10 # sets up a report with data between the start and end of the 10th of month.
sadf -d /var/log/sa/sa21 -- -r -n DEV # prepares a report based on “memory, swap space, and n/w stats from /var/log/sa/sa21
									  # in a format that can be processed by a rdbase | -d format usable by a rdb | -- -r are sar options.

sadf -d /var/log/sa/sa21 -- -u -r -dp -n DEV 
	  #<sadb options>    #<SAR options here on... -n DEV network dev| -dp block device sdb,c | -P 0 per cpu | -r memory

* Kernel Run-time Parameters # /proc/sys dir. | sysctl | sysctl.conf

net.ipv4.ip_forward = 1 # enabling IPv4 f/w in /etc/sysctl.conf then run sysctl -p to re-read the conf file| /proc/sys/net/ipv4/ip_forward
/proc/sys/net/ipv6/conf/all/forwarding         OR net.ipv6.conf.all.forwarding=1 in sysctl.conf  # / replaces .
/proc/sys/net/ipv4/icmp_echo_ignore_all        OR net.ipv4.icmp_echo_ignore_all = 1  # system won’t respond to a direct ping command
/proc/sys/net/ipv4/icmp_echo_ignore_broadcasts OR net.ipv4.icmp_echo_ignore_broadcasts = 1   # won’t respond to broadcast.

*  /etc/sysctl.conf File -> /usr/lib/sysctl.d # extended settings in this dir.

/usr/lib/sysctl.d/50-default.conf:: net.ipv4.conf.default.rp_filter = 1 # rev path f/w check on packets that come in from external n/w
net.ipv4.conf.default.accept_source_route = 0 # disabled as a security measure to avoid a potential attack using source routing.
kernel.sysrq = 16 # directive for development purposes.
kernel.core_uses_pid = 1 # includes the PID number with the kernel core dump file to help identify the culprit in case of crash dump.
net.ipv4.tcp_syncookies = 1 # avoid overload a system with flood of SYN packets.

# /usr/lib/sysctl.d/00-system.conf # disable the use of the noted iptables, ip6tables, and arptables filters on bridges/switches
net.bridge.bridge-nf-call-ip6tables = 0
net.bridge.bridge-nf-call-iptables = 0
net.bridge.bridge-nf-call-arptables = 0

* IP Routes : 
1. Configure a Default Route # Often DHCP server is conf to provide def gateway in addn to IP addr

ip route #  default via 192.168.122.1 dev eth0 proto static metric 1024 
		 #	192.168.122.0/24 dev eth0 proto kernel scope link src 192.168.122.50

GATEWAY=192.168.122.1  # /etc/sysconfig/network-scripts/ifcfg-eth0

ip route add default via 192.168.1.1 dev eth0 # adding a default route

2. Configure a Static Route

nm-connection-editor # 	once added it polulates route-eth0 , verify with "ip route" cmd

/etc/sysconfig/network-scripts/route-eth0 # contains.
#ADDRESS0=192.168.0.0
#NETMASK0=255.255.255.0
#GATEWAY0=192.168.122.1

# Exercise Practice with Static Routes 
# on server1 create a dummy interface
# modprobe dummy
# ip link set name eth2 dev dummy0
# ip address add 192.168.123.123/24 dev eth2
# ip link set eth2 up

ip route # 192.168.123.0/24 dev eth2 proto kernel scope link src 192.168.123.123

# From physical host ping 192.168.123.123 will fail
# On PHYSICAL HOST  Add a static route to 192.168.123.0/24 on your physical host. 
# To do so, open the Network Manager Connection Editor tool. Select the virbr0 bridge device and then click Edit.
# Under the IPv4 Settings tab, click the Routes button to add a static route. Set 192.168.123.0 as the network address,
# 24 as the netmask, and 192.168.122.50 (the IP address of server1) as the gateway.
# Restart Network Manager, like so: # systemctl restart NetworkManager
# now ping works from physical host

* IPv6 # 2001:0db8:3dab:0001:0000:0000:0000:0072 | Remove any leading zeros in a nibble | Replace any sequence of 0000 with :: ONLY ONCE
# Hence above becomes 2001:db8:3dab:1::72

Interface identifier # host portion of an IPv6 address. | Tools are ping6 , traceroute6

Unicast   # A unicast address is associated with a single network adapter.
Anycast   # An anycast address can be assigned to multiple hosts simultaneously. It can be used for load balancing and redundancy. 
		  # Anycast addresses are organized in the same way as unicast addresses.
Multicast # A multicast address is used to send a message to multiple destinations simultaneously.

# IPv4-style broadcast addresses aren’t supported, to send a message to multiple systems, use IPv6 multicast addresses

Link-local addr : fe80 # Every interface in an IPv6 network is automatically configured with a link-local address (not routable).

# inet6 fe80::5054:ff:fe85:61c0/64 scope link
# valid_lft forever preferred_lft forever

# Global unicast 2000::/3
# Anycast        Same as unicast
# Multicast      ff00::/8
# Link-local     fe80::/10
# Unique local   fc00::/7

ping6 -I virbr0 fe80::5054:ff:fe85:61c0 # Since link-local addresses are not routable, 
										# specify the outbound interface (-I) when you ping a remote link-local address.

* Configure IPv6 Addresses # With nmcli | nmtui or nm-connection-editor

#inet6 2001:db8:3dab::2/64 scope global       how a conf. iface looks like
# valid_lft forever preferred_lft forever
#inet6 fe80::5054:ff:fe85:61c0/64 scope link
# valid_lft forever preferred_lft forever

/etc/sysconfig/network-scripts/ifcfg-eth0
#IPV6_AUTOCONF=no
#IPV6ADDR=2001:db8:3dab::2/64
#IPV6_DEFAULTGW=2001:db8:3dab::1
#IPV6_DEFROUTE=yes
#IPV6_FAILURE_FATAL=no

* Network Interface Bonding and Teaming # bonding - CE6 | teaming - CE7 | iface name -enoX” or “emX” for the onboard nic in CE7

# add secondary iface via VMM - > Set “virtio” as the device model.
ip link show
# 1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT
# link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
# 2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP mode DEFAULT qlen 1000
# link/ether 52:54:00:b6:0d:ce brd ff:ff:ff:ff:ff:ff
# 3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP mode DEFAULT qlen 1000
# link/ether 52:54:00:a1:48:6c brd ff:ff:ff:ff:ff:ff

* Configure Interface Bonding # nmtui/nmcli/nm-connection-editor
nm-connection-editor - # click add bond0 - add slaves eth0 - > general auto connect ->  repeat for eth1 - >  main window 
# ->  select Active-backup as the failover mode -> Move to the IPv4 Settings Configure the IP address,netmask,gateway for bond0

bonding mode :

Round-robin   # Packets are transmitted in a round-robin fashion.
Active-backup # Only one slave interface is active.
XOR  		  # Packets are transmitted across slave interfaces using a XOR hash policy.
Broadcast, 802.3ad, Adaptive transmit load balancing, Adaptive load balancing

#RESULT:

# ip addr show bond0 # cat /proc/net/bonding/bond0
4: bond0: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN
link/ether 52:54:00:b6:0d:ce brd ff:ff:ff:ff:ff:ff
inet 192.168.122.50/24 brd 192.168.122.255 scope global dynamic bond0
valid_lft 3367sec preferred_lft 3367sec
inet6 fe80::5054:ff:feb6:dce/64 scope link
valid_lft forever preferred_lft forever

* Configure Interface Teaming # link aggregation, bonding is implemented in the Linux kernel, teaming relies on a very small kernel driver.

nm-connection-editor - # click add Team - add slaves as bonding.
teamdctl team0 state # status

* Authentication with Kerberos

# Kerberos is not a directory service like LDAP. In other words, for a valid client to authenticate to a Kerberos server,
# it’ll also need a connection to a network authentication database such as LDAP, NIS, or the user database in the /etc/passwd file

Install a Kerberos KDC

yum install -y krb5-server krb5-workstation

/etc/krb5.conf                 # edit with default_realm = EXAMPLE.COM , kdc and admin_server as krbmaster.example.com 
/var/kerberos/krb5kdc/kdc.conf # EXAMPLE.COM : { ....port, admin_keytab, etc } 

kdb5_util create -s # Create a new Kerberos database, will prompt for master key password used to encrypt the database.
# Loading random data
# Initializing database '/var/kerberos/krb5kdc/principal' for realm 'EXAMPLE.COM', master key name 'K/M@EXAMPLE.COM' ...snip

systemctl start krb5kdc kadmin ; systemctl enable krb5kdc kadmin
firewall-cmd --permanent --add-service=kerberos ; firewall-cmd --reload
kadmin.local: listprincs , addprinc name , delprinc name etc. 

* Set Up a Kerberos Client

1. authconfig-gtk # The Graphical Authentication Configuration Tool in the Identity and authen. tab below LDAP options.
2. authconfig-tui # The Console Authentication Configuration Tool

#Exercise : Configure Kerberos Authentication

yum -y install krb5-workstation pam_krb5

useradd mike # could be added in LDAP also per exam dumps.

authconfig --update --enablekrb5 --krb5kdc=192.168.122.1 --krb5adminserver=192.168.122.1 --krb5realm=EXAMPLE.COM

On the KDC, run kadmin.local: addprinc mike ; klist on client to verify



-----------------------------------------------------------------
CHAPTER XIII : NETWORK SERVICES : DNS, SMTP, iSCSI, & NTP   [40]
-----------------------------------------------------------------

*Domain Name Services # DNS is a distributed database; each server has its own delegated zone of authority for one or more domains: BIND

Unbound   # simple caching only DNS server used for RHCE.
BIND Name Server : named daemon # The default DNS service on RHEL 7 is based on the named daemon.
rndc 	  # command, which you can use to manage DNS operations

* DNS Package Options

bind 			# Includes the basic name server software and extensive documentation
bind-chroot     # Adds dirs that isolate BIND in a “chroot jail,” limiting access if DNS is compromised: New root is /var/named/chroot/etc,var..
bind-dyndb-ldap # Provides an LDAP back-end plug-in for BIND
bind-libs 		# Adds library files used by the bind and bind-utils RPMs
bind-libs-lite  # Includes a lite version of the BIND libraries for client utilities
bind-license 	# Contains the license file of BIND
bind-utils 		# Includes tools such as dig and host

* Types of DNS Servers -> Master | Slave | caching-only DNS | forwarding-only DNS server

* BIND Configuration Files

/etc/sysconfig/named       # Specifies options to be passed to the named daemon at startup.
/etc/named.conf            # The main DNS configuration file. Includes the location of the zone files. Can incorporate data
# from other files, normally in the /etc/named directory, with the include directive.| SEL context is system_u:object_r:named_conf_t:s0
/etc/named.rfc1912.zones   # Adds appropriate zones for localhost names and addresses.
/var/named/named.empty     # Includes a template zone file.
/var/named/named.localhost # Lists the zone file for the localhost computer.
/var/named/named.loopback  # Lists the zone file for the loopback address

rndc flush # to flush the DNS cache after each configuration change.

* BIND Caching-Only Name Server

/etc/named.conf # this file for caching only dns server | options {} has several directives like listen-on port 53 { 127.0.0.1; 192.168.122.50; };
	directory       # specifies where the DNS server looks for data files like /var/named
	dump-file       # specifies the file in which BIND dumps the cache for the current DNS database when the rndc dumpdb command is issued.
	statistics-file # specifies the file to write statistics data when the "rndc stats" command is issued.
	memstatistics-file # specifies the location to save memory usage statistics when BIND exits
	allow-query     # directive lists the IP's allowed to get information from this server eg. allow-query { 127.0.0.1; 192.168.122.0/24; };
	recursion  # A recursive query will interrogate the authoritative name servers for the requested domain and always provide an answer to clients.
			   # This is the behavior that you would expect from a caching name server
	dnssec-*   # Support for DNS Security Extension (DNSSEC)
    zone “.”   # specifies the root zone for the Internet, along with the root DNS servers as specified in the /var/named/named.ca

systemctl start named # No changes are required to create a caching DNS server, just install the aforementioned bind* packages. [ENABLE also]

rndc status # name server control utility.

journalctl -u named # If there are problems, after starting the DNS server.
rndc stop  # or systemctl stop named , to fix error in config file and then start again.

* Forwarding Name Server : /etc/named.conf

options {
	listen-on port 53 { 127.0.0.1; }; # listen-on port 53 { 127.0.0.1; 192.168.122.50; }; IP of local system.
	listen-on-v6 port 53 { ::1; };    # another line needed to allow n/w range quesrying dns is : allow-query { localhost; 192.168.122.0/24; }; 
	directory "/var/named";
	forward only;
	forwarders {
		192.168.122.1; # DNS servers, In a home lab, usually the name servers of ISP's.
		192.168.0.1;   # DNS servers
	};
};

firewall-cmd --permanent --add-service=dns
firewall-cmd --reload

# Caching-only name server configured in the default version of the /etc/named.conf file is enabled for recursive queries. Otherwise,
# it would not be able to return any results from DNS requests for zones for which it is not an authoritative server

named-checkconf  # checks the /etc/named.conf file for syntax errors

rndc status # should display the results if the DNS server is running correctly.
rndc flush  # flushes the server cache.
rndc reload # rereads any changes made to the configuration or DNS zone files. 
rndc stop   # stops the operation of the DNS server.

* Unbound as a Caching-Only Name Server # provides a caching and forwarding name server

yum install unbound # /etc/unbound/unbound.conf
# unbound.conf directives : 
interface: 0.0.0.0 # specify which interfaces Unbound should be listening on, similar to the listen-on port, 0.0.0.0 to bind to all IPv4 iface.
access-control: 192.168.122.0/24 allow # specify which clients are allowed to send queries to the server, same function of allow-query

forward-zone:
	name: "."  					# define a zone with name “.” to forward all queries to a name server.
	forward-addr: 192.168.0.1

unbound-checkconf # check the syntax

systemctl start unbound
systemctl enable unbound

host mheducation.com localhost     # verify config, this confirms the use of the local system as a DNS server
dig @127.0.0.1 www.mheducation.com # -do-

# EXER Set Up Your Own BIND DNS Server
# 1> Install the bind RPM package. 2> Review contents of /etc/named.conf, default works. 3> systemctl start named 4> rndc status/flush 5>dig

* E-Mail Agents

MTA  Mail transfer agent 	Postfix, sendmail, Dovecot 			# Many outbound services,like forwarding,relaying, 
																# smart host comm. with other MTAs, aliases, spooling
MUA  Mail user agent     	mutt, Evolution, mail, Thunderbird  # client system for sending and receiving e-mail
MDA  Mail delivery agent 	procmail							# works locally to transfer e-mail from a server to an inbox folder
MSA  Mail submission agent 	Postfix, sendmail

alternatives --config mta   # supports choices between different services such as Postfix and sendmail.
# does not by itself stop or start a service
# There are 2 programs which provide 'mta'.
# Selection Command
# -----------------------------------------------
# *+ 1 /usr/sbin/sendmail.postfix
#    2 /usr/sbin/sendmail.sendmail

alternatives --list | grep mta   # confirm that Postfix is the default MTA o/p -> mta auto /usr/sbin/sendmail.postfix

* General User Security

useradd tempworker -s /sbin/nologin # set up local users just so they have access to SMTP services but limited access via ssh

Simple Authentication and Security Layer (SASL): 
# configured in the /etc/sasl2, based on the cyrus-sasl package
# /etc/sysconfig/saslauthd :: MECH=pam /etc/pam.d directory—namely, smtp.postfix and smtp.sendmail in /etc/pam.d for authentication.

/var/log/maillog # Most log messages associated with SMTP services

* Common Security Issues
firewall-cmd --permanent --add-service=smtp # && firewall-cmd --reload
# Create a custom rule that supports access only from systems on the 192.168.122.0/24 network : 
firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=192.168.122.0/24 service name=smtp accept'

* Configuration of Postfix # /etc/postfix/main.cf std. config 
postconf # test the configuration
postmap /etc/postfix/access # For any added limits(on users, hosts) to the access file, 
							# it can be processed into a binary access.db file with this cmd.
systemctl reload postfix # After any changes are made to Postfix configuration

The Postfix access File # format is <pattern> <action> # PATTERNS : 192.168.122.50 , server1.example.com , 192.168.100 , example.org
													   # ACTIONS  : REJECT and OK.

192.168.122.50 OK
server1.example.com OK

/etc/postfix/canonical & /etc/postfix/generic # work like an alias file when users move from one place or company moves from one domain.

# <pattern>  <result>
#eg. michael michael@example.com
#eg. @example.org @example.com

postmap canonical # process the resulting files into databases.
postmap generic   # process the resulting files into databases.

/etc/postfix/relocated # designed to contain information for users who are now on external networks
# eg. john.doe@example.com john.doe@example.net
/etc/postfix/transport # situations where mail is forwarded.
# eg. example.com smtp:server1.example.com    # entry forwards e-mail directed to example.com to an SMTP server such as Postfix on the server1
/etc/postfix/virtual # can forward e-mail addressed in a normal fashion, such as to elizabeth@example.com, to the user account on a local system
# eg. elizabeth@example.com root

main.cf # 
queue_directory = /var/spool/postfix # queue includes either e-mail that has yet to be sent or e-mail that has been received.
command_directory = /usr/sbin # location of most Postfix commands.
daemon_directory = /usr/libexec/postfix # number of executable files for configuration in the master.cf
data_directory = /var/lib/postfix # writable data files in the following directory.
mail_owner = postfix # some files and directories that should be owned by postfix user.
myhostname = server1.example.com # To make it runn on a network replace with hostname of localhost.
mydomain = example.com # also myorigin = $mydomain | 
# An MX record can be conf. on the authoritative DNS server for a domain to specify
# the hostname of the SMTP server that accepts emails for that domain.
inet_interfaces = all # so that Postfix listens on all active network interfaces instead of #inet_interfaces = localhost
inet_protocols = all # both IPv4 and IPv6 networks
mydestination = $myhostname, localhost.$mydomain, localhost # specifies the systems served by this Postfix server
mydestination = # no value, RHCE objectives requires configuring a null client—that is, a system that forwards all mails to a central mail server
mynetworks = 192.168.122.0/24, 127.0.0.0/8 # point to the client IP to be trusted by this Postfix server | mynetworks = 127.0.0.0/8 if nullclient

postconf # review the current Postfix parameters.
postconf -n # review the parameters defined by the main.cf file
postfix check # syntax checker in the basic daemon.

/etc/aliases # processed into the /etc/aliases.db contains alias_maps = hash:/etc/aliases | configured to redirect e-mail sent to system accounts
# eg.  root marc
newaliases 

telnet localhost 25 # Test the Current Postfix Configuration
Type the EHLO localhost at telnet> # which returns the basic parameters of an SMTP server.

EHLO localhost
250-maui.example.com
250-PIPELINING
250-SIZE 10240000
250-VRFY
250-ETRN
250-ENHANCEDSTATUSCODES
250-8BITMIME
250 DSN
250-AUTH GSSAPI # To auth with SASL & PAM edit main.cf with appr. values| enable/start saslauthd service| /etc/sysconfig/saslauthd::MECH=pam|

* Configure Postfix Authentication # documentation in /usr/share/doc/postfix-2.10.1/...README-Postfix-SASL-RedHat.txt
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
broken_sasl_auth_clients = yes # allows authentication from nonstandard and deprecated clients such as Microsoft Outlook Express.
smtpd_recipient_restrictions = permit_sasl_authenticated, permit_mynetworks, reject_unauth_destination 
# above line allows authenticated users, grants access from networks configured with the mynetworks directive

* Configure Postfix as an SMTP Server for a Domain # configure Postfix to accept inbound e-mails from other systems
# Given a Postfix server configured on the maui.example.com system, on the 192.168.122.0/24

myhostname = maui.example.com 											 # Specifies the hostname of the system
mydomain = example.com     												 # Sets the local domain name
myorigin = $mydomain    												 # Specifies the domain that local e-mails will appear to be sent from
mydestination = $myhostname, localhost .$mydomain, localhost, $mydomain  # Lists the domain that this machine is a destination for
inet_interfaces = all 													 # Tells Postfix to listen on all interfaces
mynetworks = 192.168.122.0/24, 127.0.0.0/8 								 # Lists the IP range of trusted SMTP clients

* Configure Postfix as a Null Client

myhostname = server1.example.com    						# Specifies the hostname of the system
mydomain = example.com     									# Sets the local Internet domain name
myorigin = server1.example.com    							# Tells Postfix that e-mails must appear to be sent from the server1.example.com dom
mydestination =                   # Configures the system as a null client (in other words, as a machine that is not a destination for any domain)
local_transport = error: local mail delivery is disabled    # Disables e-mail delivery to the local system
inet_interfaces = localhost   								# Directs Postfix to listen only to the localhost interface
relayhost = maui.example.com  								# Forwards all e-mails to the host maui.example.com
mynetworks = 127.0.0.0/8 									# Lists the IP range of the trusted SMTP clients

* iSCSI Targets and Initiators # The iSCSI initiator is a client | iSCSI target is the shared storage on the server | TCP port 3260

yum install targetcli # set up an iSCSI target | targetcli ; />ls , cd , help | navigate to different configuration sections
# Supported dev types : block devices, image files(fileio), physical SCSI disks in pass-through mode (pscsi), and temp in-memory FS (ramdisk).
Configure a Backstore # backing store device that will be later exported to iSCSI clients
lvcreate -L 1G -n backstore rhel_server1
targetcli
/> cd backstores/block
/backstores/block> create disk1 /dev/rhel_server1/backstore

* Set Up an iSCSI Qualified Name IQN # a unique string that identifies an iSCSI initiator or target, eg iqn.2015-01.com.example:server1-disk1
# must follow a specific format : “iqn.” string, followed by the year and month (YYYY-MM) domain in reverse order,
# followed by a column-separated optional string.
/backstores/block> cd /iscsi
/iscsi> create iqn.2015-01.com.example:server1-disk1  # Created TPG 1. (Target Portal Group)

* Configure a Target Portal Group

/iscsi> ls
o-iscsi
 o- iqn.2015-01.com.example:server1-disk1
  o- tpg1
   o- acls
   o- luns
   o- protocols

/iscsi> cd iqn.2015-01.com.example:server1-disk1/tpg1/acls
/iscsi/iqn.20...sk1/tpg1/acls> create iqn.2015-01.com.example:tester1 # conf. an ACL to allow access to the target only from a specific host.
# Created Node ACL for iqn.2015-01.com.example:tester1
# /iscsi/iqn.20...sk1/tpg1/acls>

#navigate to the LUNs section and associate a LUN number to the backstore device previously created
/iscsi/iqn.20...sk1/tpg1/acls> cd ../luns
/iscsi/iqn.20...sk1/tpg1/luns> create /backstores/block/disk1 0
# Created LUN 0.
# Created LUN 0->0 mapping in node ACL iqn.2015-01.com.example:tester1
# /iscsi/iqn.20...sk1/tpg1/luns>

# navigate to the portal section and create a new iSCSI portal to listen to the local IP address (192.168.122.50 in this example)
/iscsi/iqn.20...sk1/tpg1/luns> cd ../portals
/iscsi/iqn.20...tpg1/portals> create 192.168.122.50
# Using default IP port 3260
# Created network portal 192.168.122.50:3260
# /iscsi/iqn.20...tpg1/portals>

ls /  # to show the full configuration
systemctl enable target
systemctl start target

firewall-cmd --permanent --add-port=3260/tcp #&& firewall-cmd --reload

* Connect to Remote iSCSI Storage # configure the tester1.example.com virtual machine to mount the LUN exported by the iSCSI target previously.

yum install iscsi-initiator-utils
# Configure an IQN for the initiator. If ACL is defined on the iSCSI target, the IQN of the client must match the IQN defined on the ACL.
/etc/iscsi/initiatorname/.iscsi # Edit the content and type a custom IQN: InitiatorName=iqn.2015-01.com.example:tester1

systemctl start iscsi #&& systemctl enable iscsi

iscsiadm -m discoverydb -t st -p 192.168.122.50 -D # database (discoverydb) mode (-m),where the discovery type (-t) requests that the sendtargets
# (or st) command is sent to the iSCSI target, defined on a portal (-p) listening on the noted IP address, to discover (-D) shared storage LUNs.
# o/p 192.168.122.50:3260,1 iqn.2015-01.com.example:server1-disk1.

iscsiadm -m node -T iqn.2015-01.com.example:server1-disk1 -l # To use the target discovered
# This command works in node mode (-m) to log in to (-l) the target IQN (-T) iqn.2015-01.com.example:server1-disk1. 
# If successful, additional disk storage device  is added, check with fdisk -l, add in fstab with UUID for persistent mount after boot.


* Network Time Service # server needs access through UDP port 123

NTP Server Configuration File # /etc/localtime for time zone | /etc/ntp.conf or /etc/chrony.conf
# local NTP server should also be configured as a client to master NTP servers.
# ntp.conf directives
driftfile /var/lib/ntp/drift # monitors the error drift in the local system clock.
restrict default nomodify notrap nopeer noquery # 
default  # Refers to default connections from other systems; may be further limited by other restrict directives.
nomodify # Denies queries that attempt to change the local NTP server configuration.
notrap   # Denies the control message trap service; you might remove this option to enable remote logging.
nopeer   # Stops access from potential peer NTP servers.  REMOVE FOR A NTP SERVER
noquery  # Ignores queries.


restrict 127.0.0.1 # limit access to the local NTP server to the local system
restrict 192.168.122.0 mask 255.255.255.0 notrap nomodify # To set up an NTP server for the 192.168.122.0/24 network

peer server1.example.com # To test the directive on one NTP server, set this machine to peer with another host

firewall-cmd --permanent --add-service=ntp #&& firewall-cmd --reload | opens UDP/123
ntpq -p hostname
ntpq -p localhost


-------------------------------------------------
CHAPTER XIV: THE APACHE WEB SERVER 
-------------------------------------------------

Apache Web Server # 2.4 version | install in addition httpd-manual rpm ; provides /usr/share/httpd/manual directory

yum install httpd # OR yum group install web-server needed for other imp pkgs like mod_ssl,
yum group install "Web Server" # OR "Basic Web Server" will install addn pkgs like MariaDB, Perl, PHP, etc | yum group info ~ to look for pkg.

apachectl start/stop/graceful # in addition to systemctl | graceful is for reload. | when apache running http://localhost | elinks http://localhost
# /etc/httpd/conf.d/welcome.conf which shows /usr/share/httpd/noindex/index.html file if there is no index.html

elinks http://localhost/manual # if present : yum install httpd-manual

Configuration Files # 2 main are below | dirs are /etc/httpd/[ conf, conf.d, conf.modules.d ]

/etc/httpd/conf/httpd.conf 
/etc/httpd/conf.d/ssl.conf 

IncludeOptional conf.d/*.conf # Apache config file incorporates the files in the /etc/httpd/conf.d
Include conf.modules.d/*.conf # includes the configuration for external modules

# Constructs in httpd.conf. are configured in “containers.” : Opening is : (< >) | Closing is (</ >).

<Directory "/var/www/html"> # Opening
<Files "^\.ht*">
<IfModule mime_magic_module>

</Directory> # Closing
</Files>
</IfModule>

* Main Apache Configuration File # http://localhost/manual/mod/quickreference.html for info on each directive. ServerRoot,Listen,Include,User,Group
ServerRoot   # Sets the default directory for config and log files "/etc/httpd" | Listen : Specifies a port and possibly an IP address
DocumentRoot # Assigns the root directory for website files usually /var/www/html | DirectoryIndex directive looks for an index.html web page here.

* Apache Log Files # /etc/httpd/logs linked to /var/log/httpd
access_log # access attempts are logged in here.
error_log  # errors are recorded in this file.
LogFormat  # common, combined & combinedio | LogFormat lines include a number of percent signs followed by lowercase letters that goes info logs.
CustomLog  # directive to select a location for the log file, such as logs/special_access_log

* Standard Apache Security Configuration # Ports and Firewalls | Listen and VirtualHost params define access to port and IP
# set up a rich rule to limit access to one or more systems or network
firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=192.168.122.150 service name=http reject' ; firewall-cmd --reload

*Apache and SELinux # ls -Z /etc/httpd and ls -Z /var/www

semanage fcontext -l | grep httpd_ # For websites where scripts read/append data to web form consider SElabels:(rw)&(ra)|eg httpd_sys_rw_content_t

/etc/httpd, /etc/httpd/conf, /etc/httpd/conf.d, /etc/httpd/conf.modules.d, /etc/httpd/run    #httpd_config_t
/usr/lib64/httpd/modules   # httpd_modules_t
/var/log/httpd   		   # httpd_log_t
/var/www, /var/www/html    # httpd_sys_content_t
/var/www/cgi-bin   		   # httpd_sys_script_exec_t
n/a 					   # httpd_sys_rw_content_t
n/a 					   # httpd_sys_ra_content_t

# Based on ls -Z /var/www run this| creates a file_contexts.local file in the /etc/selinux/targeted/contexts/files
semanage fcontext -a -t httpd_sys_content_t '/www(/.*)?'
restorecon -R /www

semanage fcontext -a -t httpd_sys_script_exec_t '/www/cgi-bin(/.*)?'

semanage boolean -l  | grep apache # Apache and SELinux Boolean Settings

httpd_enable_homedirs   # supports access to files on user home directories
httpd_enable_ftp_server, httpd_use_cifs, and httpd_use_nfs # allow Apache to act as an FTP server, as well as to read shared Samba/NFS directories.
httpd_builtin_scripting # Supports the use of scripts (such as PHP)
httpd_enable_cgi        # Allows HTTP services to execute CGI scripts, labeled with the httpd_sys_script_exec_t type
httpd_graceful_shutdown # Allows Apache to connect to port 80 for graceful shutdown


* Module management # Apache web server includes many modular features. eg mod_ssl package for SSL encryption. | LoadModule directive for loaded mods.

/usr/lib64/httpd/modules 
/etc/httpd/conf.modules.d

* Security Within Apache  # security options available in the main Apache configuration file, httpd.conf

ServerTokens OS  # it limits the information that Apache sends in its “Server” response header | like with curl --head http://localhost

ServerTokens OS # on top result is : Server: Apache/2.4.6 (Red Hat Enterprise Linux)
ServerTokens Full # Result is : Server: Apache/2.4.6 (Red Hat) OpenSSL/1.0.1e-fips mod_auth_kerb/5.4 mod_fcgid/2.3.9 mod_wsgi/3.4 Python/2.7.5
ServerTokens Prod  # to limit the amount of information about the server that is sent to clients.

<Directory />
	AllowOverride None # disables any .htaccess files. A .htaccess file contains directives that can override the default web server settings
	Require all denied # denies access to all content within the root filesystem for all users
</Directory>

Order Allow,Deny
Allow from example.com # limit access to all but explicitly allowed domains or IP
Deny from all
Require all granted # grants access to the content of /var/www unconditionally
Options Indexes FollowSymLinks # Indexes setting allows readers to see a list of files on the web server if no index.html file is present.
Listen 192.168.122.1:80 # Listen directive defines the IP address and TCP/IP port for this server

# EXER: Apache Welcome and the noindex.html
# /etc/httpd/conf/httpd.conf :: IncludeOptional conf.d/*.conf
# /etc/httpd/conf.d/welcome.conf :: Alias note
# index.html file in the /usr/share/httpd/noindex # ErrorDocument page. While it points to the /.noindex.html file
# elinks /usr/share/httpd/noindex/index.html
# Move the welcome.conf file from the /etc/httpd/conf.d | reload | elinks http://127.0.0.1

# EXER: Create a List of Files : setting up a list of files to share with others who access your web server.
# mkdir /var/www/html/help
# cp -a /usr/share/httpd/manual/* /var/www/html/help/
# systemctl status httpd / enable / start 
# restorecon -R /var/www/html/help
# elinks http://127.0.0.1/help 
# From remote system open :  http://192.168.122.50/help

* Host-Based Security

Order deny,allow # command sequence allows access by default. It reads the deny directive first
Deny from mheducation.com 
Allow from 192.168.122
Deny from 192.168.122.0/255.255.255.0
Allow from 192.168.122.0/24


* User-Based Security

AuthType Basic 
AuthName “some comment” directive.
AuthUserFile /etc/httpd/webpass
AuthGroupFile /etc/httpd/webgroups # limit the site to a group as defined in /etc/httpd/webgroups

#EG.
<Directory "/var/www/html/help">
	AuthType Basic
	AuthName "Password Protected Test"
	AuthUserFile /etc/httpd/webpass
	Require user engineer1
</Directory>

* Specialized Apache Directories

.htaccess # Set up specialized security for some of these dirs.
conf.d/userdir.conf  # file to manage dirs. by members of a group.

* Control Through the .htaccess

<Directory> : AllowOverride Options #include this in targeted <Directory> containers to configure .htaccess files to override prev. set dir.option
htpasswd -c /etc/httpd/webpass engineer1 # create a database file named webpass in the /etc/httpd
htpasswd /etc/httpd/webpass drafter1 # add more users.
/etc/httpd/grouppass :: design: engineer1 drafter1 # group file to setup access for many users.

# In the above case the directives will be associated with :
AuthUserFile /etc/httpd/webpass
AuthGroupFile /etc/httpd/grouppass

* Home Directory Access # /etc/httpd/conf.d/userdir.conf
# Enabled by setting these 2:

#UserDir disabled
UserDir public_html # anyone will have access to web pages that a user puts in ~/public_html | will need chmod 701 /home/user, /home/user/public_html
# setfacl -m u:apache:x /home/michael  # better than 701
# setfacl -m u:apache:x /home/michael/public_html # -do- | index.html : next add this to home dir.
# users’ public_html directories are accessible at the URL http://servername/~user
setsebool -P httpd_enable_homedirs 1 # Also needs SELinux to Allow HTTPD To Read Home Directories

<Directory "/home/*/public_html"> # The container entry needed for this level of access to the public_html

AllowOverride FileInfo AuthConfig Limit Indexes # override the default server settings listed.
Options MultiViews Indexes SymLinksIfOwnerMatch IncludesNoExec # Options conf what can be seen in a specific dir.
Require method GET POST OPTIONS # Require directive limits access only to the listed HTTP methods

* Group-Managed Directories
# Create a regular user | Set up that user with a higher UID and GID.  | Set perms of grp dir. to consistent as grp requirements :
# chmod -R 2770 /home/design # Super Group ID (SGID) for shared access to files in public_html
# setfacl -m u:apache:x /home/design
# setfacl -m u:apache:x /home/design/public_html
# httpd.conf :: UserDir public_html

# EXER: Password Protection for a Web Directory:
httpd.conf :
	<Directory "/var/www/html/chapter"> # Create a new container for a DocumentRoot with fol. auth directives.
	AuthType Basic
	AuthName "Password Protected Test"
	AuthUserFile /etc/httpd/testpass
	Require user testuser
</Directory>

httpd -t # OR  httpd –S # Check the syntax
systemctl reload httpd
/var/www/html/chapter/index.html # Add this file 

htpasswd -c /etc/httpd/testpass michael
htpasswd /etc/httpd/testpass alex # test auth from another system after firewall is opened.

* Regular and Secure Virtual Hosts # handle multiple sites on a single IP, conf virtual hosts for regular sites as separate files in /etc/httpd/conf.d
# The Standard Virtual Host # Apache documentation at http://localhost/manual/vhosts for samples

 /etc/httpd/conf.d/vhost-dummy.conf # IncludeOptional conf.d/*.conf

<Directory "/srv/dummy-host/www"> # add a <Directory> container to grant access to the content files
	Require all granted
</Directory>

<VirtualHost *:80> # add a container for the virtual host conf. OR <VirtualHost 192.168.122.50:80>
	ServerAdmin webmaster@dummy-host.example.com # e-mail included in all error messages
	DocumentRoot /srv/dummy-host/www # ensure restorecon and semanage fcontext -a to /srv/*/www with the httpd_sys_content_t type
	ServerName dummy-host.example.com # FQDN for IP , need DNS resolution separately.
	ServerAlias www.dummy-host.example.com
	ErrorLog logs/dummy-host.example.com-error_log
	CustomLog logs/dummy-host.example.com-access_log common
</VirtualHost>

# Exaample 2: add more directives to each virtual host container | SETUP /etc/hosts file, or a DNS server for the local network

<Directory "/srv/vhost1.example.com/www">
	Require all granted
</Directory>

<VirtualHost *:80>
	ServerAdmin webmaster@vhost1.example.com
	DocumentRoot /srv/vhost1.example.com/www
	ServerName vhost1.example.com
	ErrorLog logs/vhost1.example.com-error_log
	CustomLog logs/vhost1.example.com-access_log common
</VirtualHost>

<Directory "/srv/vhost2.example.com/www">
	Require all granted
</Directory>

<VirtualHost *:80>
	ServerAdmin webmaster@vhost2.example.com
	DocumentRoot /srv/vhost2.example.com/www
	ServerName vhost2.example.com
	ErrorLog logs/vhost2.example.com-error_log
	CustomLog logs/vhost2.example.com-access_log common
</VirtualHost>

httpd –t OR httpd -S
# httpd -D DUMP_VHOSTS

* Secure Virtual Hosts : /etc/httpd/conf.d/ssl.conf provided by mod_ssl  # Listen 443 https | ssl.conf contains a no. of other SSL/TLS directives
# ssl.conf file also has a default virtual host container with addn directives.

<VirtualHost _default_:443> # Replace with <VirtualHost *:443>

firewall-cmd --permanent --add-service=https # firewall-cmd --reload

# activate SSL/TLS, disable the insecure SSL version 2, support a variety of encryption ciphers, 
# and point to the default TLS certificate as well as the TLS key file
SSLEngine on
SSLProtocol all -SSLv2
SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5
SSLCertificateFile /etc/pki/tls/certs/localhost.crt
SSLCertificateKeyFile /etc/pki/tls/private/localhost.key

# extensions associated with dynamic content. For such files, along with any files in the standard CGI directory, 
# standard SSL environment variables are used
<Files ~ "\.(cgi|shtml|phtml|php3?)$">
	SSLOptions +StdEnvVars
</Files>
<Directory "/var/www/cgi-bin">
	SSLOptions +StdEnvVars
</Directory>

# Eg. min. config secure virtual host:
<VirtualHost *:443>
	DocumentRoot /srv/vhost1.example.com/www
	ServerName vhost1.example.com
	SSLEngine on
	SSLCertificateFile /etc/pki/tls/certs/vhost1.example.com.crt
	SSLCertificateKeyFile /etc/pki/tls/private/vhost1.example.com.key
</VirtualHost>

* Create a New TLS Certificate # default TLS certificate listed works, better create a self signed Cert.

/etc/pki/tls/certs/Makefile #  code in that file can be used by the make command to create a new certificate for each virtual host
genkey vhost2.example.com   # Alternatively generate a private key and a “self-signed certificate” for the cited FQDN with genkey |3STEPS TUI 
# genkey writes key in /etc/pki/tls/private and cert in /etc/pki/tls/certs/
# byte size while encrypting, passphrase , etc

* Syntax Checkers

httpd –S
journalctl -u httpd

# EXER Set Up a Virtual Web Server:
# Add a virtual website use sample from http://localhost/manual/vhosts 	
# DocumentRoot directive to the /luvlinex
# Require all granted directive inside a <Directory> block.
# semanage fcontext -a -t httpd_sys_content_t "/luvlinex(/.*)?"
# restorecon -R /luvlinex
# httpd -t and httpd -D DUMP_VHOSTS 
# systemctl restart httpd.
# firewall-cmd --list-all
# firewall-cmd --permanent --add-service=http # firewall-cmd --reload
# Update the remote /etc/hosts if appropriate


* Deploy a Basic CGI Application # steps required can be read from the Apache documentation, available from the httpd-manual package.
# When the application is installed, navigate to http://localhost/manual page.

* Apache Configuration Changes for CGI Files

conf.modules.d/00-cgi.conf :: LoadModule cgi_module # allow Apache to read CGI files
ScriptAlias /cgi-bin/ "/var/www/cgi-bin"  # To control which directories include so scripts can be found in the http://server1.example.com/cgi-bin/

<Directory "/var/www/cgi-bin">
	AllowOverride None
	Options None
	Require all granted
</Directory>

<Directory "/home/*/public_html"> # make changes to allow CGI scripts outside a ScriptAlias directory to actually be executable by the Apache srv.
	AllowOverride None
	Options ExecCGI      		# supports executable scripts in the noted directory
	AddHandler cgi-script .pl   # associates CGI scripts with files with the .pl extension.
	Require all granted			# grants access to the directory from all users.
</Directory>

# If CGI scripts are required for one of the previously configured virtual hosts set up a diff ScriptAlias and a corresponding <Directory> container
ScriptAlias /cgi-bin/ /srv/vhost1.example.com/cgi-bin/
<Directory "/srv/vhost1.example.com/cgi-bin">
	Options none
	Require all granted
</Directory>

* Set Up a Simple CGI Script in Perl

# Navigate to http://localhost/manual. Under the “How-To / Tutorials” section, click CGI: 
# Dynamic Content. Scroll down to the “Writing a CGI Program” section

#!/usr/bin/perl 
print "Content-type: text/html\n\n"; # /srv/vhost1.example.com/cgi-bin/first.pl
print "Hello, World!"; # chmod 755 first.pl

semanage fcontext -a -t httpd_sys_script_exec_t '/srv/vhost1.example.com/cgi-bin(/.*)?'
elinks http://vhost1.example.com/cgi-bin/first.pl # Hello, world!

“Internal Server Error.”  # Perl script that does not have executable permissions


-------------------------------------------------
CHAPTER XV:  THE SAMBA FILE SERVER
-------------------------------------------------

# In a network of Microsoft Windows computers, file sharing is based on the Common Internet File System (CIFS),
# which was developed from the Server Message Block (SMB) protocol.
# Samba was developed as a freely available SMB server for all Unix-related OS, including Linux, and has been upgraded to support CIFS
# Samba interacts with CIFS so transparently that Microsoft clients cannot tell your Linux server from a genuine Windows server.
# As Microsoft developed SMB into CIFS, the Samba developers have upgraded Samba accordingly

* Samba Services # Main config -> /etc/samba/smb.conf

# Configure Samba to do a number of things on a Microsoft-based network:
# Participate in a Microsoft Windows Workgroup or a domain as a client, member server, or even a PDC.
# Provide user/password and share directory databases locally, either from another Samba server or from a Windows PDC.
# Configure local directories as shared SMB filesystems.

Install Samba Services # Samba packages are not organized in a single package group.

samba # Includes the basic SMB server software for sharing files and printers.
samba-client # Provides the utilities needed to connect to SMB/CIFS shares and printers.
samba-common # Contains common Samba files used by both the client and the server.
samba-dc # Included in the RHEL Server Optional repository; provides integration with Active Directory.
samba-libs # Contains the libraries needed by the other Samba software packages.
samba-python # Contains the Python modules needed by the other Samba software packages.
samba-winbind # Provides the Winbind daemon, which enables Samba to be a member server on MSFT-based domains and supports Win users on Linux.
samba-winbind-krb5-locator # Included in the RHEL Server Optional repo; allows the local Kerberos library to use the same KDC as Samba.
samba-winbind-modules # Provides a client connection to the Winbind daemon via PAM and the Network Service Switch (NSS).

* Samba Background # interoperability between Microsoft Windows and Linux/Unix, MSFT impl of TCP/IP has some nuances:-

NetBIOS Extended User Interface (NetBEUI) # computer hostnames on a LAN | All computer identification requests were made through broadcasts.
SMB/CIFS  # Microsoft needed a solution to route information between networks so SMB was adopted.

Ports, Firewalls, and Samba
# Config stored in /usr/lib/firewalld/services/samba.xml & samba--client.xml
firewall-cmd --permenant --add-service=samba # firewall-cmd --reload  ; On Samba server
firewall-cmd --permenant --add-service=samba-client # reload Samba clients

137/UDP: NetBIOS name service | 138/UDP: NetBIOS datagram service | 139/TCP: NetBIOS session service | 445/TCP: Samba over TCP/IP

* SELinux Booleans for Samba

setsebool -P samba_enable_home_dirs 1 # allow Samba to share local home directories with others on the network.

samba_export_all_ro & samba_export_all_rw  # configure directories to be shared through other services as files have already have 
# file context like httpd_sys_content_t from services like http. So applying samba_share_t is not possible and this the bool helps.

* SELinux File Contexts for Samba

samba_share_t # Samba can only share those files and directories labeled this | chcon -R -t samba_share_t /share
semanage fcontext -a -t samba_share_t '/share(/.*)?' # Perm change
# Not required if the files are labeled with public_content_rw_t or public_content_t and the smbd_anon_write boolean is enabled

* Samba Daemons # All 3 conf. through /etc/samba/smb.conf

(smbd)     # The main Samba service
(nmbd) 	   # The NetBIOS name service
(winbindd) # In addition, some administrators may want to run the Winbind service for user and hostname resolution.
systemctl enable smb nmb winbind # & start

* Samba Server Global Configuration # smb.conf | man smb.conf

testparm # To check syntax | systemctl reload smb to test config change
(;) # semicolon, used to comment out Samba directives | # also comment.
# The smb.conf file can be split into different sections. After the first set of comments, there is another commented block with
# a description of the most important SELinux booleans and file contexts related to Samba.

[global] # section that defines the overall attributes of a server

1. Network-Related Options

workgroup = MYGROUP # workgroup == domain.
server string = Samba Server Version %v # server string directive that follows becomes the comment shown with the NetBIOS name of
# the system in the visible browse list, where Samba substitutes the version number for the %v variable
netbios name = MYSERVER # it can be the same as the hostname used for the system | sbmclient OR MS "net view" will display this.
interfaces = lo eth0 192.168.12.2/24 192.168.13.2/24 # interfaces Samba should listen to.
hosts allow = 127. 192.168.12. 192.168.13. # limit access to the specified net. eg 192.168.12.0/24 and 192.168.13.0/24 networks|hosts deny also

2. Logging Options
log file = /var/log/samba/log.%m # 
max log size = 50 # # maximum size of 50KB per log file, then rotate.

3. Standalone Server Options # sets up security options

security = user # That connections check the local password database. It is appropriate when using as Primary Domain Controller.
security = domain  # Configure this computer as a member server on a domain
security = ads     # to configure a system as a domain member on an Active Directory Services realm
passdb backend = smbpasswd or passdb backend = tdbsam # The smbpasswd database is stored in the local /etc/samba directory
passdb backend = ldapsam # If the LDAP server is located on a remote system
realm = MY_REALM # If you’ve set up security = ads activate the following directive to specify the Active Directory (AD) real

4. Domain Controller Options

domain master = yes # specify the role of the system as the domain master and as the system that receives requests for logins to the domain
domain logons = yes

logon script = %u.bat # logon scripts by computer and users.
logon path = \\%L\Profiles\%u

#scripts that add and delete users, groups, and machine accounts
; add user script = /usr/sbin/useradd "%u" -n -g users
; add group script = /usr/sbin/groupadd "%g"
; add machine script = /usr/sbin/adduser -n -c 
"Workstation (%u)" -M -d /nohome -s /bin/false "%u"
; delete user script = /usr/sbin/userdel "%u"
; delete user from group script = /usr/sbin/userdel "%u" "%g"
; delete group script = /usr/sbin/groupdel "%g"


5. Browse Control Options # controls how a system may be configured as a browse master, which maintains a list of resources on the network.

local master = no # Samba participates in browser elections like any other Microsoft Windows computer, using the specified os level priority
os level = 33
preferred master = yes

6. Name Resolution # MS (WINS) is functionally similar to DNS.

wins support = yes    # the nmbd daemon will enable a WINS server on the local computer OR 
wins server = w.x.y.z # Point to a remote WINS server on the network.
wins proxy = yes      # If WINS not supported enable this to allow Samba to answer resolution queries on behalf of those clients
dns proxy = yes       # If Samba is acting as a WINS server and a NetBIOS name has not been registered

7. Printing Options

load printers = yes
cups options = raw # CUPS sends data to the printer in “raw”
printcap name = /etc/printcap
printcap name = lpstat # System V hosts, which rely on the lpstat

8. Filesystem Options # Conf how MS (DOS) filesystem attributes are stored.

map archive = no # control whether the DOS file archive attribute is mapped to the local file owner execute bit
map hidden = no # control whether DOS hidden files are mapped to the local file world execute bit
map read only = no # controls how the DOS read-only attribute is mapped on Linux
map system = no # If set to yes, supports the mapping of DOS-style system files to the file group execute bit
store dos attributes = yes # Tells Samba to attempt to read DOS attributes from the filesystem-extended attributes,
# rather than mapping DOS attributes to permission bits. This is the default setting:

* Shared Samba Directories # settings for shared directories are organized into stanzas.

Shared Home Directories

[homes] # Samba will read the user’s account record in /etc/passwd to determine the directory to be shared so /home need not specified.
	comment = Home Directories
	browseable = no # prevents the share from being shown when a client searches the servers for available shares
	writable = yes
    guest ok = no # default, this does not allow access to unknown users | hosts allow and hosts deny - as usual to limit host access.

[printers] # Though (/var/spool/samba) is not browsable, the associated printers are browsable by their NetBIOS names

* Domain Logons

[netlogon] # stanza support the configuration of a [netlogon] share for Microsoft Windows workstations
 comment = Network Logon Service
 path = /var/lib/samba/netlogon
 guest ok = yes
 writable = no
 share modes = no

* Workstation Profiles # configures a specific roaming profile share for MSFT workstations.

[Profiles]
  path = /var/lib/samba/profiles
  browseable = no
  guest ok = yes


Group Directories # configures the /home/samba directory to be shared by the group named staff so this common group of users to share it.

[public]
 comment = Public Stuff
 path = /home/samba
 public = yes # A publicly accessible directory that is read only, except for users in the "staff" group who can rw.
 writable = yes
 printable = no
 write list = +staff # +staff or @staff 
 create mask = 0770
 directory mask = 2770 

groupadd # Make sure appropriate users are members of that Linux group, and that those users are also present in the Samba user database.
chcon -R -t samba_share_t /home/samba
semanage fcontext -a -t samba_share_t '/home/samba(/.*)?'

* Other Sample Stanzas

[tmp] # provide a common location where users share downloaded files, all users(public = yes) get write access(read only = no)to this share.
 comment = Temporary file space
 path = /tmp
 read only = no
 public = yes

[fredsdir] # exclusive access to fred's home directory via Samba
 comment = Freds Service
 path = /usr/somewhere/private # usually home.
 valid users = fred
 public = no
 writable = yes
 printable = no

# Some parameters in smb.conf are inverted synonyms, such as writable = yes and read only = no. 
# Specify either one form or the other because they have exactly the same effect

[public] # The only user that is allowed to connect is a guest, without authentication, this defaults to the user named nobody.
 path = /usr/somewhere/else/public
 public = yes
 only guest = yes
 writable = yes
 printable = no


[myshare] # Creates a group directory. Unlike the [public] stanza, this share is private.
 comment = Mary's and Fred's stuff
 path = /usr/somewhere/shared
 valid users = mary fred
 public = no
 writable = yes
 printable = no
 create mask = 0765


* Let Samba Join a Domain


net rpc join -U Administrator # If smb server is not a DC need to configure it as a member of the domain.
net rpc join -S DC -U root # If there is more than one domain available. if successful, it prompts for that user’s password on the remote DC.

* Samba User Database

smbpasswd # set up Samba users , provided by samba-client RPM.

useradd winuser1 -s /sbin/nologin  # create win user on linux
smbpasswd -a winuser1 # setup smb passwd db /etc/samba/smbpasswd OR /var/lib/samba/private/passwd.tdb depending on "passdb backend" in smb.conf
pdbedit -L #  read the list of current users

* Create a Public Share

mkdir /publicshare

#add to smb.conf
[PublicShare]
	comment = Shared Public Directory
	path = /publicshare
	writeable = yes
	browseable = yes
	guest ok = no

hosts allow = .example.com # Give access to all users in the given domain only.
hosts allow = .example.com EXCEPT evil.example.com # Can also use EXCEPT. | or hosts deny = evil.example.com

hosts allow = 192.168.122.
hosts allow = 192.168.122.0/255.255.255.0

chmod 1777 /publicshare # sticky bit restricts the ability to delete or rename a file only to the owner. so "1" used.
chmod 2770 /publicshare # Alternatively, limit directory permissions to members of a group, with the SGID

chcon -R -t samba_share_t /publicshare # SELinux context.
semanage fcontext -a -t samba_share_t '/publicshare(/.*)?'

testparm # Test Changes to /etc/samba/smb.conf

#EXER Configure a Samba Home Directory Share: 2 hosts , 1 server 1 client

# Install and configure Samba to start at boot
# /etc/samba/smb.conf : workgroup -> ensure that the computers on the local network have the same value.
# testparm
# setsebool -P samba_enable_home_dirs on
# smbpasswd -a michael # a corresponding account must already exist in /etc/passwd
# systemctl start smb nmb OR systemctl reload smb nmb
# firewall-cmd --permanent --add-service=samba ; reload         # On SERVER
# firewall-cmd --permanent --add-service=samba-client ; reload  # On CLIENT
# smbclient -L sambaserver -U michael # On the client ensure samba-client RPM is installed and run this.
# mount.cifs //sambaserver/michael /share -o username=michael # On the client ensure cifs-utils RPM is installed and run this
# Bonus: disable the samba_enable_home_dirs boolean and try again. What happens.


* Samba as a Client # 2 types of clients through Samba 1> is an FTP-like client 2> mount command for the SMB and CIFS protocols.
# Samba client commands are available from the samba-client and cifs-utils RPMs.

* Command-Line Tools

smbclient # To browse shared directories from a Linux computer and test connectivity to any SMB host on a Windows/Linux client.
smbclient -L server1.example.com -U donna # -U argument specifies a username on the remote | -L smb server

# Domain=[MYGROUP] OS=[Unix] Server=[Samba 4.1.1] o/p , share available named public
# Sharename 		 Type 		 Comment
# ---------       ----        -------
# public          Disk        Public Stuff
# IPC$            IPC         IPC Service (Samba Server Version 4.1.1)
# OfficePrinter   Printer     Printer in the office
# donna           Disk Home   Directories

$ smbclient //server1.example.com/public -U michael # To browse and copy files, in a similar way to an FTP client

mount.cifs //server1.example.com/public /home/shared -o username=donna # mounts the share named “public” on the local /home/shared dir.
# This command prompts for user donna’s password on the remote server. That password should be part of the Samba user authentication
# database on the server1.example.com system, normally different from the standard Linux authentication database.

* Automated Samba Mounts

/etc/fstab : //server1.example.com/public /home/shared cifs username=donna,password=pass, 0 0

//server1.example.com/public /home/share cifs credentials=/etc/smbdonna 0 0
# cat /etc/smbdonna
username=donna
password=donnaspassword

# EXER Configuring a Samba Share for Group Collaboration 
# groupadd editors
# useradd -s /sbin/nologin -G editors michael
# useradd -s /sbin/nologin -G editors alex
# smbpasswd -a michael
# smbpasswd -a alex

# mkdir /editors
# chgrp editors /editors
# chmod 2770 /editors

# chcon -R -t samba_share_t /editors
# semanage fcontext -a -t samba_share_t '/editors(/.*)?'

# /etc/samba/smb.conf
# [Editors]
#	comment = shared directory for McGraw-Hill editors
#	path = /editors
#	valid users = @editors
#	writable = yes

# firewall-cmd --list-all
# systemctl reload smb nmb

# smbclient //server1.example.com/Editors -U michael # On a different machine
# mkdir /mnt/alex
# mount -t cifs -o username=alex //server1/Editors /mnt/alex
# touch /mnt/alex/testfile

# create another Samba user named “evil.” Try remounting the share as user evil. What happens?

* Multiuser Samba Mounts

# When mounting a Samba share via the mount.cifs command as root, need to specify the credentials of a valid Samba account that has access 
# permissions to the share. In a multiuser environment, this solution is not ideal. That's because whenever a file is created on the Samba 
# share, that file is owned by the user specified with the mount command.

$ cifscreds add server1.example.com # The cifscreds tool, included with the cifs-utils RPM package, serves this purpose.
# The command adds a user’s credentials to the kernel keyring, as shown here:

* Samba Troubleshooting

testparm :
# Some parameters don’t work with each other. For example, the following message in the testparm output highlights two incompatible directive.
# ERROR: both 'wins support = true' and 'wins server = <server list>' cannot be set in the smb.conf file. nmbd will abort with this setting

samba_enable_home_dirs # Sometimes problems may seem more annoying. For example, if you mount a remote home directory and no files show up 
# in that directory, it could mean that the SELinux samba_enable_home_dirs boolean has not been enabled. 
samba_share_t #If you mount a remote directory other than a user home directory, it could mean that the directory and associated 
# files are not properly labeled with the samba_share_t file context type.

* Local Log File Checks # /var/log/messages file, or /var/log/samba dir | eg./var/log/messages::cifs_mount failed” or NT_STATUS_LOGON_FAILURE

journalctl -u smb -u nmb

/var/log/samba # The log files are classified by the host or IP of the client that connects to the server. | log.smbd, log.nmbd, log.winbindd
# eg. log.127.0.0.1 log file : 127.0.0.1 (ipv4:127.0.0.1:44218) connect to service michael as user michael (uid=1001, gid=1001) (pid 23800)


-----------------------------------------------
CHAPTER XVI :  NFS SECURED WITH KERBEROS
-----------------------------------------------
# A default installation of RHEL 7 includes an NFS client, which supports connections to NFS servers.
# If used in conjunction with Kerberos, NFS can authenticate access to network shares and provide data encryption.

/etc/exports # /etc/exports.d OR file in this dir. To create NFS shares

Enhance security with # A properly configured firewall | TCP Wrappers | SELinux | Kerberos authentication and encryption
NFS Options for RHEL 7 # NFSv4, no need to set up Remote Procedure Call (RPC) communication with the rpcbind package.

yum group install "File and Storage Server" #  Basic NFS Installation, includes packages for Samba, CIFS, and iSCSI target support.
yum -y install nfs-utils # The only package required to set up an NFS server or client is this.
# Addn packages (optional)
nfs4-acl-tools  # retrieve and edit access lists on NFS shares.
portreserve # the successor to portmap for NFS communication. Prevents NFS from taking ports needed by other services.
quota  # Provides quota support for shared NFS directories.
rpcbind  # Includes RPC communication support for different NFS channels.

* NFS Server Configuration # export a fs and then mount that filesystem from a remote client.

NFS Services

nfs-server.service # Service unit for the NFS server; refers /etc/sysconfig/nfs for basic configuration.
nfs-secure-server.service # Starts the rpc.svcgssd daemon providing Kerberos authentication and encryption
nfs-secure.service  # Starts the rpc.gssd daemon, which negotiates Kerberos authentication and encryption between an NFS client and server
nfs-idmap.service # Runs rpc.idmapd daemon, which translates user and group IDs into names
nfs-lock.service  # Needed by NFSv3. Starts the rpc.statd daemon, which provides locks and the status for files currently in use.
nfs-mountd.service # Needed by NFSv3 Runs the rpc.mountd NFS mount daemon
nfs-rquotad.service # Starts the rpc.rquotad daemon, which provides filesystem quota services to NFS shares.
rpcbind.service # Needed by NFSv3, Executes the rpcbind daemon, which converts RPC program numbers into addresses.

systemctl start nfs-server # To bring up an NFS server just run this, given the dependencies the listed services above are auto started.
systemctl enable nfs-server

nfs-secure-server && nfs-secure # To enable Kerberos support for NFS

NFS Control Commands and Files # mount mount.nfs mount.nfsv4 mount -t nfs etc
exportfs #The exportfs command can be used to manage directories shared through and configured in the /etc/exports file.
nfsiostat # A statistics command for input/output rates based on an existing mount point. Uses information from the /proc/self/mountstats file.
nfsstat # A statistics command for client/server activity based on an existing mount point. Uses information from the /proc/self/mountstats file.
showmount # The command most closely associated with a display of shared NFS directories, locally and remotely

ACL related commands from nfs4-acl-tools # set nfs4_setfacl), edit (nfs4_editfacl), and list (nfs4_getfacl) the current ACLs of specified files

nfs4_getfacl /home 
# o/p 
# A::OWNER@:rwatTcCy   # Allow (A) or Deny (D) access to the file owner (OWNER, GROUP, or EVERYONE)
# A::GROUP@:tcy        # 
# A::EVERYONE@:tcy

nfs4_setfacl -e filename  # modify these ACLs by allowing editing of current permissions in a text editor.

nfs4_setfacl -e /tmp/michael/filename.txt # deleted the append permissions for the owner of file
nfs4_getfacl # o/p D::OWNER@:wa A::OWNER@:rtTcCy

* Configure NFS for Basic Operation

/etc/exports # Add nfs fs to this dir
exportfs -a  # export the directories configured in exports file. During boot nfs-server runs exportsfs -r (reading same file) to mount.
# EG.
# /pub tester1.example.com(rw,sync) *(ro,sync)			# exported to the tester1 rw , rest all ro
# /home *.example.com(rw,async) 172.16.10.0/24(ro)		# exported rw to all clients on the example.com net, ro to that network.
# /tftp nodisk.example.net(rw,no_root_squash,sync)		# exported with full rw permissions (even for root users) to the nodisk .example.net
# split the NFS in multiple files with a .exports extension eg pub.exports, home.exports, and tftp.exports within the /etc/exports.d dir.

NFS /etc/exports General Options # async hide mp rw ro sync 
NFS /etc/exports Security Options # all_squash anongid=groupid anonuid=userid insecure no_root_squash sec=value (krb5, krb5i, and krb5p.)
exportfs -ua # temporarily un-export all directories first , when modifying , adding or removing share.

exportfs -a # exports (or un-exports, in combination with -u) all directories
exportfs -r # re-exports all directories by synchronizing the list of shares and removing those that have been deleted from the /etc/exports

showmount -e server1.example.com # Looks for the list of exported NFS directories from the server1.

* Fixed Ports in /etc/sysconfig/nfs

firewall-cmd --permanent --add-service=nfs # firewall-cmd --reload # NFS server to allow inbound connections
firewall-cmd --permanent --add-service=nfs --add-service=rpc-bind --add-service=mountd # supported services on NFSv3 

systemctl start nfs-server
rpcinfo -p # lists all communication channels associated with RPC.
# program vers proto port service
# 100000 4 tcp 111 portmapper
# status, mountd, nfs, lockmgr...snip 

* Make NFS Work with SELinux

nfs_t 			    # Associated with NFS shares that are exported read-only or read-write.
public_content_ro_t # Associated with NFS shares that are exported read-only
public_content_rw_t # Associated with NFS shares that are exported read-write. Requires the nfsd_anon_write boolean to be set.
var_lib_nfs_t # Ass. with dynamic files in the /var/lib/nfs dir. Files in this dir are updated as shares are exported and mounted by clients.
nfsd_exec_t # Assigned to system executable files such as rpc.mountd and rpc.nfsd in the /usr/sbin directory.
# Closely related are the rpcd_exec_t and gssd_exec_t file types for services associated with RPCs and communications with Kerberos servers.

* Booleans are associated with making NFS work with SELinux in targeted mode # some imp ones:

httpd_use_nfs # Supports access by the Apache web server to shared NFS shares
ftpd_use_nfs # Allows the use of shared NFS directories by FTP servers.
use_nfs_home_dirs # Enables the mounting of /home from a remote NFS dirs.
nfsd_anon_write # Allows NFS servers to modify public files. Files must labeled with the public_content_rw_t type.
samba_share_nfs # Allows Samba to export NFS-mounted filesystems

setsebool -P ftpd_use_nfs 1 # To set these directives.

* Quirks and Limitations of NFS:

Statelessness (v3): # the NFS client normally contacts rpc.mountd on the server which handles mount requests
					# The stateless protocol allows the NFS client to wait if the NFS server ever is unavailable - forever
					# During the wait, any process that looks for a file on the mounted NFS share will hang | unless LAZY MOUNT IS USED umount -l
					# When a file is opened through a share, it may be “locked out” from other users.
					# When an NFS server is rebooted, handling the locked file can be difficult.
Root Squash # Prevents root users on an NFS client from gaining root access to a share on an NFS server ; client root is mapped to the nfsnobody
Inverse DNS Pointers # NFS server looks up the client’s IP address to find its hostname which requires a reverse lookup.
File Locking # Multiple NFS clients can be set up to mount the same exported dirs, so locking manages concurrent access.
Performance Tips # RPCNFSDCOUNT in /etc/sysconfig/nfs to add more NFS processes | NFS write perf can be slow. use async if data loss acceptable
NFS Security Directives # potential security problems and shouldnt be used in hostile env. (such as on a server directly exposed to the Internet

Shortcomings and Risks:
Authentication # NFS relies on the host to report user and group IDs, risk is addressed by NFSv4 with Kerberos.
Privacy # NFSv4 with the support of Kerberos can provide encrypted communications.
rpcbind infrastructure # Both the NFSv3 client and server depend on the RPC portmap daemon which had security holes.

* Security Tips

Options for Host-Based Security # based primarily on the systems allowed to access a share in the /etc/exports + limits based on firewall rules.
Options for User-Based Security # 

# EXER NFS : set up as an NFS server, the other as an NFS client
# ON SERVER
# setup a group 
# mkdir /MIS ; chgrp group /MIS ; setgid bit on it
# install nfs-utils RPM
# systemctl start nfs-server ; enable 
# Update the /etc/exports ; exportfs -a
# Enable nfs_export_all_ro and nfs_export_all_rw boolean
# firewall-cmd --permanent --add-service=nfs # firewall-cmd --reload
# ON CLIENT
# install nfs-utils RPM
# mkdir /mnt/MIS
# Mount the shared NFS directory on /mnt/MIS
# List all exported shares from the server
# Make this a permanent mount in the /etc/fstab
# Other tests like stop nfs server service.

* Test an NFS Client | NFS Mount Options

showmount -e <NFS SERVER> # check exported shares from NFS client (showmount localhost - to check on srv)[mount.nfs 192.168.122.50:/share /remnt]
nfsserv:/homenfs /nfs/home nfs soft,timeo=100 0 0 # Configure NFS in /etc/fstab

* Diskless Clients # Use DHCP and TFTP servers to boot the system from a network boot server, they use NFS to access fs like /home in rw mode.

/var/lib/nfs :: etab & rmtab  # current status of NFS services is in here.
# etab Includes a full description of exported directories, including default options
# rmtab Specifies the state of shared directories currently mounted
/proc/fs/nfsd  #  /proc/fs/nfsd/versions  contains -2 +3 +4 +4.1 -4.2 ie supported and unsupported versions.


* NFS with Kerberos # One reason why NFS was considered insecure is that by default, it trusts the UID and GID sent by a client.
# assumes that you have set up a Kerberos KDC and that clients have joined the Kerberos realm

* Kerberos-Enabled NFS Services

systemctl start nfs-server        # ON SERVER
systemctl start nfs-secure-server # Provides Kerberos-based authn and encryption for an NFS server through the rpc.svcgssd daemon | ADDITIONAL
								  # ON CLIENT
systemctl start nfs-secure 		  # Provides Kerberos authentication and encryption services to an NFS client via the rpc.gssd daemon ADDITIONAL

* Configure NFS Exports with Kerberos

/nfs-share *.example.com(rw,sec=sys:krb5:krb5p)
/nfs-share *.example.com(rw,sec=krb5p) # ensures that clients in the example.com domain mount the nfs-share directory with Kerb. authn.

sys   # Trusts the UID/GID provided by clients to determine file access permission. Enabled by default when no sec= option is specified.
krb5  # Verifies the UID/GID provided by clients using Kerberos authentication.
krb5i # Has the same effect as the krb5 option, but in addition provides strong communication integrity.
krb5p # Has the same effect as the krb5i option, but in addition provides encryption services.

* Configure NFS Clients with Kerberos

mount -t nfs -o sec=krb5 192.168.122.50:/nfs-share /mnt 
/etc/fstab : 192.168.122.50:/nfs-share /mnt nfs soft,sec=krb5p 0 0

# Exercise : Prepare a System for NFS Secured with Kerberos
# We assume that you have installed a Kerberos KDC and configured server1.example.com for Kerberos authentication
# Create host principals for the NFS server (server1.example.com) and all clients (such as tester1.example.com):
# kadmin.local : addprinc -randkey host/server1.example.com
# kadmin.local : addprinc -randkey host/tester1.example.com
# kadmin.local: addprinc -randkey nfs/server1.example.com
# kadmin.local: addprinc -randkey nfs/tester1.example.com
# kadmin.local: ktadd -k /tmp/server1.keytab nfs/server1.example.com
# kadmin.local: ktadd -k /tmp/tester1.keytab nfs/server1.example.com
# scp /tmp/server1.keytab server1.example.com:/etc/krb5.keytab
# scp /tmp/tester1.keytab tester1.example.com:/etc/krb5.keytab
# Copy the /etc/krb5.conf file from the KDC to all NFS servers and clients:
# scp /etc/krb5.conf server1.example.com:/etc/krb5.conf
# scp /etc/krb5.conf tester1.example.com:/etc/krb5.conf

* Configure a Kerberos-Enabled NFS Share

rpm -q nfs-utils # NFS server is installed on server1.example.com
systemctl start nfs-server nfs-secure-server # also enable
mkdir /nfs-secure
echo "/nfs-secure *(rw,sec=krb5p)" >> /etc/exports
exportfs -r
firewall-cmd --list-all
firewall-cmd --permanent --add-service=nfs # firewall-cmd --reload
# On the tester1.example.com client, ensure that the nfs-utils RPM package is installed
systemctl start nfs-secure # systemctl enable nfs-secure
mkdir /mnt/nfs
/etc/fstab : 192.168.122.50:/nfs-secure /mnt/nfs nfs sec=krb5p 0 0
mount -a


---------------------------------------------
CHAPTER XVII : THE MARIADB SERVER
---------------------------------------------

RDBMS # provide a standardized method to organize persistent data in a structured way.| with support of SQL
After MySQL was acquired by Oracle, Red Hat moved to MariaDB, a community-developed fork of MySQL [ PostgreSQL also available with RHEL ]

MariaDB Installation

mariadb-server # installs mariadb-libs and mariadb as dependencies, 
# These packages include all files needed to get a working MariaDB installation, such as the server itself and all Perl libraries/helper scripts
(mysqld) # Server daemon runs on default TCP port 3306 | ss tupan | grep 3306
(mysql) # the MariaDB client script and service

yum -y install mariadb-server # installs the MariaDB server, the client, and over 30 Perl modules.
systemctl start mariadb # systemctl enable mariadb | mysql_install_db:first time db starts,writes some standard tables to the internal “mysql” db
/var/log/mariadb/mariadb.log  # log file

/lib/systemd/system/mariadb.service :: TimeoutSec=300 # limits the amount of time for the server to start up to 300 seconds.

mysql # To confirm that MariaDB is operational, connect with the mysql client
MariaDB [(none)] > # o/p

mysql Command Option
-h # Hostname/FQDN of the MariaDB server | default - localhost
-p # Password | def - Try passwordless authentication
-P # Custom TCP port number  | def - 3306
-u # MariaDB username | default - Current Linux username

Initial Configuration 

/etc/my.cnf  # By default, it contains two sections: 
[mysqld] # has datadir directive, which specifies the location of the data | socket directive points to the location of the socket file.
[mysqld_safe] # defines the locations of the log and (PID) files for mysqld_safe, a wrapper script that monitors the health of the mysqld
# includedir directive at the end of the my.cnf file to include conf. from /etc/my.cnf.d

mysql_secure_installation # improve the security of the default conf. After starting MariaDB for the first time, run as the Linux root user.

# EXERCISE # Install and secure MariaDB
yum -y install mariadb-server
systemctl start mariadb
systemctl enable mariadb

mysql_secure_installation
[...]
# Enter current password for root (enter for none):
# OK, successfully used password, moving on...
# Set root password? [Y/n] y ..snip 
# Remove anonymous users? [Y/n] y
# Disallow root login remotely? [Y/n] y
# Remove test database and access to it? [Y/n] n
# Reload privilege tables now? [Y/n] y

Run MariaDB on a Nonstandard TCP Port # default, MariaDB listens to TCP port 3306

Edit /etc/my.cnf and add directive port=<NUM>
[mysqld]
port=3307

firewall-cmd --permanent --add-port=3307/tcp # firewall-cmd -–reload

semanage port -a -t mysqld_port_t -p tcp 3307
semanage port -l | grep mysqld
# o/p mysqld_port_t tcp 3307, 1186, 3306, 63132-63164

systemctl restart mariadb

mysql -u root -h 127.0.0.1 -P 3307 -p # Connect to the server on the new port:
# Enter password:
# MariaDB [(none)]>

DBMS # Database Concepts | Data stored in tables, with each column representing an attribute of the data, and each row representing a record.
	 # The structure and organization of a database into different tables and columns is referred to as the schema.

Database       # A collection of related tables 
Table  		   # A data structure in which data is organized in columns and rows
Row or record  # A single item inside a table, containing the data required for that schema
Column 		   # An attribute of a record, belonging to a certain data type
Schema 		   # A specification of the properties of all data in a database
SQL command    # A human-readable command to manage databases, as well as add, remove, or retrieve data, in one or more tables


MariaDB [(none)]> SHOW DATABASES; 

mysql -p 								 # Connect to MariaDB using the mysql client and password
MariaDB [(none)]> SHOW DATABASES; 		 # List the currently installed databases.
MariaDB [(none)]> CREATE DATABASE myapp; 
MariaDB [(none)]> USE mysql; 		     # Always tell the MariaDB client that you are working in a given database with the USE command.
MariaDB [(none)]> DROP DATABASE test;    # Remove a databases.

* Working with Tables

Types of indexes # : unique indexes created with the PRIMARY KEY keyword (something unique like ID number) and secondary indexes.

CREATE TABLE table_name (
col_name1 INT|FLOAT|VARCHAR|TEXT|BLOB|DATETIME [NOT NULL|AUTO_INCREMENT], # defines each column in the table, identified by a name and a type
col_name2 INT|FLOAT|VARCHAR|TEXT|BLOB|DATETIME [NOT NULL|AUTO_INCREMENT], # -do- 
.. # NOT NULL:prevents entries in the column from taking an undefined value|AUTO_INCREMENT:inserts new unique no. when a new record is added
PRIMARY KEY (col_name1)
);

# SUMMARY

CREATE DATABASE db_name 		# Creates the database db_name
DROP DATABASE db_name 			# Deletes the database db_name
SHOW DATABASES 				    # Lists all databases
USE db_name 					# The next SQL commands will have an effect on the db_name database
CREATE TABLE table_name (...)   # Creates the table table_name
DROP TABLE table_name 			# Deletes the table table_name
SHOW TABLES 					# Lists all tables in the current database
DESCRIBE table_name 			# Displays the schema of the table table_name

# EXERCISE Create a table:

CREATE DATABASE myapp;
USE myapp;

CREATE TABLE widgets (
	id INT AUTO_INCREMENT,
	name VARCHAR (255),
	PRIMARY KEY (id)
);

SHOW TABLES;  # widgets 
DESC widgets; # show the full schema of the table

* Simple SQL Queries # retrieve and insert data: INSERT, SELECT, UPDATE, and DELETE
# INSERT
INSERT INTO table_name (field1, field2) VALUES ('a', 'b');
MariaDB [myapp]> INSERT INTO widgets (id, name) VALUES (1, "widget A");
MariaDB [myapp]> INSERT INTO widgets (name) VALUES ("widget B"); # Since the id column is defined AUTO_INCREMENT id field need not be specified
MariaDB [myapp]> INSERT INTO widgets (id, name) VALUES (2, "widget C"); # ERROR 1062 (23000): Duplicate entry '2' for key 'PRIMARY'
# SELECT
SELECT field1, field2 FROM table_name [WHERE field2 = "value"];
MariaDB [myapp]> SELECT id, name FROM widgets;
MariaDB [myapp]> SELECT * FROM widgets; 
MariaDB [myapp]> SELECT name FROM widgets WHERE id=2; 
MariaDB [myapp]> SELECT * FROM widgets WHERE id<>2;  # ID is not equal to the value “2”: | = , <> , > , < ,>= , <= # other operators with WHERE
# LIKE - Searches for a pattern—for eg, WHERE name LIKE “pattern” |IN - Lists all possible values for a field—for example, WHERE id IN (1,2,4)

# DELETE
DELETE FROM tablename WHERE field1 = "value";
MariaDB [myapp]> DELETE FROM widgets WHERE id=1; # remove the row from the widgets table that has a value of “1”
# UPDATE
UPDATE table_name SET field1="value" WHERE field2="value";
UPDATE widgets SET name='Widget with a new name' WHERE id=2;

# EXER Practice by importing a freely available test database to provide sufficient data to be able to explore SQL queries.

mysql –u root -p
MariaDB [(none)]> CREATE DATABASE employees; # then exit to shell
tar xvfj employees_db-full-1.0.6.tar.bz2
cd employees_db
cat employees.sql | mysql -u root -p employees
mysql -u root -p
MariaDB [(employees)]> USE employees;
MariaDB [(employees)]> SHOW TABLES; # op dept, employees, dept_emp, titles, etc
MariaDB [(employees)]> DESCRIBE employees; # get schema
MariaDB [(employees)]> SELECT * FROM employees;
MariaDB [(employees)]> SELECT * FROM salaries ORDER BY salary DESC LIMIT 5; # search for the employee with the highest salary.
MariaDB [(employees)]> SELECT * FROM employees where emp_no='1234'; # 
SELECT * FROM employees NATURAL JOIN salaries ORDER BY salary DESC LIMIT 1; # To combine data from multiple tables, use a SQL join clause

* Secure MariaDB # Ensure that access is prohibited to all other hosts, except trusted remote apps like web service that need to connect.

# Host-Based Security : Through /etc/my.cnf
skip-networking # Prevents MariaDB from listening on any TCP connection (local system sockets not affected)
bind-address 	# Allows MariaDB to listen to a specific IP address. 0.0.0.0 / :: (listens for traffic on all IPv4/IPv6)

# rich rule that allows connections only from the host with IP address 192.168.122.1:
firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=192.168.122.1 service name=mysql accept' # + firewall-cmd --reload
firewall-cmd --permanent --add-service=mysql # firewall-cmd --reload

# User-Based Security :
mysql –u myuser –pchangeme –P 3307 –h 192.168.122.1 myapp # no space between the -p and password.

* Managing MariaDB Users

MariaDB [(none)]> USE mysql;
MariaDB [mysql]> SELECT user, host from mysql.user; # To list the current users.

CREATE USER appuser@'192.168.122.1' IDENTIFIED BY 'changeme'; # creates a user named “appuser” that can connect only from the host 192.168.122.1

* Managing User Privileges

SHOW GRANTS # displays the grants of the currently connected user.
# GRANT statement is applied either globally (*.*), to a given database (db_name.*), or to a given table (db_name.table_name). 
GRANT #  add more privileges.
REVOKE # To revoke a privilege.

MariaDB [(none)]> CREATE USER appowner@'%' IDENTIFIED BY 'password123';  # any host ('%')
MariaDB [(none)]> GRANT ALL PRIVILEGES ON myapp.* TO appowner@'%'; # GRANT ALL PRIVILEGES ON myapp.* TO appowner@'%' -> IDENTIFIED BY 'pasrd123';


MariaDB stores privileges internally in a database called “mysql.

MariaDB [(none)]> FLUSH PRIVILEGES; #  MariaDB does not implement these changes until you “flush” these privileges
# Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> DROP USER appowner; # To delete a MariaDB user.

# EXERCISE : create two MariaDB users:
# apprw : user identified by the password “pass123” and has read, write, update, and delete permissions to all the tables in the myapp database.
# appro: identified by the password “pass456” and has read permissions to all the tables of the myapp database, can log in only from the localhost

mysql –u root -p

MariaDB [(none)]> GRANT SELECT, INSERT, UPDATE, DELETE ON myapp.* -> TO apprw@'%' IDENTIFIED BY 'pass123'; # Create the apprw user

MariaDB [(none)]> GRANT SELECT ON myapp.* TO appro@'127.0.0.1' IDENTIFIED -> BY 'pass456'; # Create the appro user:
MariaDB [(none)]> GRANT SELECT ON myapp.* TO appro@'localhost';

MariaDB [(none)]> FLUSH PRIVILEGES; # Apply the new privileges: 

mysql -u appro -h localhost -ppass456 myapp
MariaDB [myapp]> SELECT * from widgets;
MariaDB [myapp]> INSERT INTO widgets (name) VALUES ("test widget"); # works with rw user not with ro user.

* Database Backup and Recovery

mysqldump # converts the entire contents of one or more tables or databases into SQL statements.
		  # mysqldump command outputs SQL statements to the standard output
#BACKUP AND RESTORE TABLES
[root@server1 ~]# mysqldump -u appowner -p myapp widgets > /tmp/widgets.sql  # save the content of the widgets table created earlier.

# Import this backup into a database called myapp_restored, take the following three steps:

MariaDB [(none)]> CREATE DATABASE myapp_restored;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON myapp_restored.* TO appowner@'%';
MariaDB [(none)]> USE myapp_restored;

MariaDB [(none)]> SOURCE /tmp/widgets.sql
# OR
cat /tmp/widgets.sql | mysql -u appowner -p myapp_restored

#BACKUP AND RESTORE DATABASES

mysqldump -u root -p employees > /tmp/employees.sql # creates a full backup of the employee database
mysqldump --all-databases -u root -p > /tmp/full-backup.sql # back up all databases in your MariaDB system 

* Back Up with a Dump of the Data to a Text File

MariaDB [employees]> SELECT emp_no, first_name, last_name FROM employees -> INTO OUTFILE '/tmp/employees.data';

mysql employees -e "SELECT emp_no, first_name, last_name FROM employees" > /tmp/employees.data







































	