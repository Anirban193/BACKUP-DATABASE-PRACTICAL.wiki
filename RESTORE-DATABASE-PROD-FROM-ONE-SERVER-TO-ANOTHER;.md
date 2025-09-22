HOW TO RESTORE DATABASE PROD FROM ONE SERVER TO ANOTHER;

VM BOX 1 

NAME OF VM BOX :--ANIRBAN BASAK 2

TERMINAL 1 ;

[oracle@vbox ~]$ cat /etc/oratab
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
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Sep 22 20:52:53 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> starrup
SP2-0042: unknown command "starrup" - rest of line ignored.
SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  905969664 bytes
Database Buffers	  620756992 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> !
[oracle@vbox ~]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Sep 22 20:55:32 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=624007897)

RMAN> list backup;

using target database control file instead of recovery catalog

List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
1       147.30M    DISK        00:00:01     22-SEP-25      
        BP Key: 1   Status: AVAILABLE  Compressed: NO  Tag: TAG20250922T203252
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203252_nf2s8wbd_.bkp

  List of Archived Logs in backup set 1
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2012502    18-SEP-25 2131523    18-SEP-25
  1    6       2131523    18-SEP-25 2235130    22-SEP-25
  1    7       2235130    22-SEP-25 2236224    22-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
2       Full    1.46G      DISK        00:00:49     22-SEP-25      
        BP Key: 2   Status: AVAILABLE  Compressed: NO  Tag: TAG20250922T203259
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T203259_nf2s93ml_.bkp
  List of Datafiles in backup set 2
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2236243    22-SEP-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 2236243    22-SEP-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 2236243    22-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  7       Full 2236243    22-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
3       4.50K      DISK        00:00:01     22-SEP-25      
        BP Key: 3   Status: AVAILABLE  Compressed: NO  Tag: TAG20250922T203354
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203354_nf2sbv0z_.bkp

  List of Archived Logs in backup set 3
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    8       2236224    22-SEP-25 2236270    22-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
4       Full    10.20M     DISK        00:00:00     22-SEP-25      
        BP Key: 4   Status: AVAILABLE  Compressed: NO  Tag: TAG20250922T203356
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_22/o1_mf_s_1212525236_nf2sbwm1_.bkp
  SPFILE Included: Modification time: 22-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2236283      Ckp time: 22-SEP-25

RMAN> delete backup;

allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=114 device type=DISK

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
1       1       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203252_nf2s8wbd_.bkp
2       2       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T203259_nf2s93ml_.bkp
3       3       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203354_nf2sbv0z_.bkp
4       4       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_22/o1_mf_s_1212525236_nf2sbwm1_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203252_nf2s8wbd_.bkp RECID=1 STAMP=1212525172
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T203259_nf2s93ml_.bkp RECID=2 STAMP=1212525179
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203354_nf2sbv0z_.bkp RECID=3 STAMP=1212525235
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_22/o1_mf_s_1212525236_nf2sbwm1_.bkp RECID=4 STAMP=1212525236
Deleted 4 objects


RMAN> list backup;

specification does not match any backup in the repository

RMAN> backup database plus archivelog;


Starting backup at 22-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1212170440
input archived log thread=1 sequence=6 RECID=2 STAMP=1212524841
input archived log thread=1 sequence=7 RECID=3 STAMP=1212525171
input archived log thread=1 sequence=8 RECID=4 STAMP=1212525234
input archived log thread=1 sequence=9 RECID=5 STAMP=1212526399
input archived log thread=1 sequence=10 RECID=6 STAMP=1212526681
channel ORA_DISK_1: starting piece 1 at 22-SEP-25
channel ORA_DISK_1: finished piece 1 at 22-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp tag=TAG20250922T205801 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:03
Finished backup at 22-SEP-25

Starting backup at 22-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 22-SEP-25
channel ORA_DISK_1: finished piece 1 at 22-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp tag=TAG20250922T205805 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:35
Finished backup at 22-SEP-25

Starting backup at 22-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=11 RECID=7 STAMP=1212526720
channel ORA_DISK_1: starting piece 1 at 22-SEP-25
channel ORA_DISK_1: finished piece 1 at 22-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp tag=TAG20250922T205840 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 22-SEP-25

