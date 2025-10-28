STEPS OF RESTORING DATABASE PROD FROM ONE SERVER TO ANOTHER VM 2 TO VM 5:

_**VM 2 TERMINAL 1**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.105                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Tue Oct 28 11:52:19 2025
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
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
ORCLDB:/u01/app/oracle/product/19.0.0/dbhome_1:N





[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Oct 28 11:53:58 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup;
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size                  8896880 bytes
Variable Size             956301312 bytes
Database Buffers          570425344 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL> select username,user_id from dba_users;

USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
SYS
         0

SYSTEM
         9

XS$NULL
2147483638


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
OJVMSYS
        85

LBACSYS
       101

OUTLN
        13


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
SYS$UMF
        50

DBSNMP
        58

APPQOSSYS
        59


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
DBSFWUSER
        37

GGSYS
        64

ANONYMOUS
        67


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
HR
       106

CTXSYS
        87

DVSYS
   1279990


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
DVF
       103

GSMADMIN_INTERNAL
        22

MDSYS
        93


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
OLAPSYS
        96

XDB
        66

WMSYS
        76


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
GSMCATUSER
        63

MDDATA
        99

SHA_10
       107


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
SYSBACKUP
2147483617

REMOTE_SCHEDULER_AGENT
        36

GSMUSER
        23


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
SYSRAC
2147483620

GSMROOTUSER
        24

SI_INFORMTN_SCHEMA
        92


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
AUDSYS
         8

DIP
        25

ORDPLUGINS
        91


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
SYSKM
2147483619

ORDDATA
        90

ORACLE_OCM
        41


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
SHA_11
       108

SCOTT
       109

SYSDG
2147483618


USERNAME
--------------------------------------------------------------------------------
   USER_ID
----------
ORDSYS
        89


40 rows selected.

SQL> col username for a20
SQL> col user_id for 9999;
SQL> /

USERNAME             USER_ID
-------------------- -------
SYS                        0
SYSTEM                     9
XS$NULL                #####
OJVMSYS                   85
LBACSYS                  101
OUTLN                     13
SYS$UMF                   50
DBSNMP                    58
APPQOSSYS                 59
DBSFWUSER                 37
GGSYS                     64

USERNAME             USER_ID
-------------------- -------
ANONYMOUS                 67
HR                       106
CTXSYS                    87
DVSYS                  #####
DVF                      103
GSMADMIN_INTERNAL         22
MDSYS                     93
OLAPSYS                   96
XDB                       66
WMSYS                     76
GSMCATUSER                63

USERNAME             USER_ID
-------------------- -------
MDDATA                    99
SHA_10                   107
SYSBACKUP              #####
REMOTE_SCHEDULER_AGE      36
NT

GSMUSER                   23
SYSRAC                 #####
GSMROOTUSER               24
SI_INFORMTN_SCHEMA        92
AUDSYS                     8

USERNAME             USER_ID
-------------------- -------
DIP                       25
ORDPLUGINS                91
SYSKM                  #####
ORDDATA                   90
ORACLE_OCM                41
SHA_11                   108
SCOTT                    109
SYSDG                  #####
ORDSYS                    89

40 rows selected.

SQL> desc v$tablespace
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 TS#                                                NUMBER
 NAME                                               VARCHAR2(30)
 INCLUDED_IN_DATABASE_BACKUP                        VARCHAR2(3)
 BIGFILE                                            VARCHAR2(3)
 FLASHBACK_ON                                       VARCHAR2(3)
 ENCRYPT_IN_BACKUP                                  VARCHAR2(3)
 CON_ID                                             NUMBER

SQL> select TS#,NAME,BIGFILE from v$tablespace;

       TS# NAME                           BIG
---------- ------------------------------ ---
         1 SYSAUX                         NO
         0 SYSTEM                         NO
         2 UNDOTBS1                       NO
         4 USERS                          NO
         3 TEMP                           NO
         6 DEV                            NO
         7 UDOY                           NO
         8 AMIT                           NO
         9 AVIK                           NO
        10 STOCK                          YES
        11 TEMP_NEW                       NO

11 rows selected.

SQL> desc dba_data_files;
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 FILE_NAME                                          VARCHAR2(513)
 FILE_ID                                            NUMBER
 TABLESPACE_NAME                                    VARCHAR2(30)
 BYTES                                              NUMBER
 BLOCKS                                             NUMBER
 STATUS                                             VARCHAR2(9)
 RELATIVE_FNO                                       NUMBER
 AUTOEXTENSIBLE                                     VARCHAR2(3)
 MAXBYTES                                           NUMBER
 MAXBLOCKS                                          NUMBER
 INCREMENT_BY                                       NUMBER
 USER_BYTES                                         NUMBER
 USER_BLOCKS                                        NUMBER
 ONLINE_STATUS                                      VARCHAR2(7)
 LOST_WRITE_PROTECT                                 VARCHAR2(7)

SQL> select FILE_NAME,FILE_ID,TABLESPACE_NAME,STATUS,ONLINE_STATUS from dba_data_files;

FILE_NAME
--------------------------------------------------------------------------------
   FILE_ID TABLESPACE_NAME                STATUS    ONLINE_
---------- ------------------------------ --------- -------
/u01/app/oracle/oradata/PROD/system01.dbf
         1 SYSTEM                         AVAILABLE SYSTEM

/u01/app/oracle/oradata/PROD/sysaux01.dbf
         3 SYSAUX                         AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/dev01.dbf
         5 DEV                            AVAILABLE ONLINE


FILE_NAME
--------------------------------------------------------------------------------
   FILE_ID TABLESPACE_NAME                STATUS    ONLINE_
---------- ------------------------------ --------- -------
/u01/app/oracle/oradata/PROD/users01.dbf
         7 USERS                          AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/dev02.dbf
         2 DEV                            AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/undotbs01.dbf
         4 UNDOTBS1                       AVAILABLE ONLINE


FILE_NAME
--------------------------------------------------------------------------------
   FILE_ID TABLESPACE_NAME                STATUS    ONLINE_
---------- ------------------------------ --------- -------
/u01/app/oracle/oradata/PROD/dev03.dbf
         8 DEV                            AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/udoy01.dbf
         9 UDOY                           AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/udoy02.dbf
        10 UDOY                           AVAILABLE ONLINE


FILE_NAME
--------------------------------------------------------------------------------
   FILE_ID TABLESPACE_NAME                STATUS    ONLINE_
---------- ------------------------------ --------- -------
/u01/app/oracle/oradata/PROD/udoy03.dbf
        11 UDOY                           AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/amit01.dbf
        12 AMIT                           AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/amit02.dbf
        13 AMIT                           AVAILABLE ONLINE


FILE_NAME
--------------------------------------------------------------------------------
   FILE_ID TABLESPACE_NAME                STATUS    ONLINE_
---------- ------------------------------ --------- -------
/u01/app/oracle/oradata/PROD/amit03.dbf
        14 AMIT                           AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/avik01.dbf
        15 AVIK                           AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/avik02.dbf
        16 AVIK                           AVAILABLE ONLINE


FILE_NAME
--------------------------------------------------------------------------------
   FILE_ID TABLESPACE_NAME                STATUS    ONLINE_
---------- ------------------------------ --------- -------
/u01/app/oracle/oradata/PROD/avik03.dbf
        17 AVIK                           AVAILABLE ONLINE

/u01/app/oracle/oradata/PROD/stock01.dbf
        18 STOCK                          AVAILABLE ONLINE


17 rows selected.

SQL> col file_name for a20
SQL> col file_id for 9999
SQL> col tablespace_name for a20
SQL> col status for a15
SQL> col online_status for a15
SQL> /

FILE_NAME            FILE_ID TABLESPACE_NAME      STATUS
-------------------- ------- -------------------- ---------------
ONLINE_STATUS
---------------
/u01/app/oracle/orad       1 SYSTEM               AVAILABLE
ata/PROD/system01.db
f
SYSTEM

/u01/app/oracle/orad       3 SYSAUX               AVAILABLE
ata/PROD/sysaux01.db
f
ONLINE

FILE_NAME            FILE_ID TABLESPACE_NAME      STATUS
-------------------- ------- -------------------- ---------------
ONLINE_STATUS
---------------

/u01/app/oracle/orad       5 DEV                  AVAILABLE
ata/PROD/dev01.dbf
ONLINE

/u01/app/oracle/orad       7 USERS                AVAILABLE
ata/PROD/users01.dbf
ONLINE


FILE_NAME            FILE_ID TABLESPACE_NAME      STATUS
-------------------- ------- -------------------- ---------------
ONLINE_STATUS
---------------
/u01/app/oracle/orad       2 DEV                  AVAILABLE
ata/PROD/dev02.dbf
ONLINE

/u01/app/oracle/orad       4 UNDOTBS1             AVAILABLE
ata/PROD/undotbs01.d
bf
ONLINE


FILE_NAME            FILE_ID TABLESPACE_NAME      STATUS
-------------------- ------- -------------------- ---------------
ONLINE_STATUS
---------------
/u01/app/oracle/orad       8 DEV                  AVAILABLE
ata/PROD/dev03.dbf
ONLINE

/u01/app/oracle/orad       9 UDOY                 AVAILABLE
ata/PROD/udoy01.dbf
ONLINE

/u01/app/oracle/orad      10 UDOY                 AVAILABLE

FILE_NAME            FILE_ID TABLESPACE_NAME      STATUS
-------------------- ------- -------------------- ---------------
ONLINE_STATUS
---------------
ata/PROD/udoy02.dbf
ONLINE

/u01/app/oracle/orad      11 UDOY                 AVAILABLE
ata/PROD/udoy03.dbf
ONLINE

/u01/app/oracle/orad      12 AMIT                 AVAILABLE
ata/PROD/amit01.dbf

FILE_NAME            FILE_ID TABLESPACE_NAME      STATUS
-------------------- ------- -------------------- ---------------
ONLINE_STATUS
---------------
ONLINE

/u01/app/oracle/orad      13 AMIT                 AVAILABLE
ata/PROD/amit02.dbf
ONLINE

/u01/app/oracle/orad      14 AMIT                 AVAILABLE
ata/PROD/amit03.dbf
ONLINE

FILE_NAME            FILE_ID TABLESPACE_NAME      STATUS
-------------------- ------- -------------------- ---------------
ONLINE_STATUS
---------------

/u01/app/oracle/orad      15 AVIK                 AVAILABLE
ata/PROD/avik01.dbf
ONLINE

/u01/app/oracle/orad      16 AVIK                 AVAILABLE
ata/PROD/avik02.dbf
ONLINE


FILE_NAME            FILE_ID TABLESPACE_NAME      STATUS
-------------------- ------- -------------------- ---------------
ONLINE_STATUS
---------------
/u01/app/oracle/orad      17 AVIK                 AVAILABLE
ata/PROD/avik03.dbf
ONLINE

/u01/app/oracle/orad      18 STOCK                AVAILABLE
ata/PROD/stock01.dbf
ONLINE


17 rows selected.

SQL> set lin 300 pages 300
SQL> /

FILE_NAME            FILE_ID TABLESPACE_NAME      STATUS          ONLINE_STATUS
-------------------- ------- -------------------- --------------- ---------------
/u01/app/oracle/orad       1 SYSTEM               AVAILABLE       SYSTEM
ata/PROD/system01.db
f

/u01/app/oracle/orad       3 SYSAUX               AVAILABLE       ONLINE
ata/PROD/sysaux01.db
f

/u01/app/oracle/orad       5 DEV                  AVAILABLE       ONLINE
ata/PROD/dev01.dbf

/u01/app/oracle/orad       7 USERS                AVAILABLE       ONLINE
ata/PROD/users01.dbf

/u01/app/oracle/orad       2 DEV                  AVAILABLE       ONLINE
ata/PROD/dev02.dbf

/u01/app/oracle/orad       4 UNDOTBS1             AVAILABLE       ONLINE
ata/PROD/undotbs01.d
bf

/u01/app/oracle/orad       8 DEV                  AVAILABLE       ONLINE
ata/PROD/dev03.dbf

/u01/app/oracle/orad       9 UDOY                 AVAILABLE       ONLINE
ata/PROD/udoy01.dbf

/u01/app/oracle/orad      10 UDOY                 AVAILABLE       ONLINE
ata/PROD/udoy02.dbf

/u01/app/oracle/orad      11 UDOY                 AVAILABLE       ONLINE
ata/PROD/udoy03.dbf

/u01/app/oracle/orad      12 AMIT                 AVAILABLE       ONLINE
ata/PROD/amit01.dbf

/u01/app/oracle/orad      13 AMIT                 AVAILABLE       ONLINE
ata/PROD/amit02.dbf

/u01/app/oracle/orad      14 AMIT                 AVAILABLE       ONLINE
ata/PROD/amit03.dbf

/u01/app/oracle/orad      15 AVIK                 AVAILABLE       ONLINE
ata/PROD/avik01.dbf

/u01/app/oracle/orad      16 AVIK                 AVAILABLE       ONLINE
ata/PROD/avik02.dbf

/u01/app/oracle/orad      17 AVIK                 AVAILABLE       ONLINE
ata/PROD/avik03.dbf

/u01/app/oracle/orad      18 STOCK                AVAILABLE       ONLINE
ata/PROD/stock01.dbf


17 rows selected.

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Tue Oct 28 12:12:19 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=624012031)

