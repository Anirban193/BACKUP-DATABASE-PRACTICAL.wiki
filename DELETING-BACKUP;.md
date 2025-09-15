HOW TO DELETE BACKUP;

RMAN> delete backup;

using channel ORA_DISK_1

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
1       1       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210167957_nbtv9xs7_.bkp
2       2       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210183198_nbvb66bt_.bkp
3       3       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210184399_nbvccqdt_.bkp
4       4       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210187401_nbvg9knw_.bkp
5       5       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T205755_ndjd3xff_.bkp
6       6       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211921921_ndjd5b6d_.bkp
7       7       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnsnf_TAG20250915T211450_ndjf3m1v_.bkp
8       8       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211922892_ndjf3njt_.bkp
9       9       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_ncnnf_TAG20250915T211545_ndjf5bsg_.bkp
10      10      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211922948_ndjf5d9s_.bkp
11      11      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T212303_ndjflzs9_.bkp
12      12      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211923385_ndjfm17s_.bkp
13      13      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T212431_ndjfoqqz_.bkp
14      14      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211923473_ndjfos6o_.bkp
15      15      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T213327_ndjg6j8r_.bkp
16      16      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T213353_ndjg7b9y_.bkp
17      17      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T213450_ndjg92dh_.bkp
18      18      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211924091_ndjg93x0_.bkp
19      19      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T214024_ndjgmjfv_.bkp
20      20      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211924425_ndjgmkxo_.bkp
21      21      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd0_TAG20250915T231251_ndjn0w0j_.bkp
22      22      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930027_ndjn2mll_.bkp
23      23      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd1_TAG20250915T231422_ndjn3qg9_.bkp
24      24      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930078_ndjn46wt_.bkp
25      25      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd1_TAG20250915T231957_ndjng5ty_.bkp
26      26      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930413_ndjngojp_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210167957_nbtv9xs7_.bkp RECID=1 STAMP=1210167957
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210183198_nbvb66bt_.bkp RECID=2 STAMP=1210183198
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210184399_nbvccqdt_.bkp RECID=3 STAMP=1210184399
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210187401_nbvg9knw_.bkp RECID=4 STAMP=1210187401
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T205755_ndjd3xff_.bkp RECID=5 STAMP=1211921877
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211921921_ndjd5b6d_.bkp RECID=6 STAMP=1211921922
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnsnf_TAG20250915T211450_ndjf3m1v_.bkp RECID=7 STAMP=1211922891
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211922892_ndjf3njt_.bkp RECID=8 STAMP=1211922892
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_ncnnf_TAG20250915T211545_ndjf5bsg_.bkp RECID=9 STAMP=1211922946
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211922948_ndjf5d9s_.bkp RECID=10 STAMP=1211922948
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T212303_ndjflzs9_.bkp RECID=11 STAMP=1211923383
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211923385_ndjfm17s_.bkp RECID=12 STAMP=1211923385
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T212431_ndjfoqqz_.bkp RECID=13 STAMP=1211923471
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211923473_ndjfos6o_.bkp RECID=14 STAMP=1211923473
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T213327_ndjg6j8r_.bkp RECID=15 STAMP=1211924008
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T213353_ndjg7b9y_.bkp RECID=16 STAMP=1211924034
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T213450_ndjg92dh_.bkp RECID=17 STAMP=1211924090
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211924091_ndjg93x0_.bkp RECID=18 STAMP=1211924091
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T214024_ndjgmjfv_.bkp RECID=19 STAMP=1211924424
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211924425_ndjgmkxo_.bkp RECID=20 STAMP=1211924425
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd0_TAG20250915T231251_ndjn0w0j_.bkp RECID=21 STAMP=1211929972
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930027_ndjn2mll_.bkp RECID=22 STAMP=1211930027
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd1_TAG20250915T231422_ndjn3qg9_.bkp RECID=23 STAMP=1211930063
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930078_ndjn46wt_.bkp RECID=24 STAMP=1211930078
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd1_TAG20250915T231957_ndjng5ty_.bkp RECID=25 STAMP=1211930397
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930413_ndjngojp_.bkp RECID=26 STAMP=1211930413
Deleted 26 objects


RMAN> list backup;

specification does not match any backup in the repository

RMAN> 
