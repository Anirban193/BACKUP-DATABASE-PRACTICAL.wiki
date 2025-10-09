 HOW TO RESTORE  AND RECOVER DATAFILE WHICH IS LOST/REMOVED/DELETED BY ANY USER:

_**TERMINAL 1**_

login as: oracle
oracle@192.168.31.105's password:
Access denied
oracle@192.168.31.105's password:
    ┌─────────────────────────────────────────────────────────────────────
    │                 • MobaXterm Personal Edition v25.1 •
    │               (SSH client, X server and network tools)
    │
    │ ⮞ SSH session to oracle@192.168.31.105
    │   • Direct SSH      :  ✓
    │   • SSH compression :  ✓
    │   • SSH-browser     :  ✓
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)
    │
    │ ⮞ For more info, ctrl+click on help or visit our website.
    └─────────────────────────────────────────────────────────────────────

Last failed login: Thu Oct  9 11:25:48 IST 2025 from anirbanbasak.lan on sotty
There was 1 failed login attempt since the last successful login.
Last login: Thu Oct  9 11:20:52 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 9 11:26:10 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Oct 9 11:26:20 20
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserv

connected to target database: PROD (DBID=624012031)

RMAN> list backup;

using target database control file instead of recovery catalog

List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
1       290.87M    DISK        00:00:03     02-OCT-25
        BP Key: 1   Status: AVAILABLE  Compressed: NO  Tag: TAG20251002T18
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/202502/o1_mf_annnn_TAG20251002T182800_nfwxps5z_.bkp

  List of Archived Logs in backup set 1
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2014310    18-SEP-25 2132215    18-SEP-25
  1    6       2132215    18-SEP-25 2276432    22-SEP-25
  1    7       2276432    22-SEP-25 2380054    23-SEP-25
  1    8       2380054    23-SEP-25 2493024    01-OCT-25
  1    9       2493024    01-OCT-25 2502092    02-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
2       Full    1.17G      DISK        00:02:23     02-OCT-25
        BP Key: 2   Status: AVAILABLE  Compressed: NO  Tag: TAG20251002T18
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/202502/o1_mf_nnndf_TAG20251002T182809_nfwxq3hc_.bkp
  List of Datafiles in backup set 2
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2502114    02-OCT-25              NO    /u01/app/oracle/ora/PROD/system01.dbf
  3       Full 2502114    02-OCT-25              NO    /u01/app/oracle/ora/PROD/sysaux01.dbf
  4       Full 2502114    02-OCT-25              NO    /u01/app/oracle/ora/PROD/undotbs01.dbf
  7       Full 2502114    02-OCT-25              NO    /u01/app/oracle/ora/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
3       5.00K      DISK        00:00:01     02-OCT-25
        BP Key: 3   Status: AVAILABLE  Compressed: NO  Tag: TAG20251002T18
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/202502/o1_mf_annnn_TAG20251002T183104_nfwxwk7m_.bkp

  List of Archived Logs in backup set 3
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    10      2502092    02-OCT-25 2502185    02-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
4       Full    10.20M     DISK        00:00:02     02-OCT-25
        BP Key: 4   Status: AVAILABLE  Compressed: NO  Tag: TAG20251002T18
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/202_02/o1_mf_s_1213468269_nfwxwqso_.bkp
  SPFILE Included: Modification time: 02-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2502200      Ckp time: 02-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
5       Full    10.20M     DISK        00:00:01     08-OCT-25
        BP Key: 5   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T18
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_s_1213987981_ngdsfp1l_.bkp
  SPFILE Included: Modification time: 08-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2607671      Ckp time: 08-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
6       Full    10.20M     DISK        00:00:00     08-OCT-25
        BP Key: 6   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T19
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_s_1213989182_ngdtm6od_.bkp
  SPFILE Included: Modification time: 08-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2608290      Ckp time: 08-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
