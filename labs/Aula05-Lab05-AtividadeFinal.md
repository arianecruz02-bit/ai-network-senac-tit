senac@ctlinux01:~$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.4 LTS
Release:        24.04
Codename:       noble
senac@ctlinux01:~$ cat /etc/os-release
PRETTY_NAME="Ubuntu 24.04.4 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04.4 LTS (Noble Numbat)"
VERSION_CODENAME=noble
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"        
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=noble
LOGO=ubuntu-logo
senac@ctlinux01:~$ uname -a
Linux ctlinux01 6.8.0-106-generic #106-Ubuntu SMP PREEMPT_DYNAMIC Fri Mar  6 07:58:08 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
senac@ctlinux01:~$ uptime

 23:58:30 up  1:13,  3 users,  load average: 0.00, 0.00, 0.00
senac@ctlinux01:~$ free -m

               total        used        free      shared  buff/cache   available
Mem:            3915         517        2506           1        1116        3398
Swap:           3914           0        3914
senac@ctlinux01:~$ lsblk
NAME                   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda                      8:0    0   50G  0 disk
├─sda1                   8:1    0    1M  0 part
├─sda2                   8:2    0    2G  0 part /boot      
└─sda3                   8:3    0   48G  0 part
  └─ubuntu--vg-ubuntu--lv
                       252:0    0   48G  0 lvm  /
sr0                     11:0    1 1024M  0 rom
senac@ctlinux01:~$ df -h
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              392M  1.2M  391M   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv   47G  8.5G   37G  19% / 
tmpfs                              2.0G     0  2.0G   0% /dev/shm
tmpfs                              5.0M     0  5.0M   0% /run/lock
/dev/sda2                          2.0G  198M  1.6G  11% /boot
tmpfs                              392M   12K  392M   1% /run/user/1000
senac@ctlinux01:~$ hostnamectl
 Static hostname: ctlinux01
       Icon name: computer-vm
         Chassis: vm 🖴
      Machine ID: 05c2865e767d44c4870777b482ba0652
         Boot ID: dc90d7ccf463476787419349effa46bf
  Virtualization: oracle
Operating System: Ubuntu 24.04.4 LTS
          Kernel: Linux 6.8.0-106-generic
    Architecture: x86-64
 Hardware Vendor: innotek GmbH
  Hardware Model: VirtualBox
Firmware Version: VirtualBox
   Firmware Date: Fri 2006-12-01
    Firmware Age: 19y 4month 1w                   
senac@ctlinux01:~$ ip address show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00  
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:8d:8d:da brd ff:ff:ff:ff:ff:ff     
    inet 10.24.82.245/24 brd 10.24.82.255 scope global enp0s3
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe8d:8dda/64 scope link
       valid_lft forever preferred_lft forever
3: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether b6:c8:8a:5c:1c:99 brd ff:ff:ff:ff:ff:ff     
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::b4c8:8aff:fe5c:1c99/64 scope link
       valid_lft forever preferred_lft forever
4: vethcf6b4b1@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default    
    link/ether 56:e6:6e:83:b8:8a brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::54e6:6eff:fe83:b88a/64 scope link
       valid_lft forever preferred_lft forever
senac@ctlinux01:~$ ip route show
default via 10.24.82.1 dev enp0s3 proto static 
10.24.82.0/24 dev enp0s3 proto kernel scope link src 10.24.82.245
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1
senac@ctlinux01:~$ resolvectl
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS
                    DNSSEC=no/unsupported
  resolv.conf mode: stub

Link 2 (enp0s3)
    Current Scopes: DNS
         Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS
                    DNSSEC=no/unsupported
       DNS Servers: 8.8.8.8 8.8.4.4

Link 3 (docker0)
    Current Scopes: none
         Protocols: -DefaultRoute -LLMNR -mDNS -DNSOverTLS 
                    DNSSEC=no/unsupported

Link 4 (vethcf6b4b1)
    Current Scopes: none
         Protocols: -DefaultRoute -LLMNR -mDNS -DNSOverTLS 
                    DNSSEC=no/unsupported

senac@ctlinux01:~$ resolvectl
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS
                    DNSSEC=no/unsupported
  resolv.conf mode: stub

Link 2 (enp0s3)
    Current Scopes: DNS
         Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS 
                    DNSSEC=no/unsupported
       DNS Servers: 8.8.8.8 8.8.4.4

Link 3 (docker0)
    Current Scopes: none
         Protocols: -DefaultRoute -LLMNR -mDNS -DNSOverTLS 
                    DNSSEC=no/unsupported

Link 4 (vethcf6b4b1)
    Current Scopes: none
         Protocols: -DefaultRoute -LLMNR -mDNS -DNSOverTLS 
                    DNSSEC=no/unsupported
 ESCOC


