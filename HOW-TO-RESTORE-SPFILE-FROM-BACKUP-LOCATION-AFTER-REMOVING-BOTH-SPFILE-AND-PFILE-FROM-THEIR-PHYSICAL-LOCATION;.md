HOW TO RESTORE SPFILE FROM BACKUP LOCATION AFTER REMOVING BOTH SPFILE AND PFILE FROM THEIR PHYSICAL LOCATION;

SQL> show user  
USER is "SYS"
SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileprod.ora
SQL> shutdown immediate;
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> create pfile from spfile;

File created.

[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs/
[oracle@localhost dbs]$ ll
total 10396
-rw-r--r--. 1 oracle oinstall     1226 Aug 10 20:03 19cdba.sql
-rw-rw----. 1 oracle oinstall     1544 Aug 15 12:24 hc_ORCL.dat
-rw-rw----. 1 oracle oinstall     1544 Sep 16 01:11 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall      890 Aug 10 19:32 initORCL.ora
-rw-r--r--. 1 oracle oinstall     1094 Aug  3 22:58 initprod.ora_bkp
-rw-r-----. 1 oracle oinstall        0 Sep 16 01:11 lkinstprod
-rw-r-----. 1 oracle oinstall       24 Aug 10 20:03 lkORCL
-rw-r-----. 1 oracle oinstall       24 Jul 22 21:29 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Jul 22 21:32 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Sep 16 01:07 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Aug 15 12:24 spfileORCL.ora
-rw-r-----. 1 oracle oinstall     3584 Sep 15 20:54 spfileprod.ora
[oracle@localhost dbs]$ ll
total 10400
-rw-r--r--. 1 oracle oinstall     1226 Aug 10 20:03 19cdba.sql
-rw-rw----. 1 oracle oinstall     1544 Aug 15 12:24 hc_ORCL.dat
-rw-rw----. 1 oracle oinstall     1544 Sep 16 01:11 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall      890 Aug 10 19:32 initORCL.ora
-rw-r--r--. 1 oracle oinstall     1117 Sep 16 01:14 initprod.ora
-rw-r--r--. 1 oracle oinstall     1094 Aug  3 22:58 initprod.ora_bkp
-rw-r-----. 1 oracle oinstall       24 Aug 10 20:03 lkORCL
-rw-r-----. 1 oracle oinstall       24 Jul 22 21:29 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Jul 22 21:32 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Sep 16 01:07 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Aug 15 12:24 spfileORCL.ora
-rw-r-----. 1 oracle oinstall     3584 Sep 15 20:54 spfileprod.ora
[oracle@localhost dbs]$ rm spfileprod.ora initprod.ora
[oracle@localhost dbs]$ ls -rtl
total 10392
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Jul 22 21:29 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Jul 22 21:32 orapwprod
-rw-r--r--. 1 oracle oinstall     1094 Aug  3 22:58 initprod.ora_bkp
-rw-r--r--. 1 oracle oinstall      890 Aug 10 19:32 initORCL.ora
-rw-r--r--. 1 oracle oinstall     1226 Aug 10 20:03 19cdba.sql
-rw-r-----. 1 oracle oinstall       24 Aug 10 20:03 lkORCL
-rw-rw----. 1 oracle oinstall     1544 Aug 15 12:24 hc_ORCL.dat
-rw-r-----. 1 oracle oinstall     3584 Aug 15 12:24 spfileORCL.ora
-rw-r-----. 1 oracle oinstall 10600448 Sep 16 01:07 snapcf_prod.f
-rw-rw----. 1 oracle oinstall     1544 Sep 16 01:11 hc_prod.dat
[oracle@localhost dbs]$ ls -ltr
total 10396
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Jul 22 21:29 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Jul 22 21:32 orapwprod
-rw-r--r--. 1 oracle oinstall     1094 Aug  3 22:58 initprod.ora_bkp
-rw-r--r--. 1 oracle oinstall      890 Aug 10 19:32 initORCL.ora
-rw-r--r--. 1 oracle oinstall     1226 Aug 10 20:03 19cdba.sql
-rw-r-----. 1 oracle oinstall       24 Aug 10 20:03 lkORCL
-rw-rw----. 1 oracle oinstall     1544 Aug 15 12:24 hc_ORCL.dat
-rw-r-----. 1 oracle oinstall     3584 Aug 15 12:24 spfileORCL.ora
-rw-r-----. 1 oracle oinstall 10600448 Sep 16 01:07 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Sep 16 01:19 spfileprod.ora
-rw-rw----. 1 oracle oinstall     1544 Sep 16 01:20 hc_prod.dat
-rw-r-----. 1 oracle oinstall        0 Sep 16 01:20 lkinstprod
[oracle@localhost dbs]$ 



SQL> startup
ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora'
SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Tue Sep 16 01:16:28 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup nomount

startup failed: ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora'

starting Oracle instance without parameter file for retrieval of spfile
Oracle instance started

Total System Global Area    1073737800 bytes

Fixed Size                     8904776 bytes
Variable Size                276824064 bytes
Database Buffers             784334848 bytes
Redo Buffers                   3674112 bytes

RMAN> restore spfile from '/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_16/o1_mf_s_1211936820_ndjtpwg3_.bkp';

Starting restore at 16-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: restoring spfile from AUTOBACKUP /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_16/o1_mf_s_1211936820_ndjtpwg3_.bkp
channel ORA_DISK_1: SPFILE restore from AUTOBACKUP complete
Finished restore at 16-SEP-25

RMAN> shutdown immediate

Oracle instance shut down

RMAN> startup

connected to target database (not started)
Oracle instance started
database mounted
database opened

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                905969664 bytes
Database Buffers             620756992 bytes
Redo Buffers                   7876608 bytes

RMAN> 