7       Full    10.17M     DISK        00:00:00     08-OCT-25
        BP Key: 7   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T20
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1213992940_ngdy8nbz_.bkp
  Control File Included: Ckp SCN: 2611507      Ckp time: 08-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
8       Full    10.17M     DISK        00:00:00     08-OCT-25
        BP Key: 8   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T20
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1213994141_ngdzg5ht_.bkp
  Control File Included: Ckp SCN: 2612328      Ckp time: 08-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
9       Full    10.17M     DISK        00:00:00     08-OCT-25
        BP Key: 9   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T21
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1213996543_ngf1s7rw_.bkp
  Control File Included: Ckp SCN: 2614723      Ckp time: 08-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
10      Full    10.17M     DISK        00:00:00     08-OCT-25
        BP Key: 10   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T23
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1213997144_ngf2d08b_.bkp
  Control File Included: Ckp SCN: 2615001      Ckp time: 08-OCT-25

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
11      341.70M    DISK        00:00:05     08-OCT-25
        BP Key: 11   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T26
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/202508/o1_mf_annnn_TAG20251008T233016_ngf9ok1x_.bkp

  List of Archived Logs in backup set 11
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2014310    18-SEP-25 2132215    18-SEP-25
  1    6       2132215    18-SEP-25 2276432    22-SEP-25
  1    7       2276432    22-SEP-25 2380054    23-SEP-25
  1    8       2380054    23-SEP-25 2493024    01-OCT-25
  1    9       2493024    01-OCT-25 2502092    02-OCT-25
  1    10      2502092    02-OCT-25 2502185    02-OCT-25
  1    11      2502185    02-OCT-25 2503729    02-OCT-25
  1    12      2503729    02-OCT-25 2604106    08-OCT-25
  1    13      2604106    08-OCT-25 2606697    08-OCT-25
  1    14      2606697    08-OCT-25 2606715    08-OCT-25
  1    15      2606715    08-OCT-25 2608145    08-OCT-25
  1    16      2608145    08-OCT-25 2618989    08-OCT-25
  1    17      2618989    08-OCT-25 2631639    08-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
12      Full    1.20G      DISK        00:00:54     08-OCT-25
        BP Key: 12   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T22
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/202508/o1_mf_nnndf_TAG20251008T233032_ngf9p0rq_.bkp
  List of Datafiles in backup set 12
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/system01.dbf
  2       Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/dev02.dbf
  3       Full 2631663    08-OCT-25 2631808      NO    /u01/app/oracle/ora/PROD/sysaux01.dbf
  4       Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/undotbs01.dbf
  5       Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/dev01.dbf
  7       Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/users01.dbf
  8       Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/dev03.dbf
  9       Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/udoy01.dbf
  10      Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/udoy02.dbf
  11      Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/udoy03.dbf
  12      Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/amit01.dbf
  13      Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/amit02.dbf
  14      Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/amit03.dbf
  15      Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/avik01.dbf
  16      Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/avik02.dbf
  17      Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/avik03.dbf
  18      Full 2631663    08-OCT-25              NO    /u01/app/oracle/ora/PROD/stock01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
