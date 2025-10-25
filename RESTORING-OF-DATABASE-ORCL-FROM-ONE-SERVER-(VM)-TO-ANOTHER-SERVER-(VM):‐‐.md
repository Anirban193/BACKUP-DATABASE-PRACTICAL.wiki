_**HOW TO TAKE BACKUP OF DATABASE ORCL AND RESTORE IT IN ANOTHER SERVER IN THE NAME ORCLD**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sat Oct 25 21:09:32 2025
[oracle@localhost ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
SHADB:/u01/app/oracle/product/19.0.0/dbhome_1:N

prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Oct 25 21:12:03 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size                  8896832 bytes
Variable Size             922746880 bytes
Database Buffers          587202560 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Sat Oct 25 21:12:57 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=627048092)

RMAN> list backup;

using target database control file instead of recovery catalog
specification does not match any backup in the repository

RMAN> backup database plus archivelog;


Starting backup at 25-OCT-25
current log archived
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=101 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1215211000
input archived log thread=1 sequence=6 RECID=2 STAMP=1215211049
input archived log thread=1 sequence=7 RECID=3 STAMP=1215217185
input archived log thread=1 sequence=8 RECID=4 STAMP=1215217551
input archived log thread=1 sequence=9 RECID=5 STAMP=1215219350
input archived log thread=1 sequence=10 RECID=6 STAMP=1215219413
input archived log thread=1 sequence=11 RECID=7 STAMP=1215219903
input archived log thread=1 sequence=12 RECID=8 STAMP=1215219956
input archived log thread=1 sequence=13 RECID=9 STAMP=1215379309
input archived log thread=1 sequence=14 RECID=10 STAMP=1215381621
input archived log thread=1 sequence=15 RECID=11 STAMP=1215465150
input archived log thread=1 sequence=16 RECID=12 STAMP=1215465206
channel ORA_DISK_1: starting piece 1 at 25-OCT-25
channel ORA_DISK_1: finished piece 1 at 25-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211327_nhsw0zk3_.bkp tag=TAG20251025T211327 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:07
Finished backup at 25-OCT-25

Starting backup at 25-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 25-OCT-25
channel ORA_DISK_1: finished piece 1 at 25-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp tag=TAG20251025T211334 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:45
Finished backup at 25-OCT-25

Starting backup at 25-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=17 RECID=13 STAMP=1215465260
channel ORA_DISK_1: starting piece 1 at 25-OCT-25
channel ORA_DISK_1: finished piece 1 at 25-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp tag=TAG20251025T211421 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 25-OCT-25

Starting Control File and SPFILE Autobackup at 25-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 25-OCT-25

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sat Oct 25 21:10:19 2025 from anirbanbasak.lan
[oracle@localhost ~]$ su - root
Password:
Last login: Sat Oct 25 19:39:30 IST 2025 on pts/2
[root@localhost ~]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G  864M  951M  48% /dev/shm
tmpfs                1.8G  9.6M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   38G   31G  6.3G  84% /
/dev/mapper/ol-home   19G   40M   19G   1% /home
/dev/sda1           1014M  343M  672M  34% /boot
SOFTWARE             493G  394G   99G  80% /media/sf_SOFTWARE
tmpfs                363M   28K  363M   1% /run/user/54321
/dev/sr0              59M   59M     0 100% /run/media/oracle/VBox_GAs_7.1.12
[root@localhost ~]# cd /u01/app/oracle/fast_recovery_area/PROD
[root@localhost PROD]# ll
total 10356
drwxr-x---. 21 oracle oinstall     4096 Oct 25 21:12 archivelog
drwxr-x---.  6 oracle oinstall       78 Oct 25 21:14 autobackup
drwxr-x---.  6 oracle oinstall       78 Oct 25 21:13 backupset
-rw-r-----.  1 oracle oinstall 10600448 Oct 25 21:16 control02.ctl
drwxr-x---.  2 oracle oinstall        6 Oct 22 22:15 onlinelog
[root@localhost PROD]# cp -r autobackup /media/sf_SOFTWARE
[root@localhost PROD]# cp -r backupset /media/sf_SOFTWARE
[root@localhost PROD]# cd /media/sf_SOFTWARE
[root@localhost sf_SOFTWARE]# ll
total 2987996
drwxrwx---. 1 root vboxsf          0 Oct 25 21:17 autobackup
drwxrwx---. 1 root vboxsf          0 Oct 25 21:18 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  4 13:02 LINUX.X64_193000_db_home.zip
[root@localhost sf_SOFTWARE]#


