REBACKING UP OF DATABSE PLUS ARCHIVELOG

RMAN> backup database plus archivelog;


Starting backup at 16-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1207772057
input archived log thread=1 sequence=6 RECID=2 STAMP=1207784909
input archived log thread=1 sequence=7 RECID=3 STAMP=1207871921
input archived log thread=1 sequence=8 RECID=4 STAMP=1208171085
input archived log thread=1 sequence=9 RECID=5 STAMP=1208642339
input archived log thread=1 sequence=10 RECID=6 STAMP=1208788504
input archived log thread=1 sequence=11 RECID=7 STAMP=1209206938
input archived log thread=1 sequence=12 RECID=8 STAMP=1209430461
input archived log thread=1 sequence=13 RECID=9 STAMP=1209455654
input archived log thread=1 sequence=14 RECID=10 STAMP=1210167059
input archived log thread=1 sequence=15 RECID=11 STAMP=1210181999
input archived log thread=1 sequence=16 RECID=12 STAMP=1211921647
input archived log thread=1 sequence=17 RECID=13 STAMP=1211924007
input archived log thread=1 sequence=18 RECID=14 STAMP=1211924089
input archived log thread=1 sequence=19 RECID=15 STAMP=1211936765
channel ORA_DISK_1: starting piece 1 at 16-SEP-25
channel ORA_DISK_1: finished piece 1 at 16-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_16/o1_mf_annnn_TAG20250916T010606_ndjto6ow_.bkp tag=TAG20250916T010606 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
Finished backup at 16-SEP-25

Starting backup at 16-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/
undotbs02.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 16-SEP-25
channel ORA_DISK_1: finished piece 1 at 16-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_16/o1_mf_nnndf_TAG20250916T010632_ndjtp180_.bkp tag=TAG20250916T010632 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
Finished backup at 16-SEP-25

Starting backup at 16-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=20 RECID=16 STAMP=1211936818
channel ORA_DISK_1: starting piece 1 at 16-SEP-25
channel ORA_DISK_1: finished piece 1 at 16-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_16/o1_mf_annnn_TAG20250916T010658_ndjtpttz_.bkp tag=TAG20250916T010658 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 16-SEP-25

Starting Control File and SPFILE Autobackup at 16-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_16/o1_mf_s_1211936820_ndjtpwg3_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 16-SEP-25

RMAN> 
