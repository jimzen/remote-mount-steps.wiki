Welcome to the remote-mount-steps wiki!

This is to mount a remote boot using ISO image
====================================================
There are different remote boot. Normally via PXE might be easier. Just want to try the harder way : haha.


Prepare:
* download one ubuntu iso image
* install targetcli-fb

First, need to setup storage for ISO using targetcli:
in backstores:
    create iso1 /root/ubuntu-18.04.4-live-server-amd64.iso

in iscsi:   create iqn.2020-08.zenlayer.com.target01
   in acl   create iqn.2020-08.zenlayer.com.initiator1
   in lun /iscsi/iqn.20...t01/tpg1/luns> create /backstores/fileio/iso1
   in portals delete ip_address=0.0.0.0 ip_port=326 to remove old one and create a specific one create 12.xxx.xxx.xx


/> ls
o- / ........................................................................................................... [...]
  o- backstores ................................................................................................ [...]
  | o- block .................................................................................... [Storage Objects: 0]
  | o- fileio ................................................................................... [Storage Objects: 1]
  | | o- iso1 ........................... [/root/ubuntu-18.04.4-live-server-amd64.iso (870.0MiB) write-back activated]
  | o- pscsi .................................................................................... [Storage Objects: 0]
  | o- ramdisk .................................................................................. [Storage Objects: 0]
  o- iscsi .............................................................................................. [Targets: 1]
  | o- iqn.2020-08.test.com.target01 ................................................................... [TPGs: 1]
  |   o- tpg1 ................................................................................. [no-gen-acls, no-auth]
  |     o- acls ............................................................................................ [ACLs: 1]
  |     | o- iqn.2020-08.test.com.initiator1 .................................................... [Mapped LUNs: 1]
  |     |   o- mapped_lun0 ................................................................... [lun0 fileio/iso1 (rw)]
  |     o- luns ............................................................................................ [LUNs: 1]
  |     | o- lun0 ......................................... [fileio/iso1 (/root/ubuntu-18.04.4-live-server-amd64.iso)]
  |     o- portals ...................................................................................... [Portals: 1]
  |       o- 0.0.0.0:3260 ....................................................................................... [OK]
  o- loopback ........................................................................................... [Targets: 0]
  o- vhost .............................................................................................. [Targets: 0

in targetcli 'saveconfig'
back in host to enable the iSCSI:
   'service target start'


(netstat -a)
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address           Foreign Address         State      
tcp        0      0 xxx-Virtua:iscsi-target 0.0.0.0:*               LISTEN     