13      3.27M      DISK        00:00:00     08-OCT-25
        BP Key: 13   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T28
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/202508/o1_mf_annnn_TAG20251008T233128_ngf9qrdp_.bkp

  List of Archived Logs in backup set 13
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    18      2631639    08-OCT-25 2631871    08-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
14      Full    10.17M     DISK        00:00:00     08-OCT-25
        BP Key: 14   Status: AVAILABLE  Compressed: NO  Tag: TAG20251008T29
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1214004689_ngf9qsyg_.bkp
  Control File Included: Ckp SCN: 2631884      Ckp time: 08-OCT-25

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
15      349.11M    DISK        00:00:06     09-OCT-25
        BP Key: 15   Status: AVAILABLE  Compressed: NO  Tag: TAG20251009T13
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/202509/o1_mf_annnn_TAG20251009T103923_nggjw3mn_.bkp

  List of Archived Logs in backup set 15
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2014310    18-SEP-25 2132215    18-SEP-25
  1    6       2132215    18-SEP-25 2276432    22-SEP-25
  1    7       2276432    22-SEP-25 2380054    23-SEP-25
  1    8       2380054    23-SEP-25 2493024    01-OCT-25
  1    9       2493024    01-OCT-25 2502092    02-OCT-25
  1    10      2502092    02-OCT-25 2502185    02-OCT-25
  1    11      2502185    02-OCT-25 2503729    02-OCT-25
  1    12      2503729    02-OCT-25 2604106    08-OCT-25
  1    13      2604106    08-OCT-25 2606697    08-OCT-25
  1    14      2606697    08-OCT-25 2606715    08-OCT-25
  1    15      2606715    08-OCT-25 2608145    08-OCT-25
  1    16      2608145    08-OCT-25 2618989    08-OCT-25
  1    17      2618989    08-OCT-25 2631639    08-OCT-25
  1    18      2631639    08-OCT-25 2631871    08-OCT-25
  1    19      2631871    08-OCT-25 2734232    09-OCT-25
  1    20      2734232    09-OCT-25 2735268    09-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
16      Full    1.20G      DISK        00:00:51     09-OCT-25
        BP Key: 16   Status: AVAILABLE  Compressed: NO  Tag: TAG20251009T19
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/202509/o1_mf_nnndf_TAG20251009T103939_nggjwmr9_.bkp
  List of Datafiles in backup set 16
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/system01.dbf
  2       Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/dev02.dbf
  3       Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/sysaux01.dbf
  4       Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/undotbs01.dbf
  5       Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/dev01.dbf
  7       Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/users01.dbf
  8       Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/dev03.dbf
  9       Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/udoy01.dbf
  10      Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/udoy02.dbf
  11      Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/udoy03.dbf
  12      Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/amit01.dbf
  13      Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/amit02.dbf
  14      Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/amit03.dbf
  15      Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/avik01.dbf
  16      Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/avik02.dbf
  17      Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/avik03.dbf
  18      Full 2735291    09-OCT-25              NO    /u01/app/oracle/ora/PROD/stock01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
17      8.00K      DISK        00:00:00     09-OCT-25
        BP Key: 17   Status: AVAILABLE  Compressed: NO  Tag: TAG20251009T14
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/202509/o1_mf_annnn_TAG20251009T104044_nggjyo19_.bkp

  List of Archived Logs in backup set 17
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    21      2735268    09-OCT-25 2735322    09-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
18      Full    10.20M     DISK        00:00:00     09-OCT-25
        BP Key: 18   Status: AVAILABLE  Compressed: NO  Tag: TAG20251009T16
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/202_09/o1_mf_s_1214044846_nggjypos_.bkp
  SPFILE Included: Modification time: 09-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2735335      Ckp time: 09-OCT-25

RMAN> delete backup;

allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=115 device type=DISK

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
1       1       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/backupset/2025_10_02/o1_mf_annnn_TAG20251002T182800_nfwxps5z_.bk
2       2       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/backupset/2025_10_02/o1_mf_nnndf_TAG20251002T182809_nfwxq3hc_.bk
3       3       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/backupset/2025_10_02/o1_mf_annnn_TAG20251002T183104_nfwxwk7m_.bk
4       4       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/autobackup/2025_10_02/o1_mf_s_1213468269_nfwxwqso_.bkp
5       5       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/autobackup/2025_10_08/o1_mf_s_1213987981_ngdsfp1l_.bkp
6       6       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/autobackup/2025_10_08/o1_mf_s_1213989182_ngdtm6od_.bkp
7       7       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/autobackup/2025_10_08/o1_mf_n_1213992940_ngdy8nbz_.bkp
8       8       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/autobackup/2025_10_08/o1_mf_n_1213994141_ngdzg5ht_.bkp
9       9       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/autobackup/2025_10_08/o1_mf_n_1213996543_ngf1s7rw_.bkp
10      10      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/autobackup/2025_10_08/o1_mf_n_1213997144_ngf2d08b_.bkp
11      11      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/backupset/2025_10_08/o1_mf_annnn_TAG20251008T233016_ngf9ok1x_.bk
12      12      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/backupset/2025_10_08/o1_mf_nnndf_TAG20251008T233032_ngf9p0rq_.bk
13      13      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/backupset/2025_10_08/o1_mf_annnn_TAG20251008T233128_ngf9qrdp_.bk
14      14      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/autobackup/2025_10_08/o1_mf_n_1214004689_ngf9qsyg_.bkp
15      15      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/backupset/2025_10_09/o1_mf_annnn_TAG20251009T103923_nggjw3mn_.bk
16      16      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/backupset/2025_10_09/o1_mf_nnndf_TAG20251009T103939_nggjwmr9_.bk
17      17      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/backupset/2025_10_09/o1_mf_annnn_TAG20251009T104044_nggjyo19_.bk
18      18      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovarea/PROD/autobackup/2025_10_09/o1_mf_s_1214044846_nggjypos_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/202502/o1_mf_annnn_TAG20251002T182800_nfwxps5z_.bkp RECID=1 STAMP=1213468081
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/202502/o1_mf_nnndf_TAG20251002T182809_nfwxq3hc_.bkp RECID=2 STAMP=1213468091
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/202502/o1_mf_annnn_TAG20251002T183104_nfwxwk7m_.bkp RECID=3 STAMP=1213468264
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/202_02/o1_mf_s_1213468269_nfwxwqso_.bkp RECID=4 STAMP=1213468271
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_s_1213987981_ngdsfp1l_.bkp RECID=5 STAMP=1213987982
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_s_1213989182_ngdtm6od_.bkp RECID=6 STAMP=1213989182
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1213992940_ngdy8nbz_.bkp RECID=7 STAMP=1213992940
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1213994141_ngdzg5ht_.bkp RECID=8 STAMP=1213994141
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1213996543_ngf1s7rw_.bkp RECID=9 STAMP=1213996543
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1213997144_ngf2d08b_.bkp RECID=10 STAMP=1213997144
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/202508/o1_mf_annnn_TAG20251008T233016_ngf9ok1x_.bkp RECID=11 STAMP=1214004617
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/202508/o1_mf_nnndf_TAG20251008T233032_ngf9p0rq_.bkp RECID=12 STAMP=1214004632
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/202508/o1_mf_annnn_TAG20251008T233128_ngf9qrdp_.bkp RECID=13 STAMP=1214004688
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/202_08/o1_mf_n_1214004689_ngf9qsyg_.bkp RECID=14 STAMP=1214004689
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/202509/o1_mf_annnn_TAG20251009T103923_nggjw3mn_.bkp RECID=15 STAMP=1214044763
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/202509/o1_mf_nnndf_TAG20251009T103939_nggjwmr9_.bkp RECID=16 STAMP=1214044779
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/202509/o1_mf_annnn_TAG20251009T104044_nggjyo19_.bkp RECID=17 STAMP=1214044845
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/202_09/o1_mf_s_1214044846_nggjypos_.bkp RECID=18 STAMP=1214044846
Deleted 18 objects


RMAN> backup database plus archivelog;


