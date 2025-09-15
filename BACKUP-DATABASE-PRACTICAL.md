HOW TO BACKUP DATABASE PRACTICAL PRACTICE:--


[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ rman

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Sep 15 20:50:10 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

RMAN> connect target

connected to target database (not started)

RMAN> exit


Recovery Manager complete.
[oracle@localhost ~]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Sep 15 20:52:11 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup

Oracle instance started
database mounted
database opened

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                905969664 bytes
Database Buffers             620756992 bytes
Redo Buffers                   7876608 bytes

RMAN> backup database;

Starting backup at 15-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=89 device type=DISK
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/
undotbs02.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 15-SEP-25
channel ORA_DISK_1: finished piece 1 at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T205755_ndjd3xff_.bkp tag=TAG20250915T205755 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:45
Finished backup at 15-SEP-25

Starting Control File and SPFILE Autobackup at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211921921_ndjd5b6d_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 15-SEP-25

RMAN> [oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Sep 15 20:56:01 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user
USER is "SYS"
SQL> archive log list
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     15
Next log sequence to archive   17
Current log sequence	       17
SQL> [oracle@localhost ~]$ cd /u01/app/oracle/fast_recovery_area/PROD/
[oracle@localhost PROD]$ ll
total 10356
drwxr-x---. 11 oracle oinstall     4096 Sep 15 20:54 archivelog
drwxr-x---.  4 oracle oinstall       42 Sep 15 20:58 autobackup
drwxr-x---.  3 oracle oinstall       24 Sep 15 20:57 backupset
-rw-r-----.  1 oracle oinstall 10600448 Sep 15 21:01 control02.ctl
drwxr-x---.  2 oracle oinstall        6 Jul 22 21:32 onlinelog
[oracle@localhost PROD]$ cd autobackup
[oracle@localhost autobackup]$ ll
total 4
drwxr-x---. 2 oracle oinstall 4096 Aug 26 19:10 2025_08_26
drwxr-x---. 2 oracle oinstall   46 Sep 15 20:58 2025_09_15
[oracle@localhost autobackup]$ cd 2025_09_15
[oracle@localhost 2025_09_15]$ ll
total 10464
-rw-r-----. 1 oracle oinstall 10715136 Sep 15 20:58 o1_mf_s_1211921921_ndjd5b6d_.bkp
[oracle@localhost 2025_09_15]$ cd ..
[oracle@localhost autobackup]$ cd ..
[oracle@localhost PROD]$ ll
total 10356
drwxr-x---. 11 oracle oinstall     4096 Sep 15 20:54 archivelog
drwxr-x---.  4 oracle oinstall       42 Sep 15 20:58 autobackup
drwxr-x---.  3 oracle oinstall       24 Sep 15 20:57 backupset
-rw-r-----.  1 oracle oinstall 10600448 Sep 15 21:04 control02.ctl
drwxr-x---.  2 oracle oinstall        6 Jul 22 21:32 onlinelog
[oracle@localhost PROD]$ cd backupset
[oracle@localhost backupset]$ ll
total 0
drwxr-x---. 2 oracle oinstall 58 Sep 15 20:57 2025_09_15
[oracle@localhost backupset]$ cd 2025_09_15
[oracle@localhost 2025_09_15]$ ll
total 1287840
-rw-r-----. 1 oracle oinstall 1318748160 Sep 15 20:58 o1_mf_nnndf_TAG20250915T205755_ndjd3xff_.bkp
[oracle@localhost 2025_09_15]$ 







