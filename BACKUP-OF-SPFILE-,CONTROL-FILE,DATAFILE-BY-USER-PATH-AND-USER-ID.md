HOW TO BACKUP SPFILE,CONTROL FILE,AND DATAFILE(BY USER ID AND USER PATH);

RMAN> backup spfile;

Starting backup at 15-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
including current SPFILE in backup set
channel ORA_DISK_1: starting piece 1 at 15-SEP-25
channel ORA_DISK_1: finished piece 1 at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnsnf_TAG20250915T211450_ndjf3m1v_.bkp tag=TAG20250915T211450 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 15-SEP-25

Starting Control File and SPFILE Autobackup at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211922892_ndjf3njt_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 15-SEP-25


RMAN> backup current controlfile;

Starting backup at 15-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
including current control file in backup set
channel ORA_DISK_1: starting piece 1 at 15-SEP-25
channel ORA_DISK_1: finished piece 1 at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_ncnnf_TAG20250915T211545_ndjf5bsg_.bkp tag=TAG20250915T211545 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 15-SEP-25

Starting Control File and SPFILE Autobackup at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211922948_ndjf5d9s_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 15-SEP-25


SQL> desc dba_data_files;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 FILE_NAME					    VARCHAR2(513)
 FILE_ID					    NUMBER
 TABLESPACE_NAME				    VARCHAR2(30)
 BYTES						    NUMBER
 BLOCKS 					    NUMBER
 STATUS 					    VARCHAR2(9)
 RELATIVE_FNO					    NUMBER
 AUTOEXTENSIBLE 				    VARCHAR2(3)
 MAXBYTES					    NUMBER
 MAXBLOCKS					    NUMBER
 INCREMENT_BY					    NUMBER
 USER_BYTES					    NUMBER
 USER_BLOCKS					    NUMBER
 ONLINE_STATUS					    VARCHAR2(7)
 LOST_WRITE_PROTECT				    VARCHAR2(7)

SQL> col file_name for a20
SQL> col file_id for 9999
SQL> col tablespace_name for a20
SQL> select file_name,file_id,tablespace_name from dba_data_files;

FILE_NAME	     FILE_ID TABLESPACE_NAME
-------------------- ------- --------------------
/u01/app/oracle/orad	   1 SYSTEM
ata/PROD/system01.db
f

/u01/app/oracle/orad	   3 SYSAUX
ata/PROD/sysaux01.db
f

/u01/app/oracle/orad	   5 UNDOTBS1
ata/PROD/
undotbs02.dbf

FILE_NAME	     FILE_ID TABLESPACE_NAME
-------------------- ------- --------------------

/u01/app/oracle/orad	   4 UNDOTBS1
ata/PROD/undotbs01.d
bf

/u01/app/oracle/orad	   7 USERS
ata/PROD/users01.dbf


SQL> set line 200 pages 200
SQL> /

FILE_NAME	     FILE_ID TABLESPACE_NAME
-------------------- ------- --------------------
/u01/app/oracle/orad	   1 SYSTEM
ata/PROD/system01.db
f

/u01/app/oracle/orad	   3 SYSAUX
ata/PROD/sysaux01.db
f

/u01/app/oracle/orad	   5 UNDOTBS1
ata/PROD/
undotbs02.dbf

/u01/app/oracle/orad	   4 UNDOTBS1
ata/PROD/undotbs01.d
bf

/u01/app/oracle/orad	   7 USERS
ata/PROD/users01.dbf


SQL> select tablespace_name,file_id,file_name from dba_data_files;

TABLESPACE_NAME      FILE_ID FILE_NAME
-------------------- ------- --------------------
SYSTEM			   1 /u01/app/oracle/orad
			     ata/PROD/system01.db
			     f

SYSAUX			   3 /u01/app/oracle/orad
			     ata/PROD/sysaux01.db
			     f

UNDOTBS1		   5 /u01/app/oracle/orad
			     ata/PROD/
			     undotbs02.dbf

UNDOTBS1		   4 /u01/app/oracle/orad
			     ata/PROD/undotbs01.d
			     bf

USERS			   7 /u01/app/oracle/orad
			     ata/PROD/users01.dbf


SQL> RMAN> backup datafile'/u01/app/oracle/oradata/PROD/users01.dbf';

Starting backup at 15-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 15-SEP-25
channel ORA_DISK_1: finished piece 1 at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T212303_ndjflzs9_.bkp tag=TAG20250915T212303 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 15-SEP-25

Starting Control File and SPFILE Autobackup at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211923385_ndjfm17s_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 15-SEP-25

RMAN> backup datafile 7;

Starting backup at 15-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 15-SEP-25
channel ORA_DISK_1: finished piece 1 at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T212431_ndjfoqqz_.bkp tag=TAG20250915T212431 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 15-SEP-25

Starting Control File and SPFILE Autobackup at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211923473_ndjfos6o_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 15-SEP-25

RMAN> 






