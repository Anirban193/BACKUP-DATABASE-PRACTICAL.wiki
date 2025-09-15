HOW TO BACKUP ANY ARCHIEVE LOG FILE WITH ITS SEQUENCE NUMBER?

RMAN> backup archivelog sequence 17;

Starting backup at 15-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=17 RECID=13 STAMP=1211924007
channel ORA_DISK_1: starting piece 1 at 15-SEP-25
channel ORA_DISK_1: finished piece 1 at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T214024_ndjgmjfv_.bkp tag=TAG20250915T214024 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 15-SEP-25

Starting Control File and SPFILE Autobackup at 15-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211924425_ndjgmkxo_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 15-SEP-25

RMAN> 