RMAN> list backup;

using target database control file instead of recovery catalog
specification does not match any backup in the repository

RMAN> backup database plus archivelog;


Starting backup at 28-OCT-25
current log archived
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=63 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1212174438
input archived log thread=1 sequence=6 RECID=2 STAMP=1212499903
input archived log thread=1 sequence=7 RECID=3 STAMP=1212620822
input archived log thread=1 sequence=8 RECID=4 STAMP=1213362764
input archived log thread=1 sequence=9 RECID=5 STAMP=1213468080
input archived log thread=1 sequence=10 RECID=6 STAMP=1213468263
input archived log thread=1 sequence=11 RECID=7 STAMP=1213469330
input archived log thread=1 sequence=12 RECID=8 STAMP=1213985280
input archived log thread=1 sequence=13 RECID=9 STAMP=1213986621
input archived log thread=1 sequence=14 RECID=10 STAMP=1213986662
input archived log thread=1 sequence=15 RECID=11 STAMP=1213988845
input archived log thread=1 sequence=16 RECID=12 STAMP=1213999211
input archived log thread=1 sequence=17 RECID=13 STAMP=1214004616
input archived log thread=1 sequence=18 RECID=14 STAMP=1214004688
input archived log thread=1 sequence=19 RECID=15 STAMP=1214044576
input archived log thread=1 sequence=20 RECID=16 STAMP=1214044762
input archived log thread=1 sequence=21 RECID=17 STAMP=1214044844
input archived log thread=1 sequence=22 RECID=18 STAMP=1214047349
input archived log thread=1 sequence=23 RECID=19 STAMP=1214047625
input archived log thread=1 sequence=24 RECID=20 STAMP=1214047676
input archived log thread=1 sequence=25 RECID=21 STAMP=1214219554
input archived log thread=1 sequence=26 RECID=22 STAMP=1214523746
input archived log thread=1 sequence=27 RECID=23 STAMP=1214524398
input archived log thread=1 sequence=28 RECID=24 STAMP=1214524480
input archived log thread=1 sequence=29 RECID=25 STAMP=1214525207
input archived log thread=1 sequence=30 RECID=26 STAMP=1214566144
input archived log thread=1 sequence=31 RECID=27 STAMP=1214567160
input archived log thread=1 sequence=32 RECID=28 STAMP=1214567222
input archived log thread=1 sequence=33 RECID=29 STAMP=1215547661
input archived log thread=1 sequence=34 RECID=30 STAMP=1215548202
input archived log thread=1 sequence=35 RECID=31 STAMP=1215548264
input archived log thread=1 sequence=36 RECID=32 STAMP=1215549109
input archived log thread=1 sequence=37 RECID=33 STAMP=1215549263
input archived log thread=1 sequence=38 RECID=34 STAMP=1215549264
input archived log thread=1 sequence=39 RECID=35 STAMP=1215690867
input archived log thread=1 sequence=40 RECID=36 STAMP=1215691964
channel ORA_DISK_1: starting piece 1 at 28-OCT-25
channel ORA_DISK_1: finished piece 1 at 28-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_28/o1_mf_annnn_TAG20251028T121244_nj0sh575_.bkp tag=TAG20251028T121244 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 28-OCT-25

