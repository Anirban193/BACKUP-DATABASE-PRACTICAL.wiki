HOW TO BACKUP LEVEL 0 AND LEVEL 1 INCREMENTAL DATABASE;

RMAN> backup incremental level 0 database;

Starting backup at 15-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 0 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/
undotbs02.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 15-SEP-25
channel ORA_DISK_1: finished piece 1 at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd0_TAG20250915T231251_ndjn0w0j_.bkp tag=TAG20250915T231251 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:55
Finished backup at 15-SEP-25

Starting Control File and SPFILE Autobackup at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930027_ndjn2mll_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 15-SEP-25

RMAN> backup incremental level 1 database;

Starting backup at 15-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 1 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/
undotbs02.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 15-SEP-25
channel ORA_DISK_1: finished piece 1 at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd1_TAG20250915T231422_ndjn3qg9_.bkp tag=TAG20250915T231422 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 15-SEP-25

Starting Control File and SPFILE Autobackup at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930078_ndjn46wt_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 15-SEP-25

RMAN> 
