Script started on Wed, Jun 04, 2014 11:11:13 AM
[?1034h]0;/cygdrive/c/Documents and Settings/e706936/Desktop/Data_Shift_Anomaly

[32me706936@FL51LT8FNT5S1 [33m/cygdrive/c/Documents and Settings/e706936/Desktop/Data_Shift_Anomaly[0m

$ date
Wed, Jun 04, 2014 11:11:16 AM
]0;/cygdrive/c/Documents and Settings/e706936/Desktop/Data_Shift_Anomaly

[32me706936@FL51LT8FNT5S1 [33m/cygdrive/c/Documents and Settings/e706936/Desktop/Data_Shift_Anomaly[0m

$ time python e.py -v datashift.ddp 2013-11-03_15.txt 2013-11-03_16.txt
# start time: 2014-06-04 11:12:04.396221
# Generating script file: datashift.ddp
# Using to   DDP logical address 0xF0
# Using from DDP logical address 0x80
# Input file #1 csvfilename: 2013-11-03_15.txt  skipping from/to line 114006
# Input file #2 csvfilename: 2013-11-03_16.txt  skipping from/to line 122925
# Start of reading input files
# Reading csv file: 2013-11-03_15.txt
# csv header line: ['Hour', 'Min', 'Sec', 'Type', 'State', 'Error', 'From', 'To', 'PCS', 'Dest_Key', 'Tran_ID', 'Status', 'Addr', 'Data_Len', 'Hdr_CRC', 'Header', 'Data']
# Reading csv file: 2013-11-03_16.txt
# csv header line: ['Hour', 'Min', 'Sec', 'Type', 'State', 'Error', 'From', 'To', 'PCS', 'Dest_Key', 'Tran_ID', 'Status', 'Addr', 'Data_Len', 'Hdr_CRC', 'Header', 'Data']
# End of reading input files
# Total count logfile lines: 384571
# Total count DDP SpW lines: 31594  percent DDP SpW lines: 8.22 of total lines
# Total count to DDP SpW lines: 24326  percent to DDP SpW lines: 77.00 of total DDP lines
# Total count to write command DDP SpW lines: 24174  percent to write command DDP SpW lines: 99.38 of total DDP to lines
# Total count to write reply DDP SpW lines: 152  percent to write reply DDP SpW lines: 0.62 of total DDP to lines
# Total count from DDP SpW lines: 7268  percent from DDP SpW lines: 23.00 of total DDP lines
# Total count memory dump sequences: 22  total starts: 22  total ends: 22
# Total count TOD_PULSE lines checked for 5Hz +/- 1ms: 36000
# End time: 2014-06-04 11:12:09.933774

real	0m6.695s
user	0m4.773s
sys	0m0.608s
]0;/cygdrive/c/Documents and Settings/e706936/Desktop/Data_Shift_Anomaly

[32me706936@FL51LT8FNT5S1 [33m/cygdrive/c/Documents and Settings/e706936/Desktop/Data_Shift_Anomaly[0m

$ ls -al
total 195196
drwx------+ 1 Administrators ????????           0 Jun  4 11:12 .
drwx------+ 1 e706936        ????????           0 May 30 16:45 ..
-rw-------+ 1 e706936        mkgroup-l-d   282624 Jun  1 14:38 .2013-11-03_15.txt.swp
-rw-------+ 1 e706936        mkgroup-l-d    65536 Jun  3 20:30 .e.py.swp
-rwx------+ 1 Administrators ????????         165 May 30 14:20 ~$2013-11-03 15.xlsx
-rwx------+ 1 Administrators ????????         165 May 30 14:17 ~$Data Shift Anomaly Investigation Rev -.pptx
-rwx------+ 1 Administrators ????????         165 May 30 16:30 ~$Scripts Commands and Examples.xlsx
-rwx------+ 1 Administrators ????????    38822870 May 30 13:49 2013-11-03 15.xlsx
-rwx------+ 1 Administrators ????????    38688153 May 30 13:50 2013-11-03 16.xlsx
-rwx------+ 1 Administrators ????????    54301733 Feb 18 15:21 2013-11-03_15.txt
-rwx------+ 1 Administrators ????????    54095275 Feb 18 15:21 2013-11-03_16.txt
-rwx------+ 1 Administrators ????????      229371 May  8 09:25 Data Shift Anomaly Investigation Rev -.pptx
-rw-r--r--+ 1 e706936        mkgroup-l-d 12297755 Jun  4 11:12 datashift.ddp
-rwx------+ 1 Administrators ????????       24121 Jun  3 20:30 e.py
-rwx------+ 1 Administrators ????????      871525 May 30 16:30 ECSS-E-ST-50-52C(5February2010).pdf
-rwx------+ 1 Administrators ????????          80 May 31 15:14 junk
-rw-r--r--+ 1 e706936        mkgroup-l-d      232 Jun  4 11:11 of
-rwx------+ 1 Administrators ????????       52500 May 30 16:30 Scripts Commands and Examples.xlsx
-rwx------+ 1 Administrators ????????        8192 May 30 14:24 Thumbs.db
-rw-r--r--+ 1 e706936        mkgroup-l-d        0 Jun  4 11:11 typescript
]0;/cygdrive/c/Documents and Settings/e706936/Desktop/Data_Shift_Anomaly

[32me706936@FL51LT8FNT5S1 [33m/cygdrive/c/Documents and Settings/e706936/Desktop/Data_Shift_Anomaly[0m

$ exit
exit

Script done on Wed, Jun 04, 2014 11:12:14 AM