Starting backup at 28-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00018 name=/u01/app/oracle/oradata/PROD/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/udoy01.dbf
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/udoy03.dbf
input datafile file number=00012 name=/u01/app/oracle/oradata/PROD/amit01.dbf
input datafile file number=00014 name=/u01/app/oracle/oradata/PROD/amit03.dbf
input datafile file number=00017 name=/u01/app/oracle/oradata/PROD/avik03.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/dev01.dbf
input datafile file number=00016 name=/u01/app/oracle/oradata/PROD/avik02.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/dev03.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/udoy02.dbf
input datafile file number=00013 name=/u01/app/oracle/oradata/PROD/amit02.dbf
input datafile file number=00015 name=/u01/app/oracle/oradata/PROD/avik01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/PROD/dev02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 28-OCT-25
channel ORA_DISK_1: finished piece 1 at 28-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_28/o1_mf_nnndf_TAG20251028T121300_nj0sho9l_.bkp tag=TAG20251028T121300 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:45
Finished backup at 28-OCT-25

Starting backup at 28-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=41 RECID=37 STAMP=1215692026
channel ORA_DISK_1: starting piece 1 at 28-OCT-25
channel ORA_DISK_1: finished piece 1 at 28-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_28/o1_mf_annnn_TAG20251028T121346_nj0sk2jg_.bkp tag=TAG20251028T121346 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 28-OCT-25

Starting Control File and SPFILE Autobackup at 28-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_28/o1_mf_s_1215692027_nj0sk44d_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 28-OCT-25

RMAN>

