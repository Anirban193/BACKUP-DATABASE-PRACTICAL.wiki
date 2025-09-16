HOW TO BACKUP CONTROL FILE AFTER REMOVING IT FROM PHYSICALLY FROM ITS ORIGINAL LOCATION;

TERMINAL 1

RMAN> exit


Recovery Manager complete.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC
---------- ---------- ---------- ---------- ---------- ---------- ---
STATUS		 FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME     CON_ID
---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      45  209715200	   512		3 YES
INACTIVE	       4966620 11-SEP-25      5071139 13-SEP-25 	 0

	 2	    1	      47  209715200	   512		3 YES
INACTIVE	       5076810 13-SEP-25      5185265 16-SEP-25 	 0

	 3	    1	      44  209715200	   512		3 YES
INACTIVE	       4855841 11-SEP-25      4966620 11-SEP-25 	 0


    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC
---------- ---------- ---------- ---------- ---------- ---------- ---
STATUS		 FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME     CON_ID
---------------- ------------- --------- ------------ --------- ----------
	 4	    1	      46   26214400	   512		2 YES
INACTIVE	       5071139 13-SEP-25      5076810 13-SEP-25 	 0

	 5	    1	      48   20971520	   512		2 NO
CURRENT 	       5185265 16-SEP-25   1.8447E+19			 0


SQL> set line 200 pages 200
SQL> /

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      45  209715200	   512		3 YES INACTIVE		     4966620 11-SEP-25	    5071139 13-SEP-25	       0
	 2	    1	      47  209715200	   512		3 YES INACTIVE		     5076810 13-SEP-25	    5185265 16-SEP-25	       0
	 3	    1	      44  209715200	   512		3 YES INACTIVE		     4855841 11-SEP-25	    4966620 11-SEP-25	       0
	 4	    1	      46   26214400	   512		2 YES INACTIVE		     5071139 13-SEP-25	    5076810 13-SEP-25	       0
	 5	    1	      48   20971520	   512		2 NO  CURRENT		     5185265 16-SEP-25	 1.8447E+19		       0

SQL> select name from v$controlfile;

NAME
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/control01.ctl
/u01/app/oracle/fast_recovery_area/PROD/control02.ctl

SQL> col name for a25
SQL> /

NAME
-------------------------
/u01/app/oracle/oradata/P
ROD/control01.ctl

/u01/app/oracle/fast_reco
very_area/PROD/control02.
ctl


SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Tue Sep 16 10:39:23 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=618941438)

RMAN> backup current controlfile;

Starting backup at 16-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=71 device type=DISK
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
including current control file in backup set
channel ORA_DISK_1: starting piece 1 at 16-SEP-25
channel ORA_DISK_1: finished piece 1 at 16-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_16/o1_mf_ncnnf_TAG20250916T103947_ndkw8x6k_.bkp tag=TAG20250916T103947 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 16-SEP-25

Starting Control File and SPFILE Autobackup at 16-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_16/o1_mf_s_1211971190_ndkw8z00_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 16-SEP-25

RMAN> 

TERMINAL 2

[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Sep 16 10:41:11 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> col name for a30
SQL> set line 200 pages 200
SQL> select name from v$controlfile;

NAME
------------------------------
/u01/app/oracle/oradata/PROD/c
ontrol01.ctl

/u01/app/oracle/fast_recovery_
area/PROD/control02.ctl


SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  922746880 bytes
Database Buffers	  603979776 bytes
Redo Buffers		    7876608 bytes
ORA-00205: error in identifying control file, check alert log for more info


SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Tue Sep 16 10:48:51 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (not mounted)

RMAN> restore controlfile from '/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_16/o1_mf_s_1211971190_ndkw8z00_.bkp';

Starting restore at 16-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=39 device type=DISK

channel ORA_DISK_1: restoring control file
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/PROD/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/PROD/control02.ctl
Finished restore at 16-SEP-25

RMAN> alter database mount;

released channel: ORA_DISK_1
Statement processed

RMAN> restore database;

Starting restore at 16-SEP-25
Starting implicit crosscheck backup at 16-SEP-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=45 device type=DISK
Crosschecked 18 objects
Finished implicit crosscheck backup at 16-SEP-25

Starting implicit crosscheck copy at 16-SEP-25
using channel ORA_DISK_1
Finished implicit crosscheck copy at 16-SEP-25

searching for all files in the recovery area
cataloging files...
cataloging done

List of Cataloged Files
=======================
File Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_16/o1_mf_s_1211971190_ndkw8z00_.bkp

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
channel ORA_DISK_1: restoring datafile 00009 to /u01/app/oracle/oradata/PROD/stock01.
dbf
channel ORA_DISK_1: restoring datafile 00010 to /u01/app/oracle/oradata/PROD/mack01.dbf
channel ORA_DISK_1: restoring datafile 00011 to /u01/app/oracle/oradata/PROD/dev04.dbf
channel ORA_DISK_1: restoring datafile 00012 to /u01/app/oracle/oradata/PROD/jamy01.dbf
channel ORA_DISK_1: restoring datafile 00013 to /u01/app/oracle/oradata/PROD/ramsay01.dbf
channel ORA_DISK_1: reading from backup piece /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnndf_TAG20250911T125342_nd4y7yx4_.bkp
channel ORA_DISK_1: piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnndf_TAG20250911T125342_nd4y7yx4_.bkp tag=TAG20250911T125342
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:45
Finished restore at 16-SEP-25

RMAN> recover database;

Starting recover at 16-SEP-25
using channel ORA_DISK_1

starting media recovery

archived log for thread 1 with sequence 45 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_13/o1_mf_1_45_ndc6c4t5_.arc
archived log for thread 1 with sequence 46 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_13/o1_mf_1_46_ndc6frj0_.arc
archived log for thread 1 with sequence 47 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_16/o1_mf_1_47_ndkvo1tn_.arc
archived log for thread 1 with sequence 48 is already on disk as file /u01/app/oracle/oradata/PROD/redos1.log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_13/o1_mf_1_45_ndc6c4t5_.arc thread=1 sequence=45
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_13/o1_mf_1_46_ndc6frj0_.arc thread=1 sequence=46
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_16/o1_mf_1_47_ndkvo1tn_.arc thread=1 sequence=47
archived log file name=/u01/app/oracle/oradata/PROD/redos1.log thread=1 sequence=48
media recovery complete, elapsed time: 00:00:18
Finished recover at 16-SEP-25

RMAN> alter database open resetlogs;

Statement processed

RMAN> exit


Recovery Manager complete.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	       1  209715200	   512		3 NO  CURRENT		     5188061 16-SEP-25	 1.8447E+19		       0
	 2	    1	       0  209715200	   512		3 YES UNUSED		   0			  0		       0
	 3	    1	       0  209715200	   512		3 YES UNUSED		   0			  0		       0
	 4	    1	       0   26214400	   512		2 YES UNUSED		   0			  0		       0
	 5	    1	       0   20971520	   512		2 YES UNUSED		   0			  0		       0

SQL> select current_scn from v$database;

CURRENT_SCN
-----------
    5190363

SQL>   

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
[oracle@localhost PROD]$ 