Starting backup at 09-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1212174438
input archived log thread=1 sequence=6 RECID=2 STAMP=1212499903
input archived log thread=1 sequence=7 RECID=3 STAMP=1212620822
input archived log thread=1 sequence=8 RECID=4 STAMP=1213362764
input archived log thread=1 sequence=9 RECID=5 STAMP=1213468080
input archived log thread=1 sequence=10 RECID=6 STAMP=1213468263
input archived log thread=1 sequence=11 RECID=7 STAMP=1213469330
input archived log thread=1 sequence=12 RECID=8 STAMP=1213985280
input archived log thread=1 sequence=13 RECID=9 STAMP=1213986621
input archived log thread=1 sequence=14 RECID=10 STAMP=1213986662
input archived log thread=1 sequence=15 RECID=11 STAMP=1213988845
input archived log thread=1 sequence=16 RECID=12 STAMP=1213999211
input archived log thread=1 sequence=17 RECID=13 STAMP=1214004616
input archived log thread=1 sequence=18 RECID=14 STAMP=1214004688
input archived log thread=1 sequence=19 RECID=15 STAMP=1214044576
input archived log thread=1 sequence=20 RECID=16 STAMP=1214044762
input archived log thread=1 sequence=21 RECID=17 STAMP=1214044844
input archived log thread=1 sequence=22 RECID=18 STAMP=1214047349
input archived log thread=1 sequence=23 RECID=19 STAMP=1214047625
channel ORA_DISK_1: starting piece 1 at 09-OCT-25
channel ORA_DISK_1: finished piece 1 at 09-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_09/f_annnn_TAG20251009T112705_nggmokvy_.bkp tag=TAG20251009T112705 comment=NO
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 09-OCT-25

Starting backup at 09-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system0f
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux0f
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbsbf
input datafile file number=00018 name=/u01/app/oracle/oradata/PROD/stock01
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/udoy01.
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/udoy03.
input datafile file number=00012 name=/u01/app/oracle/oradata/PROD/amit01.
input datafile file number=00014 name=/u01/app/oracle/oradata/PROD/amit03.
input datafile file number=00017 name=/u01/app/oracle/oradata/PROD/avik03.
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/dev01.d
input datafile file number=00016 name=/u01/app/oracle/oradata/PROD/avik02.
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/dev03.d
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/udoy02.
input datafile file number=00013 name=/u01/app/oracle/oradata/PROD/amit02.
input datafile file number=00015 name=/u01/app/oracle/oradata/PROD/avik01.
input datafile file number=00002 name=/u01/app/oracle/oradata/PROD/dev02.d
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01
channel ORA_DISK_1: starting piece 1 at 09-OCT-25
channel ORA_DISK_1: finished piece 1 at 09-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_09/f_nnndf_TAG20251009T112721_nggmp1ps_.bkp tag=TAG20251009T112721 comment=NO
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:35
Finished backup at 09-OCT-25

Starting backup at 09-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=24 RECID=20 STAMP=1214047676
channel ORA_DISK_1: starting piece 1 at 09-OCT-25
channel ORA_DISK_1: finished piece 1 at 09-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_09/f_annnn_TAG20251009T112756_nggmq4vj_.bkp tag=TAG20251009T112756 comment=NO
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 09-OCT-25

Starting Control File and SPFILE Autobackup at 09-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_09mf_s_1214047677_nggmq6g0_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 09-OCT-25

RMAN> exit


Recovery Manager complete.

SQL> conn sys/oracle
ERROR:
ORA-28009: connection as SYS should be as SYSDBA or SYSOPER


Warning: You are no longer connected to ORACLE.
SQL> conn scott/tiger
ERROR:
ORA-01017: invalid username/password; logon denied


SQL> conn /as sysdba
Connected.
SQL> select * from scott.dept;

    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       DALLAS
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> ALTER SYSTEM FLUSH BUFFER_CACHE
  2  ;

System altered.

SQL> ^C

SQL> ALTER SYSTEM FLUSH BUFFER_CACHE;

System altered.

SQL> /

System altered.

SQL> /

System altered.

SQL>  alter system flush shared_pool;

System altered.

SQL> /

System altered.

SQL> /

System altered.

SQL> select * from scott.dept;
select * from scott.dept
                    *
ERROR at line 1:
ORA-01116: error in opening database file 7
ORA-01110: data file 7: '/u01/app/oracle/oradata/PROD/users01.dbf'
ORA-27041: unable to open file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 3


SQL> /

    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       DALLAS
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> ALTER SYSTEM FLUSH BUFFER_CACHE;

System altered.

SQL> /

System altered.

SQL> /

System altered.

SQL>
SQL>  alter system flush shared_pool;

System altered.

SQL> /

System altered.

SQL> /

System altered.

SQL> /

System altered.

SQL> ALTER SYSTEM FLUSH BUFFER_CACHE;

System altered.

SQL> /

System altered.

SQL> alter system flush shared_pool;

System altered.

SQL> /

System altered.

SQL> ^C

SQL> select * from scott.dept;
select * from scott.dept
                    *
ERROR at line 1:
ORA-01116: error in opening database file 7
ORA-01110: data file 7: '/u01/app/oracle/oradata/PROD/users01.dbf'
ORA-27041: unable to open file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 3


SQL> /
select * from scott.dept
                    *
ERROR at line 1:
ORA-01116: error in opening database file 7
ORA-01110: data file 7: '/u01/app/oracle/oradata/PROD/users01.dbf'
ORA-27041: unable to open file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 3


SQL> select * from scott.emp;
select * from scott.emp
                    *
ERROR at line 1:
ORA-01116: error in opening database file 7
ORA-01110: data file 7: '/u01/app/oracle/oradata/PROD/users01.dbf'
ORA-27041: unable to open file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 3


SQL> ok
SP2-0042: unknown command "ok" - rest of line ignored.
SQL>
SQL> show user
USER is "SYS"
SQL> alter database datafile '/u01/app/oracle/oradata/PROD/users01.dbf'offline;

Database altered.

SQL> alter database datafile '/u01/app/oracle/oradata/PROD/users01.dbf'online;

Database altered.

SQL> select * from scott.emp;

     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7369 SMITH      CLERK           7902 17-DEC-80        800
        20

      7499 ALLEN      SALESMAN        7698 20-FEB-81       1600        300
        30

      7521 WARD       SALESMAN        7698 22-FEB-81       1250        500
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7566 JONES      MANAGER         7839 02-APR-81       2975
        20

      7654 MARTIN     SALESMAN        7698 28-SEP-81       1250       1400
        30

      7698 BLAKE      MANAGER         7839 01-MAY-81       2850
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7782 CLARK      MANAGER         7839 09-JUN-81       2450
        10

      7788 SCOTT      ANALYST         7566 19-APR-87       3000
        20

      7839 KING       PRESIDENT            17-NOV-81       5000
        10


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7844 TURNER     SALESMAN        7698 08-SEP-81       1500          0
        30

      7876 ADAMS      CLERK           7788 23-MAY-87       1100
        20

      7900 JAMES      CLERK           7698 03-DEC-81        950
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7902 FORD       ANALYST         7566 03-DEC-81       3000
        20

      7934 MILLER     CLERK           7782 23-JAN-82       1300
        10


14 rows selected.


_**TERMINAL 2:**_

login as: oracle
oracle@192.168.31.105's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.105                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Oct  9 11:20:37 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ?
ORACLE_HOME = [/home/oracle] ?
ORACLE_BASE environment variable is not being set since this
information is not available for the current user ID oracle.
You can set ORACLE_BASE manually if it is required.
Resetting ORACLE_BASE to its previous value or ORACLE_HOME
The Oracle base has been set to /home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/oradata/PROD/
[oracle@localhost PROD]$ ll
total 3025164
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:22 amit01.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:22 amit02.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:22 amit03.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:22 avik01.dbf
-rw-r-----. 1 oracle oinstall  26222592 Oct  9 11:22 avik02.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:22 avik03.dbf
-rw-r-----. 1 oracle oinstall  10600448 Oct  9 11:24 control01.ctl
-rw-r-----. 1 oracle oinstall  26222592 Oct  9 11:22 dev01.dbf
-rw-r-----. 1 oracle oinstall  15736832 Oct  9 11:22 dev02.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:22 dev03.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:22 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:22 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:24 redo03.log
-rw-r-----. 1 oracle oinstall  20972032 Oct  9 11:22 redo04.log
-rw-r-----. 1 oracle oinstall 209723392 Oct  9 11:22 stock01.dbf
-rw-r-----. 1 oracle oinstall 597696512 Oct  9 11:22 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  9 11:22 system01.dbf
-rw-r-----. 1 oracle oinstall  52436992 Oct  8 23:37 temp01a.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  8 23:37 temp01.dbf
-rw-r-----. 1 oracle oinstall 104865792 Oct  8 23:37 temp_new01.dbf
-rw-r-----. 1 oracle oinstall  52436992 Oct  8 23:37 temp_new02.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:22 udoy01.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:22 udoy02.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:22 udoy03.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  9 11:22 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Oct  9 11:22 users01.dbf
[oracle@localhost PROD]$ rm users01.dbf
[oracle@localhost PROD]$ ls -ltr
total 3020036
-rw-r-----. 1 oracle oinstall  20979712 Oct  8 23:37 temp01.dbf
-rw-r-----. 1 oracle oinstall  52436992 Oct  8 23:37 temp_new02.dbf
-rw-r-----. 1 oracle oinstall 104865792 Oct  8 23:37 temp_new01.dbf
-rw-r-----. 1 oracle oinstall  52436992 Oct  8 23:37 temp01a.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:22 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:27 redo03.log
-rw-r-----. 1 oracle oinstall 954212352 Oct  9 11:27 system01.dbf
-rw-r-----. 1 oracle oinstall 597696512 Oct  9 11:27 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  9 11:27 undotbs01.dbf
-rw-r-----. 1 oracle oinstall 209723392 Oct  9 11:27 stock01.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 udoy01.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 udoy03.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 amit01.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 amit03.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 avik03.dbf
-rw-r-----. 1 oracle oinstall  26222592 Oct  9 11:27 dev01.dbf
-rw-r-----. 1 oracle oinstall  26222592 Oct  9 11:27 avik02.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:27 dev03.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:27 udoy02.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:27 amit02.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:27 avik01.dbf
-rw-r-----. 1 oracle oinstall  15736832 Oct  9 11:27 dev02.dbf
-rw-r-----. 1 oracle oinstall  20972032 Oct  9 11:27 redo04.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:28 redo01.log
-rw-r-----. 1 oracle oinstall  10600448 Oct  9 11:28 control01.ctl
[oracle@localhost PROD]$ ls -ltr
total 3020036
-rw-r-----. 1 oracle oinstall  20979712 Oct  8 23:37 temp01.dbf
-rw-r-----. 1 oracle oinstall  52436992 Oct  8 23:37 temp_new02.dbf
-rw-r-----. 1 oracle oinstall 104865792 Oct  8 23:37 temp_new01.dbf
-rw-r-----. 1 oracle oinstall  52436992 Oct  8 23:37 temp01a.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:22 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:27 redo03.log
-rw-r-----. 1 oracle oinstall 954212352 Oct  9 11:27 system01.dbf
-rw-r-----. 1 oracle oinstall 597696512 Oct  9 11:27 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  9 11:27 undotbs01.dbf
-rw-r-----. 1 oracle oinstall 209723392 Oct  9 11:27 stock01.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 udoy01.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 udoy03.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 amit01.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 amit03.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:27 avik03.dbf
-rw-r-----. 1 oracle oinstall  26222592 Oct  9 11:27 dev01.dbf
-rw-r-----. 1 oracle oinstall  26222592 Oct  9 11:27 avik02.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:27 dev03.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:27 udoy02.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:27 amit02.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:27 avik01.dbf
-rw-r-----. 1 oracle oinstall  15736832 Oct  9 11:27 dev02.dbf
-rw-r-----. 1 oracle oinstall  20972032 Oct  9 11:27 redo04.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:31 redo01.log
-rw-r-----. 1 oracle oinstall  10600448 Oct  9 11:31 control01.ctl
[oracle@localhost PROD]$ pwd
/u01/app/oracle/oradata/PROD
[oracle@localhost PROD]$ ll
total 3020036
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:32 amit01.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:32 amit02.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:32 amit03.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:32 avik01.dbf
-rw-r-----. 1 oracle oinstall  26222592 Oct  9 11:32 avik02.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:32 avik03.dbf
-rw-r-----. 1 oracle oinstall  10600448 Oct  9 11:35 control01.ctl
-rw-r-----. 1 oracle oinstall  26222592 Oct  9 11:32 dev01.dbf
-rw-r-----. 1 oracle oinstall  15736832 Oct  9 11:32 dev02.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:32 dev03.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:35 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:22 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  9 11:27 redo03.log
-rw-r-----. 1 oracle oinstall  20972032 Oct  9 11:27 redo04.log
-rw-r-----. 1 oracle oinstall 209723392 Oct  9 11:32 stock01.dbf
-rw-r-----. 1 oracle oinstall 597696512 Oct  9 11:34 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  9 11:32 system01.dbf
-rw-r-----. 1 oracle oinstall  52436992 Oct  8 23:37 temp01a.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  8 23:37 temp01.dbf
-rw-r-----. 1 oracle oinstall 104865792 Oct  8 23:37 temp_new01.dbf
-rw-r-----. 1 oracle oinstall  52436992 Oct  8 23:37 temp_new02.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:32 udoy01.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  9 11:32 udoy02.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  9 11:32 udoy03.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  9 11:34 undotbs01.dbf
[oracle@localhost PROD]$ ls
amit01.dbf  avik03.dbf     redo01.log   sysaux01.dbf    temp_new02.dbf
amit02.dbf  control01.ctl  redo02.log   system01.dbf    udoy01.dbf
amit03.dbf  dev01.dbf      redo03.log   temp01a.dbf     udoy02.dbf
avik01.dbf  dev02.dbf      redo04.log   temp01.dbf      udoy03.dbf
avik02.dbf  dev03.dbf      stock01.dbf  temp_new01.dbf  undotbs01.dbf
[oracle@localhost PROD]$