_**VM 2 TERMINAL 2:**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.105                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Tue Oct 28 11:53:13 2025 from anirbanbasak.lan
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ cd /u01
[oracle@localhost u01]$ ll
total 0
drwxr-xr-x. 5 oracle oinstall 51 Oct  8 18:37 app
[oracle@localhost u01]$ cd app
[oracle@localhost app]$ ll
total 8
drwxr-xr-x.  2 oracle oinstall 4096 Oct  8 19:33 log
drwxr-xr-x. 10 oracle oinstall 4096 Sep 18 18:52 oracle
drwxrwx---.  4 oracle oinstall   78 Oct 28 11:54 oraInventory
[oracle@localhost app]$ cd log
[oracle@localhost log]$ ll
total 1874104
-rw-r-----. 1 oracle oinstall  10633216 Oct 28 12:02 control03.ctl
-rw-r-----. 1 oracle oinstall 209715712 Oct 28 11:54 redo01a.log
-rw-r-----. 1 oracle oinstall 209715712 Oct 28 11:54 redo01b.log
-rw-r-----. 1 oracle oinstall 209715712 Oct 28 11:54 redo01c.log
-rw-r-----. 1 oracle oinstall 209715712 Oct 28 11:54 redo02a.log
-rw-r-----. 1 oracle oinstall 209715712 Oct 28 11:54 redo02b.log
-rw-r-----. 1 oracle oinstall 209715712 Oct 28 11:54 redo02c.log
-rw-r-----. 1 oracle oinstall 209715712 Oct 28 11:54 redo03a.log
-rw-r-----. 1 oracle oinstall 209715712 Oct 28 11:54 redo03b.log
-rw-r-----. 1 oracle oinstall 209715712 Oct 28 11:54 redo03c.log
-rw-r-----. 1 oracle oinstall  20972032 Oct 28 12:02 redo04a.log
[oracle@localhost log]$ su root
Password:
[root@localhost log]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G  880M  935M  49% /dev/shm
tmpfs                1.8G  9.7M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   38G   32G  5.6G  85% /
/dev/mapper/ol-home   19G   39M   19G   1% /home
/dev/sda1           1014M  343M  672M  34% /boot
SOFTWARE             493G  401G   93G  82% /media/sf_SOFTWARE
tmpfs                363M   32K  363M   1% /run/user/54321
/dev/sr0              59M   59M     0 100% /run/media/oracle/VBox_GAs_7.1.12
tmpfs                363M     0  363M   0% /run/user/0
[root@localhost log]# cd /u01/app/oracle/fast_recovery_area/PROD/
[root@localhost PROD]# ll
total 10388
drwxr-x---. 14 oracle oinstall     4096 Oct 28 11:54 archivelog
drwxr-x---.  4 oracle oinstall       42 Oct 28 12:13 autobackup
drwxr-x---.  4 oracle oinstall       42 Oct 28 12:12 backupset
-rw-r-----.  1 oracle oinstall 10633216 Oct 28 12:14 control02.ctl
drwxr-x---.  2 oracle oinstall        6 Sep 18 18:54 onlinelog
[root@localhost PROD]# cp -r autobackup /media/sf_SOFTWARE
[root@localhost PROD]# cp -r backupset /media/sf_SOFTWARE
[root@localhost PROD]# cd /media/sf_SOFTWARE
[root@localhost sf_SOFTWARE]# ll
total 2987996
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 autobackup
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  4 13:02 LINUX.X64_193000_db_home.zip
[root@localhost sf_SOFTWARE]# su oracle
[oracle@localhost sf_SOFTWARE]$ pwd
/media/sf_SOFTWARE
[oracle@localhost sf_SOFTWARE]$ cd //u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 20812
-rw-r--r--. 1 oracle oinstall     1154 Oct 13 01:46 create_orcldb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct 26 20:45 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 13 02:09 hc_ORCLDB.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 28 11:54 hc_prod.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 12 23:13 hc_PRODP.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1463 Oct 13 01:40 initORCLDB.ora
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:50 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1123 Oct  8 19:55 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Oct  2 16:28 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct 13 01:46 lkORCLDB
-rw-r-----. 1 oracle oinstall       24 Sep 18 18:53 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  2 16:31 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Sep 18 18:55 orapwprod
-rw-r-----. 1 oracle oinstall     2048 Oct 26 20:18 orapwprodc
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 17:39 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall 10633216 Oct 28 12:13 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     2560 Oct 13 02:08 spfileORCLDB.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 26 20:45 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 28 11:54 spfileprod.ora
[oracle@localhost dbs]$ rm orapwprodc
[oracle@localhost dbs]$ ll
total 20808
-rw-r--r--. 1 oracle oinstall     1154 Oct 13 01:46 create_orcldb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct 26 20:45 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 13 02:09 hc_ORCLDB.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 28 11:54 hc_prod.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 12 23:13 hc_PRODP.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1463 Oct 13 01:40 initORCLDB.ora
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:50 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1123 Oct  8 19:55 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Oct  2 16:28 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct 13 01:46 lkORCLDB
-rw-r-----. 1 oracle oinstall       24 Sep 18 18:53 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  2 16:31 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Sep 18 18:55 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 17:39 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall 10633216 Oct 28 12:13 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     2560 Oct 13 02:08 spfileORCLDB.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 26 20:45 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 28 11:54 spfileprod.ora
[oracle@localhost dbs]$ scp orapwprod oracle@192.168.31.36:/u01/app/oracle/product/19.0.0/dbhome_1/dbs
oracle@192.168.31.36's password:
orapwprod                                                                                100% 2048     1.0MB/s   00:00
[oracle@localhost dbs]$


_**VM 5 WHERE THE DATABASE PROD IS TO BE RESTORED TERMINAL 1**_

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

Last login: Tue Oct 28 12:02:31 2025
[oracle@localhost ~]$ cd /uo1
-bash: cd: /uo1: No such file or directory
[oracle@localhost ~]$ cd /u01
[oracle@localhost u01]$ ll
total 0
drwxr-xr-x. 4 oracle oinstall 40 Oct 11 01:34 app
drwxr-xr-x. 2 oracle oinstall  6 Oct 27 16:41 log
[oracle@localhost u01]$ cd log
[oracle@localhost log]$ ll
total 0
[oracle@localhost log]$ rm log
rm: cannot remove ‘log’: No such file or directory
[oracle@localhost log]$ rmdir log
rmdir: failed to remove ‘log’: No such file or directory
[oracle@localhost log]$ pwd
/u01/log
[oracle@localhost log]$ cd ..
[oracle@localhost u01]$ pwd
/u01
[oracle@localhost u01]$ rmdir log
[oracle@localhost u01]$ ll
total 0
drwxr-xr-x. 4 oracle oinstall 40 Oct 11 01:34 app
[oracle@localhost u01]$ mkdir -p app/log
[oracle@localhost u01]$ pwd
/u01
[oracle@localhost u01]$ cd app
[oracle@localhost app]$ ll
total 4
drwxr-xr-x.  2 oracle oinstall    6 Oct 28 12:05 log
drwxr-xr-x. 10 oracle oinstall 4096 Oct 11 01:40 oracle
drwxrwx---.  4 oracle oinstall   78 Oct 27 16:35 oraInventory
[oracle@localhost app]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost app]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Oct 28 12:57:29 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> create pfile from spfile;

File created.

