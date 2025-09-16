HOW TO BACKUP OF DATABASE AFTER REMOVING DATAFILES;

TERMINAL 1

RMAN> backup database;

Starting backup at 16-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=89 device type=DISK
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/mack01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/dev01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/stock01.
dbf
input datafile file number=00012 name=/u01/app/oracle/oradata/PROD/jamy01.dbf
input datafile file number=00013 name=/u01/app/oracle/oradata/PROD/ramsay01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/PROD/dev02.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/dev03.dbf
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/dev04.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 16-SEP-25
channel ORA_DISK_1: finished piece 1 at 16-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_16/o1_mf_nnndf_TAG20250916T114238_ndkzyqj3_.bkp tag=TAG20250916T114238 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:55
Finished backup at 16-SEP-25

Starting Control File and SPFILE Autobackup at 16-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_16/o1_mf_s_1211975014_ndl00hj9_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 16-SEP-25

RMAN> 

TERMINAL 2

SQL> col name for a40
SQL> /

NAME
----------------------------------------
/u01/app/oracle/oradata/PROD/system01.db
f

/u01/app/oracle/oradata/PROD/dev02.dbf
/u01/app/oracle/oradata/PROD/sysaux01.db
f

/u01/app/oracle/oradata/PROD/undotbs01.d
bf

/u01/app/oracle/oradata/PROD/dev01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf
/u01/app/oracle/oradata/PROD/dev03.dbf
/u01/app/oracle/oradata/PROD/stock01.
dbf

/u01/app/oracle/oradata/PROD/mack01.dbf
/u01/app/oracle/oradata/PROD/dev04.dbf
/u01/app/oracle/oradata/PROD/jamy01.dbf
/u01/app/oracle/oradata/PROD/ramsay01.db
f


12 rows selected.

SQL> shutdown immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Tue Sep 16 11:53:52 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup mount

Oracle instance started
database mounted

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                922746880 bytes
Database Buffers             603979776 bytes
Redo Buffers                   7876608 bytes

RMAN> restore database;

Starting restore at 16-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=45 device type=DISK

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/PROD/system01.dbf
channel ORA_DISK_1: restoring datafile 00002 to /u01/app/oracle/oradata/PROD/dev02.dbf
channel ORA_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/PROD/sysaux01.dbf
channel ORA_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/PROD/undotbs01.dbf
channel ORA_DISK_1: restoring datafile 00005 to /u01/app/oracle/oradata/PROD/dev01.dbf
channel ORA_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: restoring datafile 00008 to /u01/app/oracle/oradata/PROD/dev03.dbf
channel ORA_DISK_1: restoring datafile 00009 to /u01/app/oracle/oradata/PROD/stock01.
dbf
channel ORA_DISK_1: restoring datafile 00010 to /u01/app/oracle/oradata/PROD/mack01.dbf
channel ORA_DISK_1: restoring datafile 00011 to /u01/app/oracle/oradata/PROD/dev04.dbf
channel ORA_DISK_1: restoring datafile 00012 to /u01/app/oracle/oradata/PROD/jamy01.dbf
channel ORA_DISK_1: restoring datafile 00013 to /u01/app/oracle/oradata/PROD/ramsay01.dbf
channel ORA_DISK_1: reading from backup piece /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_16/o1_mf_nnndf_TAG20250916T114238_ndkzyqj3_.bkp
channel ORA_DISK_1: piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_16/o1_mf_nnndf_TAG20250916T114238_ndkzyqj3_.bkp tag=TAG20250916T114238
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:56
Finished restore at 16-SEP-25

RMAN> recover database;

Starting recover at 16-SEP-25
using channel ORA_DISK_1

starting media recovery
media recovery complete, elapsed time: 00:00:00

Finished recover at 16-SEP-25

RMAN> alter database open;

Statement processed

RMAN> 

TERMINAL 3