_**TERMINAL 3**_

login as: oracle
oracle@192.168.31.105's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.105                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Oct  9 11:25:55 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus scott/tiger

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 9 12:17:42 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

ERROR:
ORA-01017: invalid username/password; logon denied


Enter user-name: oracle
Enter password:
ERROR:
ORA-01005: null password given; logon denied


Enter user-name:
ERROR:
ORA-01017: invalid username/password; logon denied


SP2-0157: unable to CONNECT to ORACLE after 3 attempts, exiting SQL*Plus
[oracle@localhost ~]$ sqlplus scott/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 9 12:19:56 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Mon Sep 22 2025 13:35:57 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select * from emp;
select * from emp
              *
ERROR at line 1:
ORA-01116: error in opening database file 7
ORA-01110: data file 7: '/u01/app/oracle/oradata/PROD/users01.dbf'
ORA-27041: unable to open file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 3


SQL> select * from dept;
select * from dept
              *
ERROR at line 1:
ORA-01116: error in opening database file 7
ORA-01110: data file 7: '/u01/app/oracle/oradata/PROD/users01.dbf'
ORA-27041: unable to open file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 3


SQL> ok-----
>
SP2-0042: unknown command "ok---- " - rest of line ignored.
SQL> show user
USER is "SCOTT"
SQL> conn / as sysdba
Connected.
SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Oct 9 12:33:39 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=624012031)

RMAN> restore datafile 7;

Starting restore at 09-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=68 device type=DISK

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: reading from backup piece /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_09/o1_mf_nnndf_TAG20251009T112721_nggmp1ps_.bkp
channel ORA_DISK_1: piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_09/o1_mf_nnndf_TAG20251009T112721_nggmp1ps_.bkp tag=TAG20251009T112721
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 09-OCT-25

RMAN> recover datafile 7;

Starting recover at 09-OCT-25
using channel ORA_DISK_1

starting media recovery
media recovery complete, elapsed time: 00:00:01

Finished recover at 09-OCT-25

RMAN>