Starting Control File and SPFILE Autobackup at 22-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 22-SEP-25

RMAN>  

TERMINAL 2 IN VM 1;

[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ clear 

[oracle@vbox ~]$ su root
Password: 
[root@vbox oracle]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G  880M  935M  49% /dev/shm
tmpfs                1.8G  9.5M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   38G   21G   18G  55% /
/dev/mapper/ol-home   19G   39M   19G   1% /home
/dev/sda1           1014M  343M  672M  34% /boot
SOFTWARE             493G  288G  205G  59% /media/sf_SOFTWARE
tmpfs                363M   24K  363M   1% /run/user/54321
/dev/sr0              59M   59M     0 100% /run/media/oracle/VBox_GAs_7.1.12
tmpfs                363M     0  363M   0% /run/user/0
[root@vbox oracle]# cd /u01/app/oracle/fast_recovery_area/PROD/
[root@vbox PROD]# ll
total 10352
drwxr-x---. 4 oracle oinstall       42 Sep 22 13:40 archivelog
drwxr-x---. 3 oracle oinstall       24 Sep 22 20:33 autobackup
drwxr-x---. 3 oracle oinstall       24 Sep 22 20:32 backupset
-rw-r-----. 1 oracle oinstall 10600448 Sep 22 21:06 control02.ctl
drwxr-x---. 2 oracle oinstall        6 Sep 18 17:46 onlinelog
[root@vbox PROD]# cd autobackup
[root@vbox autobackup]# ll
total 0
drwxr-x---. 2 oracle oinstall 46 Sep 22 20:58 2025_09_22
[root@vbox autobackup]# cd 2025_09_22
[root@vbox 2025_09_22]# ll
total 10464
-rw-r-----. 1 oracle oinstall 10715136 Sep 22 20:58 o1_mf_s_1212526721_nf2tsb5t_.bkp
[root@vbox 2025_09_22]# cd ..
[root@vbox autobackup]# cd ..
[root@vbox PROD]# ll
total 10352
drwxr-x---. 4 oracle oinstall       42 Sep 22 13:40 archivelog
drwxr-x---. 3 oracle oinstall       24 Sep 22 20:33 autobackup
drwxr-x---. 3 oracle oinstall       24 Sep 22 20:32 backupset
-rw-r-----. 1 oracle oinstall 10600448 Sep 22 21:07 control02.ctl
drwxr-x---. 2 oracle oinstall        6 Sep 18 17:46 onlinelog
[root@vbox PROD]# cp -r autobackup /media/sf_SOFTWARE
[root@vbox PROD]# cp -r backupset /media/sf_SOFTWARE
[root@vbox PROD]# cd /media/sf_SOFTWARE
[root@vbox sf_SOFTWARE]# ll
total 2987996
drwxrwx---. 1 root vboxsf          0 Sep 22 20:44 autobackup
drwxrwx---. 1 root vboxsf          0 Sep 22 20:45 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  4 13:02 LINUX.X64_193000_db_home.zip
[root@vbox sf_SOFTWARE]# 


NAME OF THE VM BOX WHERE THE DATABASE HAS TO BE RESTORED;

NAME OF VM BOX:-- ANIRBAN BASAK 3;

TERMINAL 1 OF ANIRBAN BASAK 3

[oracle@vbox ~]$ su root
Password: 
[root@vbox oracle]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G     0  1.8G   0% /dev/shm
tmpfs                1.8G  9.5M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   38G   17G   21G  44% /
/dev/mapper/ol-home   19G   39M   19G   1% /home
/dev/sda1           1014M  235M  780M  24% /boot
SOFTWARE             493G  289G  204G  59% /media/sf_SOFTWARE
tmpfs                365M     0  365M   0% /run/user/0
tmpfs                365M   40K  365M   1% /run/user/54321
/dev/sr0              59M   59M     0 100% /run/media/oracle/VBox_GAs_7.1.12
[root@vbox oracle]# cd /media/sf_SOFTWARE
[root@vbox sf_SOFTWARE]# ll
total 2987996
drwxrwx---. 1 root vboxsf          0 Sep 22 20:44 autobackup
drwxrwx---. 1 root vboxsf          0 Sep 22 20:45 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  4 13:02 LINUX.X64_193000_db_home.zip
[root@vbox sf_SOFTWARE]# mkdir /u02
[root@vbox sf_SOFTWARE]# cp -r autobackup /u02
[root@vbox sf_SOFTWARE]# cp -r backupset /u02
[root@vbox sf_SOFTWARE]# chown -R oracle:oinstall
chown: missing operand after ‘oracle:oinstall’
Try 'chown --help' for more information.
[root@vbox sf_SOFTWARE]# chown -R oracle:oinstall /u02
[root@vbox sf_SOFTWARE]# chmod -R 775 /u02
[root@vbox sf_SOFTWARE]# pwd
/media/sf_SOFTWARE
[root@vbox sf_SOFTWARE]# cd /u02
[root@vbox u02]# ll
total 0
drwxrwxr-x. 3 oracle oinstall 24 Sep 22 21:13 autobackup
drwxrwxr-x. 3 oracle oinstall 24 Sep 22 21:13 backupset
[root@vbox u02]# cd autobackup
[root@vbox autobackup]# ll
total 0
drwxrwxr-x. 2 oracle oinstall 86 Sep 22 21:13 2025_09_22
[root@vbox autobackup]# cd backupset
bash: cd: backupset: No such file or directory
[root@vbox autobackup]# cd ..
[root@vbox u02]# cd backupset
[root@vbox backupset]# ll
total 4
drwxrwxr-x. 2 oracle oinstall 4096 Sep 22 21:14 2025_09_22
[root@vbox backupset]# cd 2025_09_22
[root@vbox 2025_09_22]# ll
total 3048084
-rwxrwxr-x. 1 oracle oinstall  154457600 Sep 22 21:13 o1_mf_annnn_TAG20250922T203252_nf2s8wbd_.bkp
-rwxrwxr-x. 1 oracle oinstall       5120 Sep 22 21:13 o1_mf_annnn_TAG20250922T203354_nf2sbv0z_.bkp
-rwxrwxr-x. 1 oracle oinstall  163510272 Sep 22 21:13 o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp
-rwxrwxr-x. 1 oracle oinstall      10240 Sep 22 21:13 o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp
-rwxrwxr-x. 1 oracle oinstall 1571889152 Sep 22 21:14 o1_mf_nnndf_TAG20250922T203259_nf2s93ml_.bkp
-rwxrwxr-x. 1 oracle oinstall 1231355904 Sep 22 21:14 o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp
[root@vbox 2025_09_22]# cd ..
[root@vbox backupset]# pwd
/u02/backupset
[root@vbox backupset]# cd ..
[root@vbox u02]# pwd
/u02
[root@vbox u02]# cd autobackup
[root@vbox autobackup]# ll
total 0
drwxrwxr-x. 2 oracle oinstall 86 Sep 22 21:13 2025_09_22
[root@vbox autobackup]# cd 2025_09_22
[root@vbox 2025_09_22]# ll
total 20928
-rwxrwxr-x. 1 oracle oinstall 10715136 Sep 22 21:13 o1_mf_s_1212525236_nf2sbwm1_.bkp
-rwxrwxr-x. 1 oracle oinstall 10715136 Sep 22 21:13 o1_mf_s_1212526721_nf2tsb5t_.bkp
[root@vbox 2025_09_22]# pwd
/u02/autobackup/2025_09_22
[root@vbox 2025_09_22]# 

TERMINAL 2 IN ANIRBAN BASAK 3;

oracle@vbox u02]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox u02]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Sep 22 21:41:03 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> create pfile from spfile;