[oracle@localhost ~]$ cd /u01/app/oracle/oradata/PROD/
[oracle@localhost PROD]$ ls -rtl
total 3243408
-rw-r-----. 1 oracle oinstall 104865792 Jul 25 01:20 ?temp_new01.dbf
-rw-r-----. 1 oracle oinstall 157294592 Jul 25 01:27 ?temp_new02.dbf
-rw-r-----. 1 oracle oinstall 209723392 Aug 26 11:46 ?sha_temp.dbf
-rw-r-----. 1 oracle oinstall 135274496 Sep 13 21:50 temp01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Sep 16 10:29 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Sep 16 10:29 redo03.log
-rw-r-----. 1 oracle oinstall  26214912 Sep 16 10:29 redo06.log
-rw-r-----. 1 oracle oinstall 209715712 Sep 16 10:29 redo02.log
-rw-r-----. 1 oracle oinstall  20972032 Sep 16 10:42 redos1.log
-rw-r-----. 1 oracle oinstall 954212352 Sep 16 10:42 system01.dbf
-rw-r-----. 1 oracle oinstall  20979712 Sep 16 10:42 dev02.dbf
-rw-r-----. 1 oracle oinstall 681582592 Sep 16 10:42 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 340795392 Sep 16 10:42 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Sep 16 10:42 users01.dbf
-rw-r-----. 1 oracle oinstall 104865792 Sep 16 10:42 dev01.dbf
-rw-r-----. 1 oracle oinstall  15736832 Sep 16 10:42 dev03.dbf
-rw-r-----. 1 oracle oinstall 104865792 Sep 16 10:42 stock01.?dbf
-rw-r-----. 1 oracle oinstall 209723392 Sep 16 10:42 mack01.dbf
-rw-r-----. 1 oracle oinstall  15736832 Sep 16 10:42 dev04.dbf
-rw-r-----. 1 oracle oinstall  26222592 Sep 16 10:42 jamy01.dbf
-rw-r-----. 1 oracle oinstall  26222592 Sep 16 10:42 ramsay01.dbf
-rw-r-----. 1 oracle oinstall  10633216 Sep 16 10:42 control01.ctl
[oracle@localhost PROD]$ rm control01.ctl
[oracle@localhost PROD]$ pws
bash: pws: command not found...
[oracle@localhost PROD]$ pwd
/u01/app/oracle/oradata/PROD
[oracle@localhost PROD]$ ll
total 3243408
-rw-r-----. 1 oracle oinstall  10633216 Sep 16 11:48 control01.ctl
-rw-r-----. 1 oracle oinstall 104865792 Sep 16 11:42 dev01.dbf
-rw-r-----. 1 oracle oinstall  20979712 Sep 16 11:42 dev02.dbf
-rw-r-----. 1 oracle oinstall  15736832 Sep 16 11:42 dev03.dbf
-rw-r-----. 1 oracle oinstall  15736832 Sep 16 11:42 dev04.dbf
-rw-r-----. 1 oracle oinstall  26222592 Sep 16 11:42 jamy01.dbf
-rw-r-----. 1 oracle oinstall 209723392 Sep 16 11:42 mack01.dbf
-rw-r-----. 1 oracle oinstall  26222592 Sep 16 11:42 ramsay01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Sep 16 11:47 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Sep 16 10:55 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Sep 16 10:55 redo03.log
-rw-r-----. 1 oracle oinstall  26214912 Sep 16 10:55 redo06.log
-rw-r-----. 1 oracle oinstall  20972032 Sep 16 10:55 redos1.log
-rw-r-----. 1 oracle oinstall 209723392 Aug 26 11:46 ?sha_temp.dbf
-rw-r-----. 1 oracle oinstall 104865792 Sep 16 11:42 stock01.?dbf
-rw-r-----. 1 oracle oinstall 681582592 Sep 16 11:42 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Sep 16 11:42 system01.dbf
-rw-r-----. 1 oracle oinstall 135274496 Sep 13 21:50 temp01.dbf
-rw-r-----. 1 oracle oinstall 104865792 Jul 25 01:20 ?temp_new01.dbf
-rw-r-----. 1 oracle oinstall 157294592 Jul 25 01:27 ?temp_new02.dbf
-rw-r-----. 1 oracle oinstall 340795392 Sep 16 11:42 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Sep 16 11:42 users01.dbf
[oracle@localhost PROD]$ rm -fr *.dbf
[oracle@localhost PROD]$ ll
total 773292
-rw-r-----. 1 oracle oinstall  10633216 Sep 16 11:48 control01.ctl
-rw-r-----. 1 oracle oinstall 209715712 Sep 16 11:48 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Sep 16 10:55 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Sep 16 10:55 redo03.log
-rw-r-----. 1 oracle oinstall  26214912 Sep 16 10:55 redo06.log
-rw-r-----. 1 oracle oinstall  20972032 Sep 16 10:55 redos1.log
-rw-r-----. 1 oracle oinstall 104865792 Sep 16 11:48 stock01.?dbf
[oracle@localhost PROD]$ 