SQL> !
[oracle@localhost app]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 10752
-rw-r--r--. 1 oracle oinstall     1137 Oct 12 20:46 create_mydb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 23 19:17 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 27 12:11 hc_orcld.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 28 12:52 hc_prod.dat
-rw-r--r--. 1 oracle oinstall     1467 Oct 12 20:41 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall       17 Oct 27 11:59 initorcld.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct 11 02:21 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1130 Oct 28 12:57 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Oct 12 20:09 lkMYDB
-rw-r-----. 1 oracle oinstall       24 Oct 27 12:09 lkORCLD
-rw-r-----. 1 oracle oinstall       24 Oct 27 16:19 lkPRODC
-rw-r-----. 1 oracle oinstall     2048 Oct 11 01:58 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct 27 11:57 orapworcld
-rw-r-----. 1 oracle oinstall     2048 Oct 28 12:21 orapwprod
-rw-r-----. 1 oracle oinstall 10928128 Oct 27 12:11 snapcf_orcld.f
-rw-r-----. 1 oracle oinstall     2560 Oct 12 21:21 spfileMYDB.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 27 12:12 spfileorcld.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 28 12:56 spfileprod.ora
[oracle@localhost dbs]$ cat initprod.ora
prod.__data_transfer_cache_size=0
prod.__db_cache_size=520093696
prod.__inmemory_ext_roarea=0
prod.__inmemory_ext_rwarea=0
prod.__java_pool_size=16777216
prod.__large_pool_size=16777216
prod.__oracle_base='/u01/app/oracle'#ORACLE_BASE set from environment
prod.__pga_aggregate_target=620756992
prod.__sga_target=922746880
prod.__shared_io_pool_size=50331648
prod.__shared_pool_size=268435456
prod.__streams_pool_size=33554432
prod.__unified_pga_pool_size=0
*.audit_file_dest='/u01/app/oracle/admin/prod/adump'
*.audit_trail='db'
*.compatible='19.0.0'
*.control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/fast_recovery_area/PROD/control02.ctl','/u01/               app/log/control03.ctl'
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
[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/admin/prod/adump /u01/app/oracle/oradata/PROD /u01/app/oracle/fast_recovery_area/PROD
[oracle@localhost dbs]$


_**VM 5 WHERE THE DATABASE PROD IS TO BE RESTORED TERMINAL 2**_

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

Last login: Tue Oct 28 12:06:35 2025 from anirbanbasak.lan
[oracle@localhost ~]$ su root
Password:
[root@localhost oracle]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G     0  1.8G   0% /dev/shm
tmpfs                1.8G  9.7M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   38G   29G  8.1G  79% /
/dev/mapper/ol-home   19G   39M   19G   1% /home
/dev/sda1           1014M  343M  672M  34% /boot
SOFTWARE             493G  402G   91G  82% /media/sf_SOFTWARE
tmpfs                363M   32K  363M   1% /run/user/54321
/dev/sr0              59M   59M     0 100% /run/media/oracle/VBox_GAs_7.1.12
[root@localhost oracle]# cd /media/sf_SOFTWARE
[root@localhost sf_SOFTWARE]# ll
total 2987996
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 autobackup
drwxrwx---. 1 root vboxsf          0 Oct 28 12:15 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  4 13:02 LINUX.X64_193000_db_home.zip
[root@localhost sf_SOFTWARE]# cd /u02
[root@localhost u02]# ll
total 0
[root@localhost u02]# cp -r autobackup /u02
cp: cannot stat ‘autobackup’: No such file or directory
[root@localhost u02]# pwd
/u02
[root@localhost u02]# cd ..
[root@localhost /]# pwd
/
[root@localhost /]# cp -r autobackup /u02
cp: cannot stat ‘autobackup’: No such file or directory
[root@localhost /]# cp -r autobackup u02
cp: cannot stat ‘autobackup’: No such file or directory
[root@localhost /]# rm -r /u02
rm: remove directory ‘/u02’? yes
[root@localhost /]# ll
total 36
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 bin -> usr/bin
dr-xr-xr-x.   5 root   root      4096 Oct 14 14:40 boot
drwxr-xr-x.  20 root   root      3360 Oct 28 12:01 dev
drwxr-xr-x. 178 root   root     12288 Oct 28 12:02 etc
drwxr-xr-x.   4 root   root        41 Oct 11 01:12 home
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 lib -> usr/lib
lrwxrwxrwx.   1 root   root         9 Oct 11 00:41 lib64 -> usr/lib64
drwxr-xr-x.   3 root   root        25 Oct 11 01:05 media
drwxr-xr-x.   2 root   root         6 Apr 11  2018 mnt
drwxr-xr-x.   5 root   root        65 Oct 11 01:37 opt
dr-xr-xr-x. 305 root   root         0 Oct 28 12:01 proc
dr-xr-x---.  17 root   root      4096 Oct 28 12:22 root
drwxr-xr-x.  56 root   root      1640 Oct 28 12:03 run
lrwxrwxrwx.   1 root   root         8 Oct 11 00:41 sbin -> usr/sbin
drwxr-xr-x.   2 root   root         6 Apr 11  2018 srv
dr-xr-xr-x.  13 root   root         0 Oct 28 12:01 sys
drwxrwxrwt.  18 root   root      4096 Oct 28 12:22 tmp
drwxr-xr-x.   3 oracle oinstall    17 Oct 28 12:05 u01
drwxr-xr-x.  13 root   root      4096 Oct 11 00:41 usr
drwxr-xr-x.  24 root   root      4096 Oct 11 01:01 var
[root@localhost /]# mkdir /u02
[root@localhost /]# cp -r autobackup /u02
cp: cannot stat ‘autobackup’: No such file or directory
[root@localhost /]# ll
total 36
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 bin -> usr/bin
dr-xr-xr-x.   5 root   root      4096 Oct 14 14:40 boot
drwxr-xr-x.  20 root   root      3360 Oct 28 12:01 dev
drwxr-xr-x. 178 root   root     12288 Oct 28 12:02 etc
drwxr-xr-x.   4 root   root        41 Oct 11 01:12 home
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 lib -> usr/lib
lrwxrwxrwx.   1 root   root         9 Oct 11 00:41 lib64 -> usr/lib64
drwxr-xr-x.   3 root   root        25 Oct 11 01:05 media
drwxr-xr-x.   2 root   root         6 Apr 11  2018 mnt
drwxr-xr-x.   5 root   root        65 Oct 11 01:37 opt
dr-xr-xr-x. 303 root   root         0 Oct 28 12:01 proc
dr-xr-x---.  17 root   root      4096 Oct 28 12:22 root
drwxr-xr-x.  56 root   root      1640 Oct 28 12:03 run
lrwxrwxrwx.   1 root   root         8 Oct 11 00:41 sbin -> usr/sbin
drwxr-xr-x.   2 root   root         6 Apr 11  2018 srv
dr-xr-xr-x.  13 root   root         0 Oct 28 12:01 sys
drwxrwxrwt.  18 root   root      4096 Oct 28 12:22 tmp
drwxr-xr-x.   3 oracle oinstall    17 Oct 28 12:05 u01
drwxr-xr-x.   2 root   root         6 Oct 28 12:45 u02
drwxr-xr-x.  13 root   root      4096 Oct 11 00:41 usr
drwxr-xr-x.  24 root   root      4096 Oct 11 01:01 var
[root@localhost /]# cp -r /media/sf_SOFTWARE/autobackup /u02
[root@localhost /]# cp -r /media/sf_SOFTWARE/backupset /u02
[root@localhost /]# chown -R oracle:oinstall /u02
[root@localhost /]# chmod -R 775 /u02
[root@localhost /]# pwd
/
[root@localhost /]# cd /u02
[root@localhost u02]# ll
total 8
drwxrwxr-x. 8 oracle oinstall 4096 Oct 28 12:47 autobackup
drwxrwxr-x. 8 oracle oinstall 4096 Oct 28 12:48 backupset
[root@localhost u02]# cd autobackup
[root@localhost autobackup]# ll
total 0
drwxrwxr-x. 2 oracle oinstall 46 Oct 28 12:47 2025_09_22
drwxrwxr-x. 2 oracle oinstall  6 Oct 28 12:47 2025_10_22
drwxrwxr-x. 2 oracle oinstall  6 Oct 28 12:47 2025_10_23
drwxrwxr-x. 2 oracle oinstall 46 Oct 28 12:47 2025_10_25
drwxrwxr-x. 2 oracle oinstall  6 Oct 28 12:47 2025_10_26
drwxrwxr-x. 2 oracle oinstall 46 Oct 28 12:47 2025_10_28
[root@localhost autobackup]# cd 2025_10_28
[root@localhost 2025_10_28]# ll
total 10496
-rwxrwxr-x. 1 oracle oinstall 10747904 Oct 28 12:47 o1_mf_s_1215692027_nj0sk44d_.bkp
[root@localhost 2025_10_28]# su oracle
[oracle@localhost 2025_10_28]$ cat /etc/oratab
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
orcld:/u01/app/oracle/product/19.0.0/dbhome_1:N
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N



[oracle@localhost 2025_10_28]$


_**TERMINAL 3 IN VM 5 WHERE THE DATABASE IS RESTORED:**_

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

Last login: Tue Oct 28 12:03:28 2025 from anirbanbasak.lan
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/
[oracle@localhost dbhome_1]$ cd bin
[oracle@localhost bin]$ ./dbca
[oracle@localhost bin]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/bin
[oracle@localhost bin]$ cd dbs
-bash: cd: dbs: No such file or directory
[oracle@localhost bin]$ cd ..
[oracle@localhost dbhome_1]$ cd dbs
[oracle@localhost dbs]$ ll
total 10740
-rw-r--r--. 1 oracle oinstall     1137 Oct 12 20:46 create_mydb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 23 19:17 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 27 12:11 hc_orcld.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 28 12:10 hc_prod.dat
-rw-r--r--. 1 oracle oinstall     1467 Oct 12 20:41 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall       17 Oct 27 11:59 initorcld.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct 11 02:21 initorcl.ora
-rw-r-----. 1 oracle oinstall       24 Oct 12 20:09 lkMYDB
-rw-r-----. 1 oracle oinstall       24 Oct 27 12:09 lkORCLD
-rw-r-----. 1 oracle oinstall       24 Oct 27 16:19 lkPRODC
-rw-r-----. 1 oracle oinstall     2048 Oct 11 01:58 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct 27 11:57 orapworcld
-rw-r-----. 1 oracle oinstall 10928128 Oct 27 12:11 snapcf_orcld.f
-rw-r-----. 1 oracle oinstall     2560 Oct 12 21:21 spfileMYDB.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 27 12:12 spfileorcld.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 23 22:01 spfileorcl.ora
[oracle@localhost dbs]$ rm hc_prod.dat
[oracle@localhost dbs]$ ll
total 10736
-rw-r--r--. 1 oracle oinstall     1137 Oct 12 20:46 create_mydb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 23 19:17 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 27 12:11 hc_orcld.dat
-rw-r--r--. 1 oracle oinstall     1467 Oct 12 20:41 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall       17 Oct 27 11:59 initorcld.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct 11 02:21 initorcl.ora
-rw-r-----. 1 oracle oinstall       24 Oct 12 20:09 lkMYDB
-rw-r-----. 1 oracle oinstall       24 Oct 27 12:09 lkORCLD
-rw-r-----. 1 oracle oinstall       24 Oct 27 16:19 lkPRODC
-rw-r-----. 1 oracle oinstall     2048 Oct 11 01:58 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct 27 11:57 orapworcld
-rw-r-----. 1 oracle oinstall 10928128 Oct 27 12:11 snapcf_orcld.f
-rw-r-----. 1 oracle oinstall     2560 Oct 12 21:21 spfileMYDB.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 27 12:12 spfileorcld.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 23 22:01 spfileorcl.ora
[oracle@localhost dbs]$ ls -ltr
total 10740
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall     2048 Oct 11 01:58 orapworcl
-rw-r--r--. 1 oracle oinstall     1094 Oct 11 02:21 initorcl.ora
-rw-r-----. 1 oracle oinstall       24 Oct 12 20:09 lkMYDB
-rw-r--r--. 1 oracle oinstall     1467 Oct 12 20:41 initMYDB.ora
-rw-r--r--. 1 oracle oinstall     1137 Oct 12 20:46 create_mydb.sql
-rw-r-----. 1 oracle oinstall     2560 Oct 12 21:21 spfileMYDB.ora
-rw-rw----. 1 oracle oinstall     1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 23 19:17 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     2048 Oct 27 11:57 orapworcld
-rw-r--r--. 1 oracle oinstall       17 Oct 27 11:59 initorcld.ora
-rw-r-----. 1 oracle oinstall       24 Oct 27 12:09 lkORCLD
-rw-rw----. 1 oracle oinstall     1544 Oct 27 12:11 hc_orcld.dat
-rw-r-----. 1 oracle oinstall 10928128 Oct 27 12:11 snapcf_orcld.f
-rw-r-----. 1 oracle oinstall     3584 Oct 27 12:12 spfileorcld.ora
-rw-r-----. 1 oracle oinstall       24 Oct 27 16:19 lkPRODC
-rw-r-----. 1 oracle oinstall     2048 Oct 28 12:21 orapwprod
[oracle@localhost dbs]$ cd /u02
[oracle@localhost u02]$ ll
total 0
drwxrwxr-x. 6 oracle oinstall 78 Oct 25 21:33 autobackup
drwxrwxr-x. 6 oracle oinstall 78 Oct 25 21:34 backupset
[oracle@localhost u02]$ rm -r autobackup
[oracle@localhost u02]$ rm -r backupset
[oracle@localhost u02]$ ll
total 0
[oracle@localhost u02]$  rm /u02
rm: cannot remove ‘/u02’: Is a directory
[oracle@localhost u02]$ rm -r /u02
rm: cannot remove ‘/u02’: Permission denied
[oracle@localhost u02]$ pwd
/u02
[oracle@localhost u02]$ cd ..
[oracle@localhost /]$ pwd
/
[oracle@localhost /]$ rm -r /u02
rm: cannot remove ‘/u02’: Permission denied
[oracle@localhost /]$ pwd
/
[oracle@localhost /]$ ll
total 36
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 bin -> usr/bin
dr-xr-xr-x.   5 root   root      4096 Oct 14 14:40 boot
drwxr-xr-x.  20 root   root      3360 Oct 28 12:01 dev
drwxr-xr-x. 178 root   root     12288 Oct 28 12:02 etc
drwxr-xr-x.   4 root   root        41 Oct 11 01:12 home
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 lib -> usr/lib
lrwxrwxrwx.   1 root   root         9 Oct 11 00:41 lib64 -> usr/lib64
drwxr-xr-x.   3 root   root        25 Oct 11 01:05 media
drwxr-xr-x.   2 root   root         6 Apr 11  2018 mnt
drwxr-xr-x.   5 root   root        65 Oct 11 01:37 opt
dr-xr-xr-x. 305 root   root         0 Oct 28 12:01 proc
dr-xr-x---.  17 root   root      4096 Oct 28 12:22 root
drwxr-xr-x.  56 root   root      1640 Oct 28 12:03 run
lrwxrwxrwx.   1 root   root         8 Oct 11 00:41 sbin -> usr/sbin
drwxr-xr-x.   2 root   root         6 Apr 11  2018 srv
dr-xr-xr-x.  13 root   root         0 Oct 28 12:01 sys
drwxrwxrwt.  18 root   root      4096 Oct 28 12:22 tmp
drwxr-xr-x.   3 oracle oinstall    17 Oct 28 12:05 u01
drwxrwxr-x.   2 oracle oinstall     6 Oct 28 12:23 u02
drwxr-xr-x.  13 root   root      4096 Oct 11 00:41 usr
drwxr-xr-x.  24 root   root      4096 Oct 11 01:01 var
[oracle@localhost /]$ rmdir u02
rmdir: failed to remove ‘u02’: Permission denied
[oracle@localhost /]$ chown root:root /u02
chown: changing ownership of ‘/u02’: Operation not permitted
[oracle@localhost /]$ rm -r u02
rm: cannot remove ‘u02’: Permission denied
[oracle@localhost /]$ rm -p /u02
rm: invalid option -- 'p'
Try 'rm --help' for more information.
[oracle@localhost /]$ pwd
/
[oracle@localhost /]$ rm -rf /u02
rm: cannot remove ‘/u02’: Permission denied
[oracle@localhost /]$ chown -R root:root /u02
chown: changing ownership of ‘/u02’: Operation not permitted
[oracle@localhost /]$ cd /media/sf_SOFTWARE
-bash: cd: /media/sf_SOFTWARE: Permission denied
[oracle@localhost /]$ pwd
/
[oracle@localhost /]$ cd /u02
[oracle@localhost u02]$ ll
total 8
drwxrwxr-x. 8 oracle oinstall 4096 Oct 28 12:47 autobackup
drwxrwxr-x. 8 oracle oinstall 4096 Oct 28 12:48 backupset
[oracle@localhost u02]$ vi /etc/oratab
[oracle@localhost u02]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost u02]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Tue Oct 28 12:52:09 2025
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

