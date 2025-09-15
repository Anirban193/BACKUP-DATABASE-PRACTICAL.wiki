HOW TO CHECK WHETHER MY DATABASE IS BACKED UP OR NOT:

RMAN> list backup;


List of Backup Sets
===================


BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
1       Full    10.20M     DISK        00:00:00     26-AUG-25      
        BP Key: 1   Status: AVAILABLE  Compressed: NO  Tag: TAG20250826T134557
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210167957_nbtv9xs7_.bkp
  SPFILE Included: Modification time: 26-AUG-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3227800      Ckp time: 26-AUG-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
2       Full    10.20M     DISK        00:00:00     26-AUG-25      
        BP Key: 2   Status: AVAILABLE  Compressed: NO  Tag: TAG20250826T175957
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210183198_nbvb66bt_.bkp
  SPFILE Included: Modification time: 26-AUG-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3333735      Ckp time: 26-AUG-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
3       Full    10.20M     DISK        00:00:00     26-AUG-25      
        BP Key: 3   Status: AVAILABLE  Compressed: NO  Tag: TAG20250826T181959
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210184399_nbvccqdt_.bkp
  SPFILE Included: Modification time: 26-AUG-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3334620      Ckp time: 26-AUG-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
4       Full    10.20M     DISK        00:00:00     26-AUG-25      
        BP Key: 4   Status: AVAILABLE  Compressed: NO  Tag: TAG20250826T191001
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_08_26/o1_mf_s_1210187401_nbvg9knw_.bkp
  SPFILE Included: Modification time: 26-AUG-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3337202      Ckp time: 26-AUG-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
5       Full    1.23G      DISK        00:00:41     15-SEP-25      
        BP Key: 5   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T205755
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T205755_ndjd3xff_.bkp
  List of Datafiles in backup set 5
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 3465146    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 3465146    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 3465146    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5       Full 3465146    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/
undotbs02.dbf
  7       Full 3465146    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
6       Full    10.20M     DISK        00:00:01     15-SEP-25      
        BP Key: 6   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T205841
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211921921_ndjd5b6d_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3465172      Ckp time: 15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
7       Full    96.00K     DISK        00:00:01     15-SEP-25      
        BP Key: 7   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T211450
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnsnf_TAG20250915T211450_ndjf3m1v_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
8       Full    10.20M     DISK        00:00:00     15-SEP-25      
        BP Key: 8   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T211452
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211922892_ndjf3njt_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3466332      Ckp time: 15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
9       Full    10.17M     DISK        00:00:01     15-SEP-25      
        BP Key: 9   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T211545
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_ncnnf_TAG20250915T211545_ndjf5bsg_.bkp
  Control File Included: Ckp SCN: 3468096      Ckp time: 15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
10      Full    10.20M     DISK        00:00:00     15-SEP-25      
        BP Key: 10   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T211548
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211922948_ndjf5d9s_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3468105      Ckp time: 15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
11      Full    2.65M      DISK        00:00:00     15-SEP-25      
        BP Key: 11   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T212303
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T212303_ndjflzs9_.bkp
  List of Datafiles in backup set 11
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  7       Full 3468308    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
12      Full    10.20M     DISK        00:00:00     15-SEP-25      
        BP Key: 12   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T212305
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211923385_ndjfm17s_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3468317      Ckp time: 15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
13      Full    2.65M      DISK        00:00:00     15-SEP-25      
        BP Key: 13   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T212431
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T212431_ndjfoqqz_.bkp
  List of Datafiles in backup set 13
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  7       Full 3468388    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
14      Full    10.20M     DISK        00:00:00     15-SEP-25      
        BP Key: 14   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T212433
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211923473_ndjfos6o_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3468397      Ckp time: 15-SEP-25

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
15      654.61M    DISK        00:00:07     15-SEP-25      
        BP Key: 15   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T213327
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T213327_ndjg6j8r_.bkp

  List of Archived Logs in backup set 15
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2015392    22-JUL-25 2139541    29-JUL-25
  1    6       2139541    29-JUL-25 2240657    29-JUL-25
  1    7       2240657    29-JUL-25 2386298    30-JUL-25
  1    8       2386298    30-JUL-25 2499773    03-AUG-25
  1    9       2499773    03-AUG-25 2663975    08-AUG-25
  1    10      2663975    08-AUG-25 2782272    10-AUG-25
  1    11      2782272    10-AUG-25 2895251    15-AUG-25
  1    12      2895251    15-AUG-25 3007740    18-AUG-25
  1    13      3007740    18-AUG-25 3121383    18-AUG-25
  1    14      3121383    18-AUG-25 3226016    26-AUG-25
  1    15      3226016    26-AUG-25 3331387    26-AUG-25
  1    16      3331387    26-AUG-25 3463367    15-SEP-25
  1    17      3463367    15-SEP-25 3469604    15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
