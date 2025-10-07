
login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Tue Oct  7 10:13:44 2025
[oracle@localhost ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Oct 7 10:15:52 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1140849904 bytes
Fixed Size                  8895728 bytes
Variable Size             301989888 bytes
Database Buffers          822083584 bytes
Redo Buffers                7880704 bytes
Database mounted.
Database opened.
SQL> select name,open_mode from v$database;

NAME      OPEN_MODE
--------- --------------------
ORCL      READ WRITE

SQL> archive log list;
Database log mode              Archive Mode
Automatic archival             Enabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     14
Next log sequence to archive   16
Current log sequence           16
SQL> !
[oracle@localhost ~]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Tue Oct 7 12:53:38 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1740999303)

TO FIND OUT WHTHER THERE IS ANY PREVIOUS BACKUP TAKEN:

RMAN> list backup;

using target database control file instead of recovery catalog

List of Backup Sets
===================


BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
8       Full    10.20M     DISK        00:00:01     06-OCT-25
        BP Key: 8   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T221210
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213827130_ng7wc3c0_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2325875      Ckp time: 06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
9       Full    96.00K     DISK        00:00:00     06-OCT-25
        BP Key: 9   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T225454
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnsnf_TAG20251006T225454_ng7yv6wd_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
10      Full    10.20M     DISK        00:00:01     06-OCT-25
        BP Key: 10   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T225455
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213829695_ng7yv85k_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2329744      Ckp time: 06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
11      Full    10.17M     DISK        00:00:01     06-OCT-25
        BP Key: 11   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T225622
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_ncnnf_TAG20251006T225622_ng7yxzm6_.bkp
  Control File Included: Ckp SCN: 2329813      Ckp time: 06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
12      Full    10.20M     DISK        00:00:00     06-OCT-25
        BP Key: 12   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T225624
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213829784_ng7yy0wl_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2329821      Ckp time: 06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
13      Full    2.65M      DISK        00:00:00     06-OCT-25
        BP Key: 13   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T230824
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T230824_ng7znjrc_.bkp
  List of Datafiles in backup set 13
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  7       Full 2330334    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
14      Full    10.20M     DISK        00:00:01     06-OCT-25
        BP Key: 14   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T230825
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830505_ng7znl41_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2330342      Ckp time: 06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
15      Full    1.18G      DISK        00:00:45     06-OCT-25
        BP Key: 15   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T231154
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231154_ng7zv2qd_.bkp
  List of Datafiles in backup set 15
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2330465    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/system01.dbf
  2       Full 2330465    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha02.dbf
  3       Full 2330465    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sysaux01.dbf
  4       Full 2330465    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/undotbs01.dbf
  5       Full 2330465    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
16      Full    10.20M     DISK        00:00:01     06-OCT-25
        BP Key: 16   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T231249
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830769_ng7zwt7y_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2330494      Ckp time: 06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
17      Full    72.59M     DISK        00:00:01     06-OCT-25
        BP Key: 17   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T231334
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231334_ng7zy70g_.bkp
  List of Datafiles in backup set 17
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  7       Full 2330534    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf
  8       Full 2330534    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/dev01.dbf
  9       Full 2330534    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/udoy01.dbf
  10      Full 2330534    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/stock01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
18      Full    10.20M     DISK        00:00:00     06-OCT-25
        BP Key: 18   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T231338
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830818_ng7zyb8h_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2330543      Ckp time: 06-OCT-25

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
19      335.72M    DISK        00:00:05     06-OCT-25
        BP Key: 19   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T231625
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T231625_ng803lf2_.bkp

  List of Archived Logs in backup set 19
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2022439    30-SEP-25 2035686    02-OCT-25
  1    6       2035686    02-OCT-25 2035737    02-OCT-25
  1    7       2035737    02-OCT-25 2037743    02-OCT-25
  1    8       2037743    02-OCT-25 2037943    02-OCT-25
  1    9       2037943    02-OCT-25 2037953    02-OCT-25
  1    10      2037953    02-OCT-25 2138652    03-OCT-25
  1    11      2138652    03-OCT-25 2239655    05-OCT-25
  1    12      2239655    05-OCT-25 2319696    06-OCT-25
  1    13      2319696    06-OCT-25 2330644    06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