RMAN> restore spfile from '/u02/autobackup/o1_mf_s_1215692027_nj0sk44d_.bkp';

Starting restore at 28-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of restore command at 10/28/2025 12:55:10
RMAN-06172: no AUTOBACKUP found or specified handle is not a valid copy or piece

RMAN>  restore spfile from '/u02/autobackup/2025_10_28/o1_mf_s_1215692027_nj0sk44d_.bkp'
2> ;

Starting restore at 28-OCT-25
using channel ORA_DISK_1

channel ORA_DISK_1: restoring spfile from AUTOBACKUP /u02/autobackup/2025_10_28/o1_mf_s_1215692027_nj0sk44d_.bkp
channel ORA_DISK_1: SPFILE restore from AUTOBACKUP complete
Finished restore at 28-OCT-25

RMAN> shutdown immediate;

Oracle instance shut down

RMAN> startup nomount;

connected to target database (not started)
Oracle instance started

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                956301312 bytes
Database Buffers             570425344 bytes
Redo Buffers                   7876608 bytes

RMAN> restore controlfile from '/u02/autobackup/2025_10_28/o1_mf_s_1215692027_nj0sk44d_.bkp';

Starting restore at 28-OCT-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: restoring control file
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/PROD/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/PROD/control02.ctl
output file name=/u01/app/log/control03.ctl
Finished restore at 28-OCT-25