oute -LLMNR -mDNS -DNSOverTLS
/unsupported
.8.4.4



oute -LLMNR -mDNS -DNSOverTLS
/unsupported



oute -LLMNR -mDNS -DNSOverTLS
/unsupported

senac@ctlinux01:~$ ss -tln

State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
LISTEN 0      4096         0.0.0.0:9000       0.0.0.0:*    

LISTEN 0      4096         0.0.0.0:22         0.0.0.0:*    

LISTEN 0      4096      127.0.0.54:53         0.0.0.0:*    

LISTEN 0      4096   127.0.0.53%lo:53         0.0.0.0:*    

LISTEN 0      4096            [::]:9000          [::]:*    

senac@ctlinux01:~$ systemctl list-units --type=service --state=running
  UNIT                        LOAD   ACTIVE SUB     DESCRI>
  containerd.service          loaded active running contai>
  cron.service                loaded active running Regula>
  dbus.service                loaded active running D-Bus >
  docker.service              loaded active running Docker>
  getty@tty1.service          loaded active running Getty >
  ModemManager.service        loaded active running Modem >
  multipathd.service          loaded active running Device>
  polkit.service              loaded active running Author>
  portainer.service           loaded active running Portai>
  rsyslog.service             loaded active running System>
  ssh.service                 loaded active running OpenBS>
  systemd-journald.service    loaded active running Journa>
  systemd-logind.service      loaded active running User L>
  systemd-networkd.service    loaded active running Networ>
  systemd-resolved.service    loaded active running Networ>