16      Full    1.22G      DISK        00:00:43     15-SEP-25      
        BP Key: 16   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T213353
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnndf_TAG20250915T213353_ndjg7b9y_.bkp
  List of Datafiles in backup set 16
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 3469624    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 3469624    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 3469624    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5       Full 3469624    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/
undotbs02.dbf
  7       Full 3469624    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
17      5.50K      DISK        00:00:00     15-SEP-25      
        BP Key: 17   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T213450
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T213450_ndjg92dh_.bkp

  List of Archived Logs in backup set 17
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    18      3469604    15-SEP-25 3469661    15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
18      Full    10.20M     DISK        00:00:00     15-SEP-25      
        BP Key: 18   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T213451
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211924091_ndjg93x0_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3469674      Ckp time: 15-SEP-25

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
19      43.52M     DISK        00:00:00     15-SEP-25      
        BP Key: 19   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T214024
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_annnn_TAG20250915T214024_ndjgmjfv_.bkp

  List of Archived Logs in backup set 19
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    17      3463367    15-SEP-25 3469604    15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
20      Full    10.20M     DISK        00:00:00     15-SEP-25      
        BP Key: 20   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T214025
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211924425_ndjgmkxo_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3469854      Ckp time: 15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
21      Incr 0  1.21G      DISK        00:00:46     15-SEP-25      
        BP Key: 21   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T231251
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd0_TAG20250915T231251_ndjn0w0j_.bkp
  List of Datafiles in backup set 21
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    0  Incr 3486859    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3    0  Incr 3486859    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4    0  Incr 3486859    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5    0  Incr 3486859    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/
undotbs02.dbf
  7    0  Incr 3486859    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
22      Full    10.20M     DISK        00:00:00     15-SEP-25      
        BP Key: 22   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T231347
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930027_ndjn2mll_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3486888      Ckp time: 15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
23      Incr 1  112.00K    DISK        00:00:12     15-SEP-25      
        BP Key: 23   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T231422
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd1_TAG20250915T231422_ndjn3qg9_.bkp
  List of Datafiles in backup set 23
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    1  Incr 3486926    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3    1  Incr 3486926    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4    1  Incr 3486926    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5    1  Incr 3486926    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/
undotbs02.dbf
  7    1  Incr 3486926    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
24      Full    10.20M     DISK        00:00:00     15-SEP-25      
        BP Key: 24   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T231438
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930078_ndjn46wt_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3486940      Ckp time: 15-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
25      Incr 1  600.00K    DISK        00:00:14     15-SEP-25      
        BP Key: 25   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T231957
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_15/o1_mf_nnnd1_TAG20250915T231957_ndjng5ty_.bkp
  List of Datafiles in backup set 25
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    1  Incr 3487373    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3    1  Incr 3487373    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4    1  Incr 3487373    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5    1  Incr 3487373    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/
undotbs02.dbf
  7    1  Incr 3487373    15-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
26      Full    10.20M     DISK        00:00:00     15-SEP-25      
        BP Key: 26   Status: AVAILABLE  Compressed: NO  Tag: TAG20250915T232013
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_15/o1_mf_s_1211930413_ndjngojp_.bkp
  SPFILE Included: Modification time: 15-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3487389      Ckp time: 15-SEP-25

RMAN> list backup summary;


List of Backups
===============
Key     TY LV S Device Type Completion Time #Pieces #Copies Compressed Tag
------- -- -- - ----------- --------------- ------- ------- ---------- ---
1       B  F  A DISK        26-AUG-25       1       1       NO         TAG20250826T134557
2       B  F  A DISK        26-AUG-25       1       1       NO         TAG20250826T175957
3       B  F  A DISK        26-AUG-25       1       1       NO         TAG20250826T181959
4       B  F  A DISK        26-AUG-25       1       1       NO         TAG20250826T191001
5       B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T205755
6       B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T205841
7       B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T211450
8       B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T211452
9       B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T211545
10      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T211548
11      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T212303
12      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T212305
13      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T212431
14      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T212433
15      B  A  A DISK        15-SEP-25       1       1       NO         TAG20250915T213327
16      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T213353
17      B  A  A DISK        15-SEP-25       1       1       NO         TAG20250915T213450
18      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T213451
19      B  A  A DISK        15-SEP-25       1       1       NO         TAG20250915T214024
20      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T214025
21      B  0  A DISK        15-SEP-25       1       1       NO         TAG20250915T231251
22      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T231347
23      B  1  A DISK        15-SEP-25       1       1       NO         TAG20250915T231422
24      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T231438
25      B  1  A DISK        15-SEP-25       1       1       NO         TAG20250915T231957
26      B  F  A DISK        15-SEP-25       1       1       NO         TAG20250915T232013

RMAN>   