RMAN> alter database mount;

released channel: ORA_DISK_1
Statement processed

RMAN> catalog start with '/u02';

Starting implicit crosscheck backup at 28-OCT-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=44 device type=DISK
Crosschecked 3 objects
Finished implicit crosscheck backup at 28-OCT-25

Starting implicit crosscheck copy at 28-OCT-25
using channel ORA_DISK_1
Finished implicit crosscheck copy at 28-OCT-25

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
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_26/o1_mf_1_5_nhwgndck_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_28/o1_mf_1_6_nj0s7gr5_.arc

searching for all files that match the pattern /u02

List of Files Unknown to the Database
=====================================
File Name: /u02/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bkp
File Name: /u02/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp
File Name: /u02/autobackup/2025_10_28/o1_mf_s_1215692027_nj0sk44d_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp
File Name: /u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp
File Name: /u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211327_nhsw0zk3_.bkp
File Name: /u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp
File Name: /u02/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp
File Name: /u02/backupset/2025_10_28/o1_mf_annnn_TAG20251028T121244_nj0sh575_.bkp
File Name: /u02/backupset/2025_10_28/o1_mf_annnn_TAG20251028T121346_nj0sk2jg_.bkp
File Name: /u02/backupset/2025_10_28/o1_mf_nnndf_TAG20251028T121300_nj0sho9l_.bkp