File created.

SQL> !
[oracle@vbox u02]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@vbox dbs]$ ll
total 16
-rw-rw----. 1 oracle oinstall 1544 Sep 22 21:20 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall 1094 Sep 22 21:41 initprod.ora
-rw-r-----. 1 oracle oinstall 3584 Sep 22 21:39 spfileprod.ora
[oracle@vbox dbs]$ cat initprod.ora
prod.__data_transfer_cache_size=0
prod.__db_cache_size=570425344
prod.__inmemory_ext_roarea=0
prod.__inmemory_ext_rwarea=0
prod.__java_pool_size=16777216
prod.__large_pool_size=16777216
prod.__oracle_base='/u01/app/oracle'#ORACLE_BASE set from environment
prod.__pga_aggregate_target=620756992
prod.__sga_target=922746880
prod.__shared_io_pool_size=50331648
prod.__shared_pool_size=251658240
prod.__streams_pool_size=0
prod.__unified_pga_pool_size=0
*.audit_file_dest='/u01/app/oracle/admin/prod/adump'
*.audit_trail='db'
*.compatible='19.0.0'
*.control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/fast_recovery_area/PROD/control02.ctl'
*.db_block_size=8192
*.db_name='prod'
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
*.db_recovery_file_dest_size=8256m
*.diagnostic_dest='/u01/app/oracle'
*.dispatchers='(PROTOCOL=TCP) (SERVICE=prodXDB)'
*.log_archive_format='%t_%s_%r.dbf'
*.memory_target=1457m
*.nls_language='AMERICAN'
*.nls_territory='AMERICA'
*.open_cursors=300
*.processes=300
*.remote_login_passwordfile='EXCLUSIVE'
*.undo_tablespace='UNDOTBS1'
[oracle@vbox dbs]$ mkdir -p /u01/app/oracle/admin/prod/adump /u01/app/oracle/oradata/PROD /u01/app/oracle/fast_recovery_area/PROD
[oracle@vbox dbs]$ 