login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.36                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sat Oct 25 21:06:00 2025
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/
[oracle@localhost dbhome_1]$ cd bin
[oracle@localhost bin]$ ./dbca
[oracle@localhost bin]$ su root
Password:
[root@localhost bin]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G     0  1.8G   0% /dev/shm
tmpfs                1.8G  9.6M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   38G   24G   14G  64% /
/dev/mapper/ol-home   19G   39M   19G   1% /home
/dev/sda1           1014M  343M  672M  34% /boot
SOFTWARE             493G  396G   97G  81% /media/sf_SOFTWARE
tmpfs                363M   28K  363M   1% /run/user/54321
/dev/sr0              59M   59M     0 100% /run/media/oracle/VBox_GAs_7.1.12
[root@localhost bin]# cd /media/sf_SOFTWARE
[root@localhost sf_SOFTWARE]# ll
total 2987996
drwxrwx---. 1 root vboxsf          0 Oct 25 21:17 autobackup
drwxrwx---. 1 root vboxsf          0 Oct 25 21:18 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  4 13:02 LINUX.X64_193000_db_home.zip
[root@localhost sf_SOFTWARE]# mkdir -p /u02
[root@localhost sf_SOFTWARE]# cp -r autobackup /u02
[root@localhost sf_SOFTWARE]# cp -r backupset /u02
[root@localhost sf_SOFTWARE]# chown -R oracle:oinstall /u02
[root@localhost sf_SOFTWARE]# chmod -R 775 /u02
[root@localhost sf_SOFTWARE]# su oracle
[oracle@localhost sf_SOFTWARE]$ pwd
/media/sf_SOFTWARE
[oracle@localhost sf_SOFTWARE]$ cd /home/oracle
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Oct 25 21:44:52 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> create pfile from spfile;

File created.