Do you really want to catalog the above files (enter YES or NO)? yes
cataloging files...
cataloging done

List of Cataloged Files
=======================
File Name: /u02/autobackup/2025_10_28/o1_mf_s_1215692027_nj0sk44d_.bkp
File Name: /u02/backupset/2025_10_28/o1_mf_annnn_TAG20251028T121244_nj0sh575_.bkp
File Name: /u02/backupset/2025_10_28/o1_mf_annnn_TAG20251028T121346_nj0sk2jg_.bkp
File Name: /u02/backupset/2025_10_28/o1_mf_nnndf_TAG20251028T121300_nj0sho9l_.bkp

List of Files Which Were Not Cataloged
=======================================
File Name: /u02/autobackup/2025_09_22/o1_mf_s_1212526721_nf2tsb5t_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 624007897  Database Name: PROD
File Name: /u02/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 627048092  Database Name: PROD
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205801_nf2tr1yt_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 624007897  Database Name: PROD
File Name: /u02/backupset/2025_09_22/o1_mf_annnn_TAG20250922T205840_nf2ts8m7_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 624007897  Database Name: PROD
File Name: /u02/backupset/2025_09_22/o1_mf_nnndf_TAG20250922T205805_nf2tr590_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 624007897  Database Name: PROD
File Name: /u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211327_nhsw0zk3_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 627048092  Database Name: PROD
File Name: /u02/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 627048092  Database Name: PROD
File Name: /u02/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp
  RMAN-07518: Reason: Foreign database file DBID: 627048092  Database Name: PROD

RMAN> restore database;

Starting restore at 28-OCT-25
using channel ORA_DISK_1

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/PROD/system01.dbf
channel ORA_DISK_1: restoring datafile 00002 to /u01/app/oracle/oradata/PROD/dev02.dbf
channel ORA_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/PROD/sysaux01.dbf
channel ORA_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/PROD/undotbs01.dbf
channel ORA_DISK_1: restoring datafile 00005 to /u01/app/oracle/oradata/PROD/dev01.dbf
channel ORA_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: restoring datafile 00008 to /u01/app/oracle/oradata/PROD/dev03.dbf
channel ORA_DISK_1: restoring datafile 00009 to /u01/app/oracle/oradata/PROD/udoy01.dbf
channel ORA_DISK_1: restoring datafile 00010 to /u01/app/oracle/oradata/PROD/udoy02.dbf
channel ORA_DISK_1: restoring datafile 00011 to /u01/app/oracle/oradata/PROD/udoy03.dbf
channel ORA_DISK_1: restoring datafile 00012 to /u01/app/oracle/oradata/PROD/amit01.dbf
channel ORA_DISK_1: restoring datafile 00013 to /u01/app/oracle/oradata/PROD/amit02.dbf
channel ORA_DISK_1: restoring datafile 00014 to /u01/app/oracle/oradata/PROD/amit03.dbf
channel ORA_DISK_1: restoring datafile 00015 to /u01/app/oracle/oradata/PROD/avik01.dbf
channel ORA_DISK_1: restoring datafile 00016 to /u01/app/oracle/oradata/PROD/avik02.dbf
channel ORA_DISK_1: restoring datafile 00017 to /u01/app/oracle/oradata/PROD/avik03.dbf
channel ORA_DISK_1: restoring datafile 00018 to /u01/app/oracle/oradata/PROD/stock01.dbf
channel ORA_DISK_1: reading from backup piece /u02/backupset/2025_10_28/o1_mf_nnndf_TAG20251028T121300_nj0sho9l_.bkp
channel ORA_DISK_1: piece handle=/u02/backupset/2025_10_28/o1_mf_nnndf_TAG20251028T121300_nj0sho9l_.bkp tag=TAG20251028T121300
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:45
Finished restore at 28-OCT-25

RMAN> recover database;

Starting recover at 28-OCT-25
using channel ORA_DISK_1

starting media recovery

channel ORA_DISK_1: starting archived log restore to default destination
channel ORA_DISK_1: restoring archived log
archived log thread=1 sequence=41
channel ORA_DISK_1: reading from backup piece /u02/backupset/2025_10_28/o1_mf_annnn_TAG20251028T121346_nj0sk2jg_.bkp
channel ORA_DISK_1: piece handle=/u02/backupset/2025_10_28/o1_mf_annnn_TAG20251028T121346_nj0sk2jg_.bkp tag=TAG20251028T121346
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_28/o1_mf_1_41_nj0whsm4_.arc thread=1 sequence=41
channel default: deleting archived log(s)
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_10_28/o1_mf_1_41_nj0whsm4_.arc RECID=38 STAMP=1215695057
unable to find archived log
archived log thread=1 sequence=42
RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of recover command at 10/28/2025 13:04:19
RMAN-06054: media recovery requesting unknown archived log for thread 1 with sequence 42 and starting SCN of 3487773

RMAN> alter database open resetlogs;

Statement processed

RMAN> exit


Recovery Manager complete.
[oracle@localhost u02]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Oct 28 13:06:35 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select name,open_mode from v$database;

NAME      OPEN_MODE
--------- --------------------
PROD      READ WRITE

SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf
/u01/app/oracle/oradata/PROD/dev02.dbf
/u01/app/oracle/oradata/PROD/sysaux01.dbf
/u01/app/oracle/oradata/PROD/undotbs01.dbf
/u01/app/oracle/oradata/PROD/dev01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf
/u01/app/oracle/oradata/PROD/dev03.dbf
/u01/app/oracle/oradata/PROD/udoy01.dbf
/u01/app/oracle/oradata/PROD/udoy02.dbf
/u01/app/oracle/oradata/PROD/udoy03.dbf
/u01/app/oracle/oradata/PROD/amit01.dbf

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/amit02.dbf
/u01/app/oracle/oradata/PROD/amit03.dbf
/u01/app/oracle/oradata/PROD/avik01.dbf
/u01/app/oracle/oradata/PROD/avik02.dbf
/u01/app/oracle/oradata/PROD/avik03.dbf
/u01/app/oracle/oradata/PROD/stock01.dbf

17 rows selected.

_**DATABASE PROD RESTORED FINALLY FROM VM 2 TO VM 5:**_