TERMINAL 3 IN ANIRBAN BASAK WHERE THE DATABASE PROD IS RESTORED;

[oracle@vbox ~]$ cd /u02
[oracle@vbox u02]$ ll
total 0
drwxrwxr-x. 3 oracle oinstall 24 Sep 22 21:13 autobackup
drwxrwxr-x. 3 oracle oinstall 24 Sep 22 21:13 backupset
[oracle@vbox u02]$ vi /etc/oratab
[oracle@vbox u02]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox u02]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Sep 22 21:19:50 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup nomount;

startup failed: ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora'

starting Oracle instance without parameter file for retrieval of spfile
Oracle instance started

Total System Global Area    1073737800 bytes

Fixed Size                     8904776 bytes
Variable Size                276824064 bytes
Database Buffers             784334848 bytes
Redo Buffers                   3674112 bytes

RMAN> restore spfile from /u02/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bk 

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-00558: error encountered while parsing input commands
RMAN-01006: error signaled during parse
RMAN-02001: unrecognized punctuation symbol "/"

RMAN> restore spfile from '/u02/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bkp';

Starting restore at 22-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=36 device type=DISK

channel ORA_DISK_1: restoring spfile from AUTOBACKUP /u02/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bkp
channel ORA_DISK_1: SPFILE restore from AUTOBACKUP complete
Finished restore at 22-SEP-25

RMAN> shutdown immediate;

Oracle instance shut down

RMAN> startup nomount;

connected to target database (not started)
Oracle instance started

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                905969664 bytes
Database Buffers             620756992 bytes
Redo Buffers                   7876608 bytes

RMAN> restore controlfile from '/u02/autobackup/2025_09_22/o1_mf_s_1212525236_nf2sbwm1_.bkp';

Starting restore at 22-SEP-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: restoring control file
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/PROD/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/PROD/control02.ctl
Finished restore at 22-SEP-25

RMAN> alter database mount;

released channel: ORA_DISK_1
Statement processed

RMAN> catalog start with '/u02/autobackup/2025_09_22';

Starting implicit crosscheck backup at 22-SEP-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=44 device type=DISK
Crosschecked 3 objects
Finished implicit crosscheck backup at 22-SEP-25

Starting implicit crosscheck copy at 22-SEP-25
using channel ORA_DISK_1
Finished implicit crosscheck copy at 22-SEP-25

searching for all files in the recovery area
cataloging files...
no files cataloged

searching for all files that match the pattern /u02/autobackup/2025_09_22

List of Files Unknown to the Database
=====================================
File Name: /u02/autobackup/2025_09_22/o1_mf_s_1212525236_nf2sbwm1_.bkp
File Name: /u02/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bkp

Do you really want to catalog the above files (enter YES or NO)? yes
cataloging files...
cataloging done

List of Cataloged Files
=======================
File Name: /u02/autobackup/2025_09_22/o1_mf_s_1212525236_nf2sbwm1_.bkp
File Name: /u02/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bkp

RMAN> restore database;