SQL> !
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 52
-rw-r--r--. 1 oracle oinstall 1137 Oct 12 20:46 create_mydb.sql
-rw-rw----. 1 oracle oinstall 1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 23 19:17 hc_orcl.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 25 21:40 hc_prod.dat
-rw-r--r--. 1 oracle oinstall 1467 Oct 12 20:41 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 11 02:21 initorcl.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 25 21:45 initprod.ora
-rw-r-----. 1 oracle oinstall   24 Oct 12 20:09 lkMYDB
-rw-r-----. 1 oracle oinstall 2048 Oct 11 01:58 orapworcl
-rw-r-----. 1 oracle oinstall 2560 Oct 12 21:21 spfileMYDB.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 25 21:43 spfileprod.ora
[oracle@localhost dbs]$ cat initprod.ora
prod.__data_transfer_cache_size=0
prod.__db_cache_size=536870912
prod.__inmemory_ext_roarea=0
prod.__inmemory_ext_rwarea=0
prod.__java_pool_size=16777216
prod.__large_pool_size=16777216
prod.__oracle_base='/u01/app/oracle'#ORACLE_BASE set from environment
prod.__pga_aggregate_target=620756992
prod.__sga_target=905969664
prod.__shared_io_pool_size=50331648
prod.__shared_pool_size=268435456
prod.__streams_pool_size=0
prod.__unified_pga_pool_size=0
*.audit_file_dest='/u01/app/oracle/admin/prod/adump'
*.audit_trail='db'
*.compatible='19.0.0'
*.control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/fast_recovery_                               area/PROD/control02.ctl'
*.db_block_size=8192
*.db_name='prod'
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
*.db_recovery_file_dest_size=8256m
*.diagnostic_dest='/u01/app/oracle'
*.dispatchers='(PROTOCOL=TCP) (SERVICE=prodXDB)'
*.log_archive_format='%t_%s_%r.dbf'
*.memory_target=1451m
*.nls_language='AMERICAN'
*.nls_territory='AMERICA'
*.open_cursors=300
*.processes=300
*.remote_login_passwordfile='EXCLUSIVE'
*.undo_tablespace='UNDOTBS1'
[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/admin/prod/adump /u01/app/oracle/oradata/PROD /u01/app/oracle/fast_recovery_area/PROD
[oracle@localhost dbs]$


login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.36                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sat Oct 25 21:11:26 2025 from anirbanbasak.lan
[oracle@localhost ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
MYDB:/u01/app/oracle/product/19.0.0/dbhome_1:N

[oracle@localhost ~]$ cd /u02
-bash: cd: /u02: No such file or directory
[oracle@localhost ~]$ cd /u02
[oracle@localhost u02]$ ll
total 0
drwxrwxr-x. 6 oracle oinstall 78 Oct 25 21:33 autobackup
drwxrwxr-x. 6 oracle oinstall 78 Oct 25 21:34 backupset
[oracle@localhost u02]$ vi /etc/oratab
[oracle@localhost u02]$ vi /etc/oratab
[oracle@localhost u02]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost u02]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Oct 25 21:39:08 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Sat Oct 25 21:39:45 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup nomount;

startup failed: ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initpr                               od.ora'

starting Oracle instance without parameter file for retrieval of spfile
Oracle instance started

Total System Global Area    1073737800 bytes

Fixed Size                     8904776 bytes
Variable Size                276824064 bytes
Database Buffers             784334848 bytes
Redo Buffers                   3674112 bytes

RMAN> restore spfile from '/u02/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp';

Starting restore at 25-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: restoring spfile from AUTOBACKUP /u02/autobackup/2025_10_25/o1_mf_s_1215                               465262_nhsw2pxk_.bkp
channel ORA_DISK_1: SPFILE restore from AUTOBACKUP complete
Finished restore at 25-OCT-25

RMAN> shutdown immediate;

Oracle instance shut down

RMAN> startup nomount;

connected to target database (not started)
Oracle instance started

Total System Global Area    1526722880 bytes

Fixed Size                     8896832 bytes
Variable Size                922746880 bytes
Database Buffers             587202560 bytes
Redo Buffers                   7876608 bytes

RMAN> restore controlfile from '/u02/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp';

Starting restore at 25-OCT-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: restoring control file
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/PROD/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/PROD/control02.ctl
Finished restore at 25-OCT-25

RMAN> alter database mount;

released channel: ORA_DISK_1
Statement processed

RMAN> catalog start with '/u02/';

Starting implicit crosscheck backup at 25-OCT-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=44 device type=DISK
Crosschecked 3 objects
Finished implicit crosscheck backup at 25-OCT-25

Starting implicit crosscheck copy at 25-OCT-25
using channel ORA_DISK_1
Finished implicit crosscheck copy at 25-OCT-25

searching for all files in the recovery area
cataloging files...
cataloging done

List of Cataloged Files
=======================
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_11/o1_mf_1_5_nglvxr07_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_6_nhky18mm_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_7_nhkz0n9s_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_8_nhkz2mkm_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_9_nhkzf3bd_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_10_nhkzgfz1_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_11_nhl5o6b6_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_12_nhl5osql_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_13_nhl5r545_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_14_nhl7q9nc_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_15_nhl7s268_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_16_nhl8b2mq_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_22/o1_mf_1_17_nhl8cff7_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_25/o1_mf_1_18_nhswr1nz_.arc

searching for all files that match the pattern /u02/

List of Files Unknown to the Database
=====================================
File Name: /u02/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bkp
File Name: /u02/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp
File Name: /u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211327_nhsw0zk3_.bkp
File Name: /u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp
File Name: /u02/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp

Do you really want to catalog the above files (enter YES or NO)? yes
cataloging files...
cataloging done

List of Cataloged Files
=======================
File Name: /u02/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp
File Name: /u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211327_nhsw0zk3_.bkp
File Name: /u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp
File Name: /u02/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp

List of Files Which Were Not Cataloged
=======================================
File Name: /u02/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 624007897  Database Name: PROD
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 624007897  Database Name: PROD
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 624007897  Database Name: PROD
File Name: /u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 624007897  Database Name: PROD

RMAN> restore database;

Starting restore at 25-OCT-25
using channel ORA_DISK_1

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/PROD/system01.dbf
channel ORA_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/PROD/sysaux01.dbf
channel ORA_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/PROD/undotbs01.dbf
channel ORA_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: reading from backup piece /u02/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp
channel ORA_DISK_1: piece handle=/u02/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp tag=TAG20251025T211334
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:45
Finished restore at 25-OCT-25

RMAN> recover database;

Starting recover at 25-OCT-25
using channel ORA_DISK_1

starting media recovery

channel ORA_DISK_1: starting archived log restore to default destination
channel ORA_DISK_1: restoring archived log
archived log thread=1 sequence=17
channel ORA_DISK_1: reading from backup piece /u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp
channel ORA_DISK_1: piece handle=/u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp tag=TAG20251025T211421
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_25/o1_mf_1_17_nhsybmdp_.arc thread=1 sequence=17
channel default: deleting archived log(s)
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_25/o1_mf_1_17_nhsybmdp_.arc RECID=14 STAMP=1215467563
unable to find archived log
archived log thread=1 sequence=18
RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of recover command at 10/25/2025 21:52:45
RMAN-06054: media recovery requesting unknown archived log for thread 1 with sequence 18 and starting SCN of 2398335

RMAN> alter database open resetlogs;

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of sql statement command at 10/25/2025 21:53:25
ORA-00344: unable to re-create online log '/u01/log/redo01a.log'
ORA-27040: file create error, unable to create file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 1