20      Full    1.25G      DISK        00:00:51     06-OCT-25
        BP Key: 20   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T231641
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231641_ng8041qc_.bkp
  List of Datafiles in backup set 20
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2330660    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/system01.dbf
  2       Full 2330660    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha02.dbf
  3       Full 2330660    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sysaux01.dbf
  4       Full 2330660    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/undotbs01.dbf
  5       Full 2330660    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha01.dbf
  7       Full 2330660    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf
  8       Full 2330660    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/dev01.dbf
  9       Full 2330660    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/udoy01.dbf
  10      Full 2330660    06-OCT-25              NO    /u01/app/oracle/oradata/ORCL/stock01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
21      5.00K      DISK        00:00:00     06-OCT-25
        BP Key: 21   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T231737
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T231737_ng805s44_.bkp

  List of Archived Logs in backup set 21
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    14      2330644    06-OCT-25 2330687    06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
22      Full    10.20M     DISK        00:00:00     06-OCT-25
        BP Key: 22   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T231738
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213831058_ng805tf3_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2330700      Ckp time: 06-OCT-25

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
23      17.84M     DISK        00:00:00     06-OCT-25
        BP Key: 23   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T232730
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T232730_ng80rblg_.bkp

  List of Archived Logs in backup set 23
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    13      2319696    06-OCT-25 2330644    06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
24      Full    10.20M     DISK        00:00:00     06-OCT-25
        BP Key: 24   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T232731
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213831651_ng80rctv_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2331115      Ckp time: 06-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
25      Incr 0  1.26G      DISK        00:00:44     07-OCT-25
        BP Key: 25   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T011450
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T011450_ng871lfo_.bkp
  List of Datafiles in backup set 25
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    0  Incr 2335724    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/system01.dbf
  2    0  Incr 2335724    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha02.dbf
  3    0  Incr 2335724    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sysaux01.dbf
  4    0  Incr 2335724    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/undotbs01.dbf
  5    0  Incr 2335724    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha01.dbf
  7    0  Incr 2335724    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf
  8    0  Incr 2335724    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/dev01.dbf
  9    0  Incr 2335724    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/udoy01.dbf
  10   0  Incr 2335724    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/stock01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
26      Full    10.20M     DISK        00:00:00     07-OCT-25
        BP Key: 26   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T011545
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838145_ng8739wv_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2335765      Ckp time: 07-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
27      Incr 1  344.00K    DISK        00:00:15     07-OCT-25
        BP Key: 27   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T011842
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T011842_ng878tcb_.bkp
  List of Datafiles in backup set 27
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    1  Incr 2335856    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/system01.dbf
  2    1  Incr 2335856    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha02.dbf
  3    1  Incr 2335856    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sysaux01.dbf
  4    1  Incr 2335856    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/undotbs01.dbf
  5    1  Incr 2335856    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha01.dbf
  7    1  Incr 2335856    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf
  8    1  Incr 2335856    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/dev01.dbf
  9    1  Incr 2335856    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/udoy01.dbf
  10   1  Incr 2335856    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/stock01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
28      Full    10.20M     DISK        00:00:00     07-OCT-25
        BP Key: 28   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T011907
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838347_ng879mkp_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2335872      Ckp time: 07-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
29      Incr 1  528.00K    DISK        00:00:16     07-OCT-25
        BP Key: 29   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T012141
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T012141_ng87gg2d_.bkp
  List of Datafiles in backup set 29
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    1  Incr 2336043    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/system01.dbf
  2    1  Incr 2336043    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha02.dbf
  3    1  Incr 2336043    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sysaux01.dbf
  4    1  Incr 2336043    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/undotbs01.dbf
  5    1  Incr 2336043    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha01.dbf
  7    1  Incr 2336043    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf
  8    1  Incr 2336043    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/dev01.dbf
  9    1  Incr 2336043    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/udoy01.dbf
  10   1  Incr 2336043    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/stock01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
30      Full    10.20M     DISK        00:00:00     07-OCT-25
        BP Key: 30   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T012207
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838527_ng87h789_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2336059      Ckp time: 07-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
31      Incr 0  2.65M      DISK        00:00:00     07-OCT-25
        BP Key: 31   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T012611
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T012611_ng87pvvx_.bkp
  List of Datafiles in backup set 31
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  7    0  Incr 2336175    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
32      Full    10.20M     DISK        00:00:01     07-OCT-25
        BP Key: 32   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T012612
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838772_ng87px3p_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2336183      Ckp time: 07-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
33      Incr 0  1.26G      DISK        00:00:31     07-OCT-25
        BP Key: 33   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T012703
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T012703_ng87rhl1_.bkp
  List of Datafiles in backup set 33
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    0  Incr 2336234    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/system01.dbf
  2    0  Incr 2336234    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha02.dbf
  3    0  Incr 2336234    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sysaux01.dbf
  4    0  Incr 2336234    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/undotbs01.dbf
  5    0  Incr 2336234    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha01.dbf
  7    0  Incr 2336234    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf
  8    0  Incr 2336234    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/dev01.dbf
  9    0  Incr 2336234    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/udoy01.dbf
  10   0  Incr 2336234    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/stock01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
34      Full    10.20M     DISK        00:00:01     07-OCT-25
        BP Key: 34   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T012738
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838858_ng87sm6r_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2336257      Ckp time: 07-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
35      Incr 1  160.00K    DISK        00:00:15     07-OCT-25
        BP Key: 35   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T012914
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T012914_ng87wl7g_.bkp
  List of Datafiles in backup set 35
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    1  Incr 2336314    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/system01.dbf
  2    1  Incr 2336314    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha02.dbf
  3    1  Incr 2336314    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sysaux01.dbf
  4    1  Incr 2336314    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/undotbs01.dbf
  5    1  Incr 2336314    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha01.dbf
  7    1  Incr 2336314    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf
  8    1  Incr 2336314    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/dev01.dbf
  9    1  Incr 2336314    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/udoy01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
36      Full    10.20M     DISK        00:00:00     07-OCT-25
        BP Key: 36   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T012939
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838979_ng87xcnk_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2336333      Ckp time: 07-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
37      Incr 1  10.54M     DISK        00:00:16     07-OCT-25
        BP Key: 37   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T013055
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T013055_ng87zrdv_.bkp
  List of Datafiles in backup set 37
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    1  Incr 2337426    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/system01.dbf
  2    1  Incr 2337426    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha02.dbf
  3    1  Incr 2337426    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sysaux01.dbf
  4    1  Incr 2337426    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/undotbs01.dbf
  5    1  Incr 2337426    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/sha01.dbf
  7    1  Incr 2337426    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf
  8    1  Incr 2337426    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/dev01.dbf
  9    1  Incr 2337426    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/udoy01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
38      Full    10.20M     DISK        00:00:01     07-OCT-25
        BP Key: 38   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T013120
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213839080_ng880k6o_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2337443      Ckp time: 07-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
39      Incr 1  48.00K     DISK        00:00:00     07-OCT-25
        BP Key: 39   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T013218
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T013218_ng882btv_.bkp
  List of Datafiles in backup set 39
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  7    1  Incr 2337487    07-OCT-25              NO    /u01/app/oracle/oradata/ORCL/users01.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
40      Full    10.20M     DISK        00:00:01     07-OCT-25
        BP Key: 40   Status: AVAILABLE  Compressed: NO  Tag: TAG20251007T013219
        Piece Name: /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213839139_ng882d2x_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: ORCL
  Control File Included: Ckp SCN: 2337495      Ckp time: 07-OCT-25

RMAN> list backup summary;


List of Backups
===============
Key     TY LV S Device Type Completion Time #Pieces #Copies Compressed Tag
------- -- -- - ----------- --------------- ------- ------- ---------- ---
8       B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T221210
9       B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T225454
10      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T225455
11      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T225622
12      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T225624
13      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T230824
14      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T230825
15      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T231154
16      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T231249
17      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T231334
18      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T231338
19      B  A  A DISK        06-OCT-25       1       1       NO         TAG20251006T231625
20      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T231641
21      B  A  A DISK        06-OCT-25       1       1       NO         TAG20251006T231737
22      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T231738
23      B  A  A DISK        06-OCT-25       1       1       NO         TAG20251006T232730
24      B  F  A DISK        06-OCT-25       1       1       NO         TAG20251006T232731
25      B  0  A DISK        07-OCT-25       1       1       NO         TAG20251007T011450
26      B  F  A DISK        07-OCT-25       1       1       NO         TAG20251007T011545
27      B  1  A DISK        07-OCT-25       1       1       NO         TAG20251007T011842
28      B  F  A DISK        07-OCT-25       1       1       NO         TAG20251007T011907
29      B  1  A DISK        07-OCT-25       1       1       NO         TAG20251007T012141
30      B  F  A DISK        07-OCT-25       1       1       NO         TAG20251007T012207
31      B  0  A DISK        07-OCT-25       1       1       NO         TAG20251007T012611
32      B  F  A DISK        07-OCT-25       1       1       NO         TAG20251007T012612
33      B  0  A DISK        07-OCT-25       1       1       NO         TAG20251007T012703
34      B  F  A DISK        07-OCT-25       1       1       NO         TAG20251007T012738
35      B  1  A DISK        07-OCT-25       1       1       NO         TAG20251007T012914
36      B  F  A DISK        07-OCT-25       1       1       NO         TAG20251007T012939
37      B  1  A DISK        07-OCT-25       1       1       NO         TAG20251007T013055
38      B  F  A DISK        07-OCT-25       1       1       NO         TAG20251007T013120
39      B  1  A DISK        07-OCT-25       1       1       NO         TAG20251007T013218
40      B  F  A DISK        07-OCT-25       1       1       NO         TAG20251007T013219


TO DELETE PREVIOUS BACKUP:

RMAN> DELETE BACKUP;

allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=112 device type=DISK

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
8       8       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213827130_ng7wc3c0_.bkp
9       9       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnsnf_TAG20251006T225454_ng7yv6wd_.bkp
10      10      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213829695_ng7yv85k_.bkp
11      11      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_ncnnf_TAG20251006T225622_ng7yxzm6_.bkp
12      12      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213829784_ng7yy0wl_.bkp
13      13      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T230824_ng7znjrc_.bkp
14      14      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830505_ng7znl41_.bkp
15      15      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231154_ng7zv2qd_.bkp
16      16      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830769_ng7zwt7y_.bkp
17      17      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231334_ng7zy70g_.bkp
18      18      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830818_ng7zyb8h_.bkp
19      19      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T231625_ng803lf2_.bkp
20      20      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231641_ng8041qc_.bkp
21      21      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T231737_ng805s44_.bkp
22      22      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213831058_ng805tf3_.bkp
23      23      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T232730_ng80rblg_.bkp
24      24      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213831651_ng80rctv_.bkp
25      25      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T011450_ng871lfo_.bkp
26      26      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838145_ng8739wv_.bkp
27      27      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T011842_ng878tcb_.bkp
28      28      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838347_ng879mkp_.bkp
29      29      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T012141_ng87gg2d_.bkp
30      30      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838527_ng87h789_.bkp
31      31      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T012611_ng87pvvx_.bkp
32      32      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838772_ng87px3p_.bkp
33      33      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T012703_ng87rhl1_.bkp
34      34      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838858_ng87sm6r_.bkp
35      35      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T012914_ng87wl7g_.bkp
36      36      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838979_ng87xcnk_.bkp
37      37      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T013055_ng87zrdv_.bkp
38      38      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213839080_ng880k6o_.bkp
39      39      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T013218_ng882btv_.bkp
40      40      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213839139_ng882d2x_.bkp

Do you really want to delete the above objects (enter YES or NO)? YES
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213827130_ng7wc3c0_.bkp RECID=8 STAMP=1213827131
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnsnf_TAG20251006T225454_ng7yv6wd_.bkp RECID=9 STAMP=1213829694
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213829695_ng7yv85k_.bkp RECID=10 STAMP=1213829696
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_ncnnf_TAG20251006T225622_ng7yxzm6_.bkp RECID=11 STAMP=1213829783
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213829784_ng7yy0wl_.bkp RECID=12 STAMP=1213829784
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T230824_ng7znjrc_.bkp RECID=13 STAMP=1213830504
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830505_ng7znl41_.bkp RECID=14 STAMP=1213830506
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231154_ng7zv2qd_.bkp RECID=15 STAMP=1213830714
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830769_ng7zwt7y_.bkp RECID=16 STAMP=1213830770
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231334_ng7zy70g_.bkp RECID=17 STAMP=1213830815
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213830818_ng7zyb8h_.bkp RECID=18 STAMP=1213830818
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T231625_ng803lf2_.bkp RECID=19 STAMP=1213830986
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_nnndf_TAG20251006T231641_ng8041qc_.bkp RECID=20 STAMP=1213831001
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T231737_ng805s44_.bkp RECID=21 STAMP=1213831057
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213831058_ng805tf3_.bkp RECID=22 STAMP=1213831058
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_06/o1_mf_annnn_TAG20251006T232730_ng80rblg_.bkp RECID=23 STAMP=1213831650
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_06/o1_mf_s_1213831651_ng80rctv_.bkp RECID=24 STAMP=1213831651
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T011450_ng871lfo_.bkp RECID=25 STAMP=1213838090
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838145_ng8739wv_.bkp RECID=26 STAMP=1213838145
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T011842_ng878tcb_.bkp RECID=27 STAMP=1213838322
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838347_ng879mkp_.bkp RECID=28 STAMP=1213838347
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T012141_ng87gg2d_.bkp RECID=29 STAMP=1213838502
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838527_ng87h789_.bkp RECID=30 STAMP=1213838527
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T012611_ng87pvvx_.bkp RECID=31 STAMP=1213838771
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838772_ng87px3p_.bkp RECID=32 STAMP=1213838773
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd0_TAG20251007T012703_ng87rhl1_.bkp RECID=33 STAMP=1213838823
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838858_ng87sm6r_.bkp RECID=34 STAMP=1213838859
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T012914_ng87wl7g_.bkp RECID=35 STAMP=1213838954
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213838979_ng87xcnk_.bkp RECID=36 STAMP=1213838979
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T013055_ng87zrdv_.bkp RECID=37 STAMP=1213839056
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213839080_ng880k6o_.bkp RECID=38 STAMP=1213839081
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnnd1_TAG20251007T013218_ng882btv_.bkp RECID=39 STAMP=1213839138
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213839139_ng882d2x_.bkp RECID=40 STAMP=1213839140
Deleted 33 objects

TO CHECK AND VERIFY WHETHER MY BACKUP IS DELETED OR NOT:

RMAN> LIST BACKUP;

specification does not match any backup in the repository

NOW WE HAVE TO AGAIN TAKE BACKUP OF THE DATABASE PLUS ARCHIVELOG:

RMAN> BACKUP DATABASE PLUS ARCHIVELOG;


Starting backup at 07-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=13 RECID=9 STAMP=1213830985
input archived log thread=1 sequence=14 RECID=10 STAMP=1213831056
input archived log thread=1 sequence=15 RECID=11 STAMP=1213870575
input archived log thread=1 sequence=16 RECID=12 STAMP=1213880814
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_annnn_TAG20251007T130655_ng9jrq66_.bkp tag=TAG20251007T130655 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:03
Finished backup at 07-OCT-25

Starting backup at 07-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/ORCL/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/ORCL/udoy01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/ORCL/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/ORCL/sha01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/ORCL/sha02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_nnndf_TAG20251007T130658_ng9jrtj5_.bkp tag=TAG20251007T130658 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:35
Finished backup at 07-OCT-25

Starting backup at 07-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=17 RECID=13 STAMP=1213880853
channel ORA_DISK_1: starting piece 1 at 07-OCT-25
channel ORA_DISK_1: finished piece 1 at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_07/o1_mf_annnn_TAG20251007T130733_ng9jsy1f_.bkp tag=TAG20251007T130733 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 07-OCT-25

Starting Control File and SPFILE Autobackup at 07-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213880855_ng9jszlr_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-OCT-25


_**TERMINAL 2 IN MOBAXTERM TERMINAL**_:

login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Tue Oct  7 10:15:21 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Oct 7 13:11:49 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show parameter spfile;

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
spfile                               string      /u01/app/oracle/product/19.0.0
                                                 /dbhome_1/dbs/spfileorcl.ora
SQL> 

TERMINAL 3 IN MOBAXTERM:

login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Tue Oct  7 13:11:29 2025 from anirbanbasak.lan
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 20760
-rw-rw----. 1 oracle oinstall     1544 Oct  7 13:13 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct  5 11:20 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1156 Oct  4 22:18 initprod.ora
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Oct  7 13:07 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall 10600448 Oct  5 17:50 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Oct  7 10:16 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  5 11:20 spfileprod.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 21:54 spfileprod.ora_bkp03-10-25
[oracle@localhost dbs]$ rm spfileorcl.ora initorcl.ora
[oracle@localhost dbs]$ ls -ltr
total 20752
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-r-----. 1 oracle oinstall     3584 Oct  4 21:54 spfileprod.ora_bkp03-10-25
-rw-r--r--. 1 oracle oinstall     1156 Oct  4 22:18 initprod.ora
-rw-rw----. 1 oracle oinstall     1544 Oct  5 11:20 hc_prod.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  5 11:20 spfileprod.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  5 17:50 snapcf_prod.f
-rw-r-----. 1 oracle oinstall 10600448 Oct  7 13:07 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  7 13:13 hc_orcl.dat
[oracle@localhost dbs]$

TERMINAL 2

login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Tue Oct  7 10:15:21 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Oct 7 13:11:49 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show parameter spfile;

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
spfile                               string      /u01/app/oracle/product/19.0.0
                                                 /dbhome_1/dbs/spfileorcl.ora
SQL> SHUTDOWN IMMEDIATE
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initorcl.ora'
SQL> ^C

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Tue Oct 7 13:20:18 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup nomount;

startup failed: ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initorcl.ora'

starting Oracle instance without parameter file for retrieval of spfile
Oracle instance started

Total System Global Area    1073737800 bytes

Fixed Size                     8904776 bytes
Variable Size                276824064 bytes
Database Buffers             784334848 bytes
Redo Buffers                   3674112 bytes

RMAN> restore spfile from '/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1
2> 213880855_ng9jszlr_.bkp';

Starting restore at 07-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: restoring spfile from AUTOBACKUP /u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_07/o1_mf_s_1213880855_ng9jszlr_.bkp
channel ORA_DISK_1: SPFILE restore from AUTOBACKUP complete
Finished restore at 07-OCT-25

RMAN> shutdown immediate;

Oracle instance shut down

RMAN> startup

connected to target database (not started)
Oracle instance started
database mounted
database opened

Total System Global Area    1140849904 bytes

Fixed Size                     8895728 bytes
Variable Size                301989888 bytes
Database Buffers             822083584 bytes
Redo Buffers                   7880704 bytes

RMAN> exit


Recovery Manager complete.

SQL> show parameter spfile;
ORA-01034: ORACLE not available
Process ID: 0
Session ID: 0 Serial number: 0


SQL> !
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [orcl] ? orcl
\The Oracle base remains unchanged with value /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Oct 7 13:29:17 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show parameter spfile;

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
spfile                               string      /u01/app/oracle/product/19.0.0
                                                 /dbhome_1/dbs/spfileorcl.ora