Starting restore at 22-SEP-25
using channel ORA_DISK_1

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of restore command at 09/22/2025 21:53:28
RMAN-06026: some targets not found - aborting restore
RMAN-06023: no backup or copy of datafile 7 found to restore
RMAN-06023: no backup or copy of datafile 4 found to restore
RMAN-06023: no backup or copy of datafile 3 found to restore
RMAN-06023: no backup or copy of datafile 1 found to restore

RMAN> restore database;

Starting restore at 22-SEP-25
using channel ORA_DISK_1

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of restore command at 09/22/2025 21:55:05
RMAN-06026: some targets not found - aborting restore
RMAN-06023: no backup or copy of datafile 7 found to restore
RMAN-06023: no backup or copy of datafile 4 found to restore
RMAN-06023: no backup or copy of datafile 3 found to restore
RMAN-06023: no backup or copy of datafile 1 found to restore

RMAN> catalog start with '/u02/backupset/2025_09_22';

searching for all files that match the pattern /u02/backupset/2025_09_22

List of Files Unknown to the Database
=====================================
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203252_nf2s8wbd_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203354_nf2sbv0z_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T203259_nf2s93ml_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp

Do you really want to catalog the above files (enter YES or NO)? yes
cataloging files...
cataloging done

List of Cataloged Files
=======================
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203252_nf2s8wbd_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T203354_nf2sbv0z_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T203259_nf2s93ml_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp

RMAN> restore database;

Starting restore at 22-SEP-25
using channel ORA_DISK_1

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/PROD/system01.dbf
channel ORA_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/PROD/sysaux01.dbf
channel ORA_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/PROD/undotbs01.dbf
channel ORA_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: reading from backup piece /u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp
channel ORA_DISK_1: piece handle=/u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp tag=TAG20250922T205805
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:56
Finished restore at 22-SEP-25

RMAN> recover database;

Starting recover at 22-SEP-25
using channel ORA_DISK_1

starting media recovery

channel ORA_DISK_1: starting archived log restore to default destination
channel ORA_DISK_1: restoring archived log
archived log thread=1 sequence=9
channel ORA_DISK_1: restoring archived log
archived log thread=1 sequence=10
channel ORA_DISK_1: reading from backup piece /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp
channel ORA_DISK_1: piece handle=/u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp tag=TAG20250922T205801
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_22/o1_mf_1_9_nf2ycswz_.arc thread=1 sequence=9
channel default: deleting archived log(s)
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_22/o1_mf_1_9_nf2ycswz_.arc RECID=6 STAMP=1212530386
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_22/o1_mf_1_10_nf2ycsxv_.arc thread=1 sequence=10
channel default: deleting archived log(s)
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_22/o1_mf_1_10_nf2ycsxv_.arc RECID=5 STAMP=1212530386
channel ORA_DISK_1: starting archived log restore to default destination
channel ORA_DISK_1: restoring archived log
archived log thread=1 sequence=11
channel ORA_DISK_1: reading from backup piece /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp
channel ORA_DISK_1: piece handle=/u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp tag=TAG20250922T205840
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_22/o1_mf_1_11_nf2ycv9m_.arc thread=1 sequence=11
channel default: deleting archived log(s)
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_22/o1_mf_1_11_nf2ycv9m_.arc RECID=7 STAMP=1212530387
unable to find archived log
archived log thread=1 sequence=12
RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of recover command at 09/22/2025 21:59:48
RMAN-06054: media recovery requesting unknown archived log for thread 1 with sequence 12 and starting SCN of 2339016

RMAN> alter database open resetlogs;

Statement processed

RMAN> exit


Recovery Manager complete.
[oracle@vbox u02]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Sep 22 22:01:54 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select name,open_mode from v$database;

NAME	  OPEN_MODE
--------- --------------------
PROD	  READ WRITE

SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf
/u01/app/oracle/oradata/PROD/sysaux01.dbf
/u01/app/oracle/oradata/PROD/undotbs01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf

SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileprod.ora
SQL> show parameter controlfile;
SQL> show parameter control_files;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_files			     string	 /u01/app/oracle/oradata/PROD/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/PROD/contro
						 l02.ctl
SQL> 

DATABASE PROD RESTORED AT ANIRBAN BASAK 3:
