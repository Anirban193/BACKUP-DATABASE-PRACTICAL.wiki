SQL> !
[oracle@localhost ~]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Oct 6 22:10:55 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1740999303)

RMAN> backup database;

Starting backup at 06-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=109 device type=DISK
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/ORCL/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T221115_ng7w9ckc_.bkp tag=TAG20251006T221115 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:55
Finished backup at 06-OCT-25

Starting Control File and SPFILE Autobackup at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213827130_ng7wc3c0_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 06-OCT-25

RMAN>

RMAN> EXIT


Recovery Manager complete.
[oracle@localhost ~]$ rman

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Oct 6 22:18:02 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

RMAN> connect target

connected to target database: ORCL (DBID=1740999303)

RMAN> shu immediate

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-00558: error encountered while parsing input commands
RMAN-01009: syntax error: found "identifier": expecting one of: "advise, allocate, alter, analyze, associate statistics, audit, backup, begin, @, call, catalog, change, comment, commit, configure, connect, convert, copy, create, create catalog, create global, create or replace global, create or replace script, create script, crosscheck, declare, delete, delete from, describe, describe catalog, disassociate statistics, drop, drop catalog, drop database, duplicate, exit, explain plan, flashback, flashback table, grant, grant catalog, grant register, host, import, insert, list, lock, merge, mount, noaudit, open, print, purge, quit, recover, register, release"
RMAN-01008: the bad identifier was: shu
RMAN-01007: at line 1 column 1 file: standard input

RMAN> shutdown immediate

using target database control file instead of recovery catalog
database closed
database dismounted
Oracle instance shut down

RMAN> startup

connected to target database (not started)
Oracle instance started
database mounted
database opened

Total System Global Area    1140849904 bytes

Fixed Size                     8895728 bytes
Variable Size                301989888 bytes
Database Buffers             822083584 bytes
Redo Buffers                   7880704 bytes

SQL> conn / as sysdba
ERROR:
ORA-03113: end-of-file on communication channel
Process ID: 0
Session ID: 82 Serial number: 21045


Connected.
SQL> show user
USER is "SYS"
SQL> archive loglist
SP2-0734: unknown command beginning "archive lo..." - rest of line ignored.
SQL> archive log list;
Database log mode              Archive Mode
Automatic archival             Enabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     11
Next log sequence to archive   13
Current log sequence           13

TO CHECK THE PHYSICAL CREATION OF AUTOBACKUP AND BACKUPSET FILE IN FAST_RECOVERY_AREA

   ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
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

Last login: Mon Oct  6 19:33:17 2025 from anirbanbasak.lan
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/fast_recovery_area/ORCL
[oracle@localhost ORCL]$ ll
total 10352
drwxr-x---. 7 oracle oinstall       96 Oct  6 19:34 archivelog
drwxr-x---. 5 oracle oinstall       60 Oct  6 19:54 autobackup
drwxr-x---. 4 oracle oinstall       42 Oct  6 22:11 backupset
-rw-r-----. 1 oracle oinstall 10600448 Oct  6 22:34 control02.ctl
drwxr-x---. 2 oracle oinstall        6 Sep 30 21:09 onlinelog
[oracle@localhost ORCL]$

[oracle@localhost ORCL]$ cd autobackup
[oracle@localhost autobackup]$ ll
total 0
drwxr-x---. 2 oracle oinstall 46 Oct  2 19:12 2025_10_02
drwxr-x---. 2 oracle oinstall 46 Oct  5 20:26 2025_10_05
drwxr-x---. 2 oracle oinstall 86 Oct  6 22:12 2025_10_06
[oracle@localhost autobackup]$

[oracle@localhost autobackup]$ cd 2025_10_02
[oracle@localhost 2025_10_02]$ ll
total 10464
-rw-r-----. 1 oracle oinstall 10715136 Oct  2 19:12 o1_mf_s_1213470735_nfx09r42_.bkp
[oracle@localhost 2025_10_02]$

[oracle@localhost 2025_10_02]$ cd ..
[oracle@localhost autobackup]$ cd ..
[oracle@localhost ORCL]$ ll
total 10352
drwxr-x---. 7 oracle oinstall       96 Oct  6 19:34 archivelog
drwxr-x---. 5 oracle oinstall       60 Oct  6 19:54 autobackup
drwxr-x---. 4 oracle oinstall       42 Oct  6 22:11 backupset
-rw-r-----. 1 oracle oinstall 10600448 Oct  6 22:40 control02.ctl
drwxr-x---. 2 oracle oinstall        6 Sep 30 21:09 onlinelog
[oracle@localhost ORCL]$ cd backupset
[oracle@localhost backupset]$ ll
total 4
drwxr-x---. 2 oracle oinstall 4096 Oct  2 19:12 2025_10_02
drwxr-x---. 2 oracle oinstall   58 Oct  6 22:11 2025_10_06
[oracle@localhost backupset]$ cd 2025_10_06
[oracle@localhost 2025_10_06]$ ll
total 1323208
-rw-r-----. 1 oracle oinstall 1354964992 Oct  6 22:12 o1_mf_nnndf_TAG20251006T221115_ng7w9ckc_.bkp
[oracle@localhost 2025_10_06]$

RMAN> backup spfile;

Starting backup at 06-OCT-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=68 device type=DISK
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
including current SPFILE in backup set
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnsnf_TAG20251006T225454_ng7yv6wd_.bkp tag=TAG20251006T225454 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 06-OCT-25

Starting Control File and SPFILE Autobackup at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213829695_ng7yv85k_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 06-OCT-25

RMAN> backup current controlfile;

Starting backup at 06-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
including current control file in backup set
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_ncnnf_TAG20251006T225622_ng7yxzm6_.bkp tag=TAG20251006T225622 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 06-OCT-25

Starting Control File and SPFILE Autobackup at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213829784_ng7yy0wl_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 06-OCT-25

TO TAKE BACKUP OF DATA FILES FIRST WE HAVE TO SEE THE DATA FILES FROM DBA_DATA_FILES;

SQL> desc dba_data_files
 Name                                                                                        Null?    Type
 -----------------------------------------------------------------------------------       ------------------------------ -------- --------------------------------------------       --------------------------------
 FILE_NAME                                                                                    VARCHAR2(513)
 FILE_ID                                                                                      NUMBER
 TABLESPACE_NAME                                                                              VARCHAR2(30)
 BYTES                                                                                        NUMBER
 BLOCKS                                                                                       NUMBER
 STATUS                                                                                       VARCHAR2(9)
 RELATIVE_FNO                                                                                 NUMBER
 AUTOEXTENSIBLE                                                                               VARCHAR2(3)
 MAXBYTES                                                                                     NUMBER
 MAXBLOCKS                                                                                    NUMBER
 INCREMENT_BY                                                                                 NUMBER
 USER_BYTES                                                                                   NUMBER
 USER_BLOCKS                                                                                  NUMBER
 ONLINE_STATUS                                                                                VARCHAR2(7)
 LOST_WRITE_PROTECT                                                                           VARCHAR2(7)

SQL> col name for a15
SQL>
SQL>
SQL>
RMAN> backup datafile '/u01/app/oracle/oradata/ORCL/users01.dbf';

Starting backup at 06-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T230824_ng7znjrc_.bkp tag=TAG20251006T230824 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 06-OCT-25

Starting Control File and SPFILE Autobackup at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830505_ng7znl41_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 06-OCT-25

TAKING BACKUP BY GIVING FILE_ID OF USERS DATAFILE:

RMAN>  backup datafile 1,2,3,4,5;

Starting backup at 06-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231154_ng7zv2qd_.bkp tag=TAG20251006T231154 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:55
Finished backup at 06-OCT-25

Starting Control File and SPFILE Autobackup at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830769_ng7zwt7y_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 06-OCT-25

RMAN>  backup datafile 7,8,9,10;

Starting backup at 06-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00010 name=/u01/app/oracle/oradata/ORCL/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231334_ng7zy70g_.bkp tag=TAG20251006T231334 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:03
Finished backup at 06-OCT-25

Starting Control File and SPFILE Autobackup at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830818_ng7zyb8h_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 06-OCT-25

RMAN> backup database plus archivelog;


Starting backup at 06-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1213470664
input archived log thread=1 sequence=6 RECID=2 STAMP=1213470734
input archived log thread=1 sequence=7 RECID=3 STAMP=1213472014
input archived log thread=1 sequence=8 RECID=4 STAMP=1213472148
input archived log thread=1 sequence=9 RECID=5 STAMP=1213472148
input archived log thread=1 sequence=10 RECID=6 STAMP=1213518546
input archived log thread=1 sequence=11 RECID=7 STAMP=1213731960
input archived log thread=1 sequence=12 RECID=8 STAMP=1213826417
input archived log thread=1 sequence=13 RECID=9 STAMP=1213830985
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T231625_ng803lf2_.bkp tag=TAG20251006T231625 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 06-OCT-25

Starting backup at 06-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/ORCL/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231641_ng8041qc_.bkp tag=TAG20251006T231641 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:55
Finished backup at 06-OCT-25

Starting backup at 06-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=14 RECID=10 STAMP=1213831056
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T231737_ng805s44_.bkp tag=TAG20251006T231737 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 06-OCT-25

Starting Control File and SPFILE Autobackup at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213831058_ng805tf3_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 06-OCT-25

TAKING BACKUP OF ANY PARTICULAR LOG SEQUENCE:

RMAN> backup archivelog sequence 13;

Starting backup at 06-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=13 RECID=9 STAMP=1213830985
channel ORA_DISK_1: starting piece 1 at 06-OCT-25
channel ORA_DISK_1: finished piece 1 at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T232730_ng80rblg_.bkp tag=TAG20251006T232730 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 06-OCT-25

Starting Control File and SPFILE Autobackup at 06-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213831651_ng80rctv_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 06-OCT-25

RMAN> backup incremental level 0 database;

Starting backup at 07-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 0 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/ORCL/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T011450_ng871lfo_.bkp tag=TAG20251007T011450 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:55
Finished backup at 07-OCT-25

Starting Control File and SPFILE Autobackup at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838145_ng8739wv_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-OCT-25

RMAN> backup incremental level 1 database;

Starting backup at 07-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 1 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/ORCL/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T011842_ng878tcb_.bkp tag=TAG20251007T011842 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
Finished backup at 07-OCT-25

Starting Control File and SPFILE Autobackup at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838347_ng879mkp_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-OCT-25

RMAN> backup cumulative incremental level 1 database;

Starting backup at 07-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 1 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/ORCL/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T012141_ng87gg2d_.bkp tag=TAG20251007T012141 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:26
Finished backup at 07-OCT-25

Starting Control File and SPFILE Autobackup at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838527_ng87h789_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-OCT-25

RMAN> backup incremental level 0 datafile '/u01/app/oracle/oradata/ORCL/users01.dbf';

Starting backup at 07-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 0 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T012611_ng87pvvx_.bkp tag=TAG20251007T012611 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 07-OCT-25

Starting Control File and SPFILE Autobackup at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838772_ng87px3p_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-OCT-25

RMAN>  backup incremental level 0 datafile 1,2,3,4,5,7,8,9,10;

Starting backup at 07-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 0 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/ORCL/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T012703_ng87rhl1_.bkp tag=TAG20251007T012703 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:35
Finished backup at 07-OCT-25

Starting Control File and SPFILE Autobackup at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838858_ng87sm6r_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-OCT-25

RMAN>  backup cumulative incremental level 1 datafile 1,2,3,4,5,7,8,9;

Starting backup at 07-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 1 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T013055_ng87zrdv_.bkp tag=TAG20251007T013055 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
Finished backup at 07-OCT-25

Starting Control File and SPFILE Autobackup at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213839080_ng880k6o_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-OCT-25

RMAN> backup cumulative incremental level 1 datafile '/u01/app/oracle/oradata/ORCL/users01.dbf';

Starting backup at 07-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 1 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T013218_ng882btv_.bkp tag=TAG20251007T013218 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 07-OCT-25

Starting Control File and SPFILE Autobackup at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213839139_ng882d2x_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-OCT-25


_**HOW TO RESTORE AND RECOVER CONTROL FILE WHEN LOST/DELETED/REMOVED??**_

_**TERMIANL 1:**_


login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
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

Last login: Wed Oct  8 12:34:04 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Wed Oct 8 12:41:57 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Wed Oct 8 12:42:08 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1740999303)

RMAN> list backup;

using target database control file instead of recovery catalog

List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
41      44.16M     DISK        00:00:00     07-OCT-25
        BP Key: 41   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T130655
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_annnn_TAG20251007T130655_ng9jrq66_.bkp

  List of Archived Logs in backup set 41
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    13      2319696    06-OCT-25 2330644    06-OCT-25
  1    14      2330644    06-OCT-25 2330687    06-OCT-25
  1    15      2330687    06-OCT-25 2438981    07-OCT-25
  1    16      2438981    07-OCT-25 2446591    07-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
42      Full    1.26G      DISK        00:00:32     07-OCT-25
        BP Key: 42   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T130658
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnndf_TAG20251007T130658_ng9jrtj5_.bkp
  List of Datafiles in backup set 42
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2446603    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/system01.dbf
  2       Full 2446603    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha02.dbf
  3       Full 2446603    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sysaux01.dbf
  4       Full 2446603    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/undotbs01.dbf
  5       Full 2446603    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha01.dbf
  7       Full 2446603    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf
  8       Full 2446603    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/dev01.dbf
  9       Full 2446603    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/udoy01.dbf
  10      Full 2446603    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/stock01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
43      4.50K      DISK        00:00:00     07-OCT-25
        BP Key: 43   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T130733
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_annnn_TAG20251007T130733_ng9jsy1f_.bkp

  List of Archived Logs in backup set 43
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    17      2446591    07-OCT-25 2446624    07-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
44      Full    10.20M     DISK        00:00:00     07-OCT-25
        BP Key: 44   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T130735
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213880855_ng9jszlr_.bkp
  SPFILE Included: Modification time: 07-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2446637      Ckp time: 07-OCT-25

RMAN> delete backup;

allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=57 device type=DISK

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
41      41      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_annnn_TAG20251007T130655_ng9jrq66_.bkp
42      42      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnndf_TAG20251007T130658_ng9jrtj5_.bkp
43      43      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_annnn_TAG20251007T130733_ng9jsy1f_.bkp
44      44      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213880855_ng9jszlr_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_annnn_TAG20251007T130655_ng9jrq66_.bkp RECID=41 STAMP=1213880815
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnndf_TAG20251007T130658_ng9jrtj5_.bkp RECID=42 STAMP=1213880818
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_annnn_TAG20251007T130733_ng9jsy1f_.bkp RECID=43 STAMP=1213880854
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213880855_ng9jszlr_.bkp RECID=44 STAMP=1213880855
Deleted 4 objects


RMAN> backup database plus archivelog;


Starting backup at 08-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=13 RECID=9 STAMP=1213830985
input archived log thread=1 sequence=14 RECID=10 STAMP=1213831056
input archived log thread=1 sequence=15 RECID=11 STAMP=1213870575
input archived log thread=1 sequence=16 RECID=12 STAMP=1213880814
input archived log thread=1 sequence=17 RECID=13 STAMP=1213880853
input archived log thread=1 sequence=18 RECID=14 STAMP=1213965296
input archived log thread=1 sequence=19 RECID=15 STAMP=1213965776
channel ORA_DISK_1: starting piece 1 at 08-OCT-25
channel ORA_DISK_1: finished piece 1 at 08-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_08/o1_mf_annnn_TAG20251008T124256_ngd3qrff_.bkp tag=TAG20251008T124256 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 08-OCT-25

Starting backup at 08-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/ORCL/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 08-OCT-25
channel ORA_DISK_1: finished piece 1 at 08-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_08/o1_mf_nnndf_TAG20251008T124257_ngd3qsq9_.bkp tag=TAG20251008T124257 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:55
Finished backup at 08-OCT-25

Starting backup at 08-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=20 RECID=16 STAMP=1213965833
channel ORA_DISK_1: starting piece 1 at 08-OCT-25
channel ORA_DISK_1: finished piece 1 at 08-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_08/o1_mf_annnn_TAG20251008T124353_ngd3skdz_.bkp tag=TAG20251008T124353 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 08-OCT-25

Starting Control File and SPFILE Autobackup at 08-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_08/o1_mf_s_1213965834_ngd3slyr_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 08-OCT-25

TERMINAL 2

login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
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

Last login: Wed Oct  8 12:36:26 2025 from anirbanbasak.lan
[oracle@localhost ~]$ cd /u01/app/oracle/oradata/ORCL
[oracle@localhost ORCL]$ ll
total 2956192
-rw-r-----. 1 oracle oinstall  10600448 Oct  8 12:44 control01.ctl
-rw-r-----. 1 oracle oinstall  41951232 Oct  8 12:43 dev01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  8 12:42 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  8 12:43 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  8 12:43 redo03.log
-rw-r-----. 1 oracle oinstall  31465472 Oct  8 12:43 sha01.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  8 12:43 sha02.dbf
-rw-r-----. 1 oracle oinstall 314580992 Oct  8 12:43 stock01.dbf
-rw-r-----. 1 oracle oinstall 608182272 Oct  8 12:43 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  8 12:43 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Oct  6 22:00 temp01.dbf
-rw-r-----. 1 oracle oinstall  52436992 Oct  8 12:43 udoy01.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  8 12:43 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Oct  8 12:43 users01.dbf
[oracle@localhost ORCL]$ rm control01.ctl
[oracle@localhost ORCL]$


_**TERMINAL 3:**_


login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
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

Last login: Wed Oct  8 12:33:08 2025
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Wed Oct 8 12:34:25 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1140849904 bytes
Fixed Size                  8895728 bytes
Variable Size             301989888 bytes
Database Buffers          822083584 bytes
Redo Buffers                7880704 bytes
Database mounted.
Database opened.
SQL> select name,open_mode from v$database;

NAME      OPEN_MODE
--------- --------------------
ORCL      READ WRITE

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE    MEMBERS ARC
---------- ---------- ---------- ---------- ---------- ---------- ---
STATUS           FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME     CON_ID
---------------- ------------- --------- ------------ --------- ----------
         1          1         19  209715200        512          1 NO
CURRENT                2548230 08-OCT-25   1.8447E+19                    0

         2          1         17  209715200        512          1 YES
INACTIVE               2446591 07-OCT-25      2446624 07-OCT-25          0

         3          1         18  209715200        512          1 YES
INACTIVE               2446624 07-OCT-25      2548230 08-OCT-25          0


SQL> set line 200 pages 200
SQL> /

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE    MEMBERS ARC STATUS           FIRST_CHANGEM NEXT_CHANGE# NEXT_TIME          CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- ------------ --------- ----------
         1          1         19  209715200        512          1 NO  CURRENT                2548235        1.8447E+19                    0
         2          1         17  209715200        512          1 YES INACTIVE               2446595           2446624 07-OCT-25          0
         3          1         18  209715200        512          1 YES INACTIVE               2446625           2548230 08-OCT-25          0

SQL> select current_scn from v$database;

CURRENT_SCN
-----------
    2549384

SQL> select name from v$controlfile;

NAME
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
/u01/app/oracle/oradata/ORCL/control01.ctl
/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl

SQL> shutdown immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1140849904 bytes
Fixed Size                  8895728 bytes
Variable Size             301989888 bytes
Database Buffers          822083584 bytes
Redo Buffers                7880704 bytes
ORA-00205: error in identifying control file, check alert log for more info


SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Wed Oct 8 12:47:24 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (not mounted)

RMAN> restore controlfile from '/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_08/o1_mf_s_1213965834_ngd3slyr_.bkp';

Starting restore at 08-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=39 device type=DISK

channel ORA_DISK_1: restoring control file
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/ORCL/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl
Finished restore at 08-OCT-25

RMAN> alter database mount;

released channel: ORA_DISK_1
Statement processed

RMAN> restore database;

Starting restore at 08-OCT-25
Starting implicit crosscheck backup at 08-OCT-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=45 device type=DISK
Crosschecked 3 objects
Finished implicit crosscheck backup at 08-OCT-25

Starting implicit crosscheck copy at 08-OCT-25
using channel ORA_DISK_1
Finished implicit crosscheck copy at 08-OCT-25

searching for all files in the recovery area
cataloging files...
cataloging done

List of Cataloged Files
=======================
File Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_08/o1_mf_s_1213965834_ngd3slyr_.bkp

using channel ORA_DISK_1

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/ORCL/system01.dbf
channel ORA_DISK_1: restoring datafile 00002 to /u01/app/oracle/oradata/ORCL/sha02.dbf
channel ORA_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/ORCL/sysaux01.dbf
channel ORA_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/ORCL/undotbs01.dbf
channel ORA_DISK_1: restoring datafile 00005 to /u01/app/oracle/oradata/ORCL/sha01.dbf
channel ORA_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: restoring datafile 00008 to /u01/app/oracle/oradata/ORCL/dev01.dbf
channel ORA_DISK_1: restoring datafile 00009 to /u01/app/oracle/oradata/ORCL/udoy01.dbf
channel ORA_DISK_1: restoring datafile 00010 to /u01/app/oracle/oradata/ORCL/stock01.dbf
channel ORA_DISK_1: reading from backup piece /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_08/o1_mf_nnndf_TAG20251008T124257_ngd3qsq9_.bkp
channel ORA_DISK_1: piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_08/o1_mf_nnndf_TAG20251008T124257_ngd3qsq9_.bkp tag=TAG20251008T124257
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:45
Finished restore at 08-OCT-25

RMAN> recover database;

Starting recover at 08-OCT-25
using channel ORA_DISK_1

starting media recovery

archived log for thread 1 with sequence 20 is already on disk as file /u01/app/oracle/fast_recovery_area/ORCL/archivelog/2025_10_08/o1_mf_1_20_ngd3sk3f_.arc
archived log for thread 1 with sequence 21 is already on disk as file /u01/app/oracle/oradata/ORCL/redo03.log
archived log file name=/u01/app/oracle/fast_recovery_area/ORCL/archivelog/2025_10_08/o1_mf_1_20_ngd3sk3f_.arc thread=1 sequence=20
archived log file name=/u01/app/oracle/oradata/ORCL/redo03.log thread=1 sequence=21
media recovery complete, elapsed time: 00:00:00
Finished recover at 08-OCT-25

RMAN> alter database open resetlogs;

Statement processed

RMAN> exit


Recovery Manager complete.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE    MEMBERS ARC STATUS           FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME        CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
         1          1          1  209715200        512          1 NO  CURRENT                2549780 08-OCT-25      1.8447E+19                    0
         2          1          0  209715200        512          1 YES UNUSED                       0                         0                    0
         3          1          0  209715200        512          1 YES UNUSED                       0                         0                    0

SQL> select current_scn from v$database;

CURRENT_SCN
-----------
    2550773



