senac@ctlinux01:~$ sudo apt update
[sudo] password for senac: 
Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
Hit:2 https://download.docker.com/linux/ubuntu noble InRelease
Hit:3 http://archive.ubuntu.com/ubuntu noble-updates InRelease
Hit:4 http://security.ubuntu.com/ubuntu noble-security InRelease
Hit:5 http://archive.ubuntu.com/ubuntu noble-backports InRelease
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
56 packages can be upgraded. Run 'apt list --upgradable' to see them.
senac@ctlinux01:~$ apt list --upgradable
Listing... Done
bind9-dnsutils/noble-updates,noble-security 1:9.18.39-0ubuntu0.24.04.3 amd64 [upgradable from: 1:9.18.39-0ubuntu0.24.04.2]
bind9-host/noble-updates,noble-security 1:9.18.39-0ubuntu0.24.04.3 amd64 [upgradable from: 1:9.18.39-0ubuntu0.24.04.2]
bind9-libs/noble-updates,noble-security 1:9.18.39-0ubuntu0.24.04.3 amd64 [upgradable from: 1:9.18.39-0ubuntu0.24.04.2]
binutils-common/noble-updates 2.42-4ubuntu2.10 amd64 [upgradable from: 2.42-4ubuntu2.8]
binutils-x86-64-linux-gnu/noble-updates 2.42-4ubuntu2.10 amd64 [upgradable from: 2.42-4ubuntu2.8]
binutils/noble-updates 2.42-4ubuntu2.10 amd64 [upgradable from: 2.42-4ubuntu2.8]
containerd.io/noble 2.2.2-1~ubuntu.24.04~noble amd64 [upgradable from: 2.2.1-1~ubuntu.24.04~noble]
coreutils/noble-updates 9.4-3ubuntu6.2 amd64 [upgradable from: 9.4-3ubuntu6.1]
docker-buildx-plugin/noble 0.33.0-1~ubuntu.24.04~noble amd64 [upgradable from: 0.31.1-1~ubuntu.24.04~noble]
docker-ce-cli/noble 5:29.4.0-1~ubuntu.24.04~noble amd64 [upgradable from: 5:29.2.1-1~ubuntu.24.04~noble]
docker-ce-rootless-extras/noble 5:29.4.0-1~ubuntu.24.04~noble amd64 [upgradable from: 5:29.2.1-1~ubuntu.24.04~noble]  
docker-ce/noble 5:29.4.0-1~ubuntu.24.04~noble amd64 [upgradable from: 5:29.2.1-1~ubuntu.24.04~noble]
docker-compose-plugin/noble 5.1.1-1~ubuntu.24.04~noble amd64 [upgradable from: 5.1.0-1~ubuntu.24.04~noble]
fwupd/noble-updates 1.9.34-0ubuntu1~24.04.1 amd64 [upgradable from: 1.9.33-0ubuntu1~24.04.1ubuntu1]
libarchive13t64/noble-updates,noble-security 3.7.2-2ubuntu0.6 amd64 [upgradable from: 3.7.2-2ubuntu0.5]
libbinutils/noble-updates 2.42-4ubuntu2.10 amd64 [upgradable from: 2.42-4ubuntu2.8]
libctf-nobfd0/noble-updates 2.42-4ubuntu2.10 amd64 [upgradable from: 2.42-4ubuntu2.8]
libctf0/noble-updates 2.42-4ubuntu2.10 amd64 [upgradable from: 2.42-4ubuntu2.8]
libfwupd2/noble-updates 1.9.34-0ubuntu1~24.04.1 amd64 [upgradable from: 1.9.33-0ubuntu1~24.04.1ubuntu1]
libgprofng0/noble-updates 2.42-4ubuntu2.10 amd64 [upgradable from: 2.42-4ubuntu2.8]
libnetplan1/noble-updates 1.1.2-8ubuntu1~24.04.2 amd64 [upgradable from: 1.1.2-8ubuntu1~24.04.1]
libnftables1/noble-updates 1.0.9-1ubuntu0.1 amd64 [upgradable from: 1.0.9-1build1]
libnss-systemd/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
libpam-systemd/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
libsframe1/noble-updates 2.42-4ubuntu2.10 amd64 [upgradable from: 2.42-4ubuntu2.8]
libssl3t64/noble-security 3.0.13-0ubuntu3.9 amd64 [upgradable from: 3.0.13-0ubuntu3.7]
libsystemd-shared/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
libsystemd0/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
libtiff6/noble-updates,noble-security 4.5.1+git230720-4ubuntu2.5 amd64 [upgradable from: 4.5.1+git230720-4ubuntu2.4]  
libudev1/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
linux-base/noble-updates 4.5ubuntu9+24.04.2 all [upgradable from: 4.5ubuntu9+24.04.1]
linux-generic/noble-updates,noble-security 6.8.0-107.107 amd64 [upgradable from: 6.8.0-106.106]
linux-headers-generic/noble-updates,noble-security 6.8.0-107.107 amd64 [upgradable from: 6.8.0-106.106]
linux-image-extra-virtual/noble-updates,noble-security 6.8.0-107.107 amd64 [upgradable from: 6.8.0-106.106]
linux-image-generic/noble-updates,noble-security 6.8.0-107.107 amd64 [upgradable from: 6.8.0-106.106]
linux-libc-dev/noble-updates,noble-security 6.8.0-107.107 amd64 [upgradable from: 6.8.0-106.106]
linux-tools-common/noble-updates,noble-security 6.8.0-107.107 all [upgradable from: 6.8.0-106.106]
lshw/noble-updates 02.19.git.2021.06.19.996aaad9c7-2ubuntu0.24.04.1 amd64 [upgradable from: 02.19.git.2021.06.19.996aaad9c7-2build3]
netplan-generator/noble-updates 1.1.2-8ubuntu1~24.04.2 amd64 [upgradable from: 1.1.2-8ubuntu1~24.04.1]
netplan.io/noble-updates 1.1.2-8ubuntu1~24.04.2 amd64 [upgradable from: 1.1.2-8ubuntu1~24.04.1]
nftables/noble-updates 1.0.9-1ubuntu0.1 amd64 [upgradable from: 1.0.9-1build1]
openssl/noble-security 3.0.13-0ubuntu3.9 amd64 [upgradable from: 3.0.13-0ubuntu3.7]
pollinate/noble-updates,noble-security 4.33-3.1ubuntu1.3 all [upgradable from: 4.33-3.1ubuntu1.1]
python3-jwt/noble-updates,noble-security 2.7.0-1ubuntu0.1 all [upgradable from: 2.7.0-1]
python3-netplan/noble-updates 1.1.2-8ubuntu1~24.04.2 amd64 [upgradable from: 1.1.2-8ubuntu1~24.04.1]
python3-openssl/noble-updates,noble-security 23.2.0-1ubuntu0.1 all [upgradable from: 23.2.0-1]
python3-pyasn1/noble-updates,noble-security 0.4.8-4ubuntu0.2 all [upgradable from: 0.4.8-4ubuntu0.1]
sosreport/noble-updates 4.10.2-0ubuntu0~24.04.1 amd64 [upgradable from: 4.9.2-0ubuntu0~24.04.1]
systemd-dev/noble-updates 255.4-1ubuntu8.15 all [upgradable from: 255.4-1ubuntu8.12]
systemd-resolved/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
systemd-sysv/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
systemd-timesyncd/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
systemd/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
tzdata/noble-updates,noble-security 2026a-0ubuntu0.24.04.1 all [upgradable from: 2025b-0ubuntu0.24.04.1]
ubuntu-drivers-common/noble-updates 1:0.9.7.6ubuntu3.6 amd64 [upgradable from: 1:0.9.7.6ubuntu3.5]
udev/noble-updates 255.4-1ubuntu8.15 amd64 [upgradable from: 255.4-1ubuntu8.12]
senac@ctlinux01:~$