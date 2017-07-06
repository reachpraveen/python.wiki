```

Link:http://www.cyberciti.biz/faq/how-do-i-find-the-largest-filesdirectories-on-a-linuxunixbsd-filesystem/


Type the following command at the shell prompt to find out top 10 largest file/directories:
# du -a /var | sort -n -r | head -n 10

To produce grand total of the /home directory size.
 
[root@fedora home]# pwd
/home
[root@fedora home]# du -csh *
492K bazz
48K botol
44K hamirul
22M kambing
48K kayu


If you want more human readable output try:
$ cd /path/to/some/where
$ du -hsx * | sort -rh | head -10


The above command will only work of GNU/sort is installed. Other Unix like operating system should use the following version (see comments below):

 
for i in G M K; do du -ah | grep [0-9]$i | sort -nr -k 1; done | head -n 11
 
Sample outputs:

179M	.
84M	./uploads
57M	./images
51M	./images/faq
49M	./images/faq/2013
48M	./uploads/cms
37M	./videos/faq/2013/12
37M	./videos/faq/2013
37M	./videos/faq
37M	./videos
36M	./uploads/faq
Find the largest file in a directory and its subdirectories using the find command

Type the following GNU/find command:

## Warning: only works with GNU find ##
find /path/to/dir/ -printf '%s %p\n'| sort -nr | head -10
find . -printf '%s %p\n'| sort -nr | head -10
 
Sample outputs:

5700875 ./images/faq/2013/11/iftop-outputs.gif
5459671 ./videos/faq/2013/12/glances/glances.webm
5091119 ./videos/faq/2013/12/glances/glances.ogv
4706278 ./images/faq/2013/09/cyberciti.biz.linux.wallpapers_r0x1.tar.gz
3911341 ./videos/faq/2013/12/vim-exit/vim-exit.ogv
3640181 ./videos/faq/2013/12/python-subprocess/python-subprocess.webm
3571712 ./images/faq/2013/12/glances-demo-large.gif
3222684 ./videos/faq/2013/12/vim-exit/vim-exit.mp4
3198164 ./videos/faq/2013/12/python-subprocess/python-subprocess.ogv
3056537 ./images/faq/2013/08/debian-as-parent-distribution.png.bak
You can skip directories and only display files, type:

 
find /path/to/search/ -type f -printf '%s %p\n'| sort -nr | head -10
 
OR

 
find /path/to/search/ -type f -iname "*.mp4" -printf '%s %p\n'| sort -nr | head -10


--------------------

find command

/var/tmp/testing $ find . -type f -iname antlr-*
./WEB-INF/lib/antlr-3.1.3.jar

grep -irl 503 ./*

-----------------------

memory command

what is sudo dmidecode -t 17

--------------------------------------------------------
for i in $(find . -name *.log -mtime +14); do gzip -9v $i; done
----------------------------------------------------------


to get root access if disk is full with 100%

1. mv ~/.envfile to ~/.envfile-backup 
2. ssh to the host 
3. change an env variable to redirect the write location for your kerberos inittab from /tmp to /dev/shm (RAM): 
1. export KRB5CCNAME=FILE:/dev/shm/krb5cc_12345 (file:/dev/shm/krb5cc_12345) 
2. kinit 
3. kuu ecroot 
4. remove offending files from /var/tmp 
5. remove the file you created in /dev/shm 
6. restore your ~/.envfile
you may need to furnish full path to call kuu
	04:09


-----------------------------------

tail -n 100000 xyz.txt > xyz.txt1

========================================================

[greepat@pi04idrc04:Active] ~ # zgrep -E 'Aug 31.+10.169.13.20.+down' /var/log/ltm* | grep -E '8100|16040|16060|16120|16140|16160|16280|16320|16340|16400|16420|16440|16480|16540|16600|16640|16660|16680|16700|16740|16760|16780|16920|17000|17020|17180|17220|17600|16980'
/var/log/ltm.7.gz:Aug 31 03:15:36 notice mcpd[3396]: 01070638:5: Pool member 10.169.13.20:16320 monitor status down.
/var/log/ltm.7.gz:Aug 31 03:15:36 notice mcpd[3396]: 01070638:5: Pool member 10.169.13.20:16320 monitor status down.
/var/log/ltm.7.gz:Aug 31 03:15:37 notice mcpd[3396]: 01070638:5: Pool member 10.169.13.20:16640 monitor status down.

-----------------------------------------------

[greepat@pi04idrc04:Active] ~ #for i in 8100 16040 16060 16120 16140 16160 16280 16320 16340 16400 16420 16440 16480 16540 16600 16640 16660 16680 16700 16740 16760 16780 16920 17000 17020 17180 17220 17600 16980; do
zgrep -Eh "Sep.+10.169.13.20:$i.+up"  /var/log/ltm*| awk '{print $1,$2,$3,$9,$NF}'| sort;done
Sep 6 11:38:51 10.169.13.20:8100 up.
Sep 6 11:38:51 10.169.13.20:8100 up.
Sep 6 11:41:58 10.169.13.20:16040 up.
Sep 6 11:41:58 10.169.13.20:16040 up.


commands to check cpu information on Linux
Linux	By Silver Moon On Mar 16, 2014 7 Comments   Tweet
CPU hardware information

The cpu information includes details about the processor, like the architecture, vendor name, model, number of cores, speed of each core etc. There are quite a few commands on linux to get those details about the cpu hardware, and here is a brief about some of the commands.


 
1. /proc/cpuinfo

The /proc/cpuinfo file contains details about individual cpu cores. Output its contents with less or cat.

$ less /proc/cpuinfo
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 23
model name      : Intel(R) Core(TM)2 Quad CPU    Q8400  @ 2.66GHz
stepping        : 10
microcode       : 0xa07
cpu MHz         : 1998.000
cache size      : 2048 KB
physical id     : 0
siblings        : 4
core id         : 0
cpu cores       : 4
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 13
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx lm constant_tsc arch_perfmon pebs bts rep_good nopl aperfmperf pni dtes64 monitor ds_cpl vmx est tm2 ssse3 cx16 xtpr pdcm sse4_1 xsave lahf_lm dtherm tpr_shadow vnmi flexpriority
bogomips        : 5303.14
clflush size    : 64
cache_alignment : 64
address sizes   : 36 bits physical, 48 bits virtual
power management:
Every processor or core is listed separately the various details about speed, cache size and model name are included in the description.

To count the number of processing units use grep with wc

$ cat /proc/cpuinfo | grep processor | wc -l
4
The number of processors shown by /proc/cpuinfo might not be the actual number of cores on the processor. For example a processor with 2 cores and hyperthreading would be reported as a processor with 4 cores.
To get the actual number of cores, check the core id for unique values

$ cat /proc/cpuinfo | grep 'core id'
core id         : 0
core id         : 2
core id         : 1
core id         : 3
So there are 4 different core ids. This indicates that there are 4 actual cores.

2. lscpu

lscpu is a small and quick command that does not need any options. It would simply print the cpu hardware details in a user-friendly format.

$ lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                4
On-line CPU(s) list:   0-3
Thread(s) per core:    1
Core(s) per socket:    4
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 23
Stepping:              10
CPU MHz:               1998.000
BogoMIPS:              5303.14
Virtualization:        VT-x
L1d cache:             32K
L1i cache:             32K
L2 cache:              2048K
NUMA node0 CPU(s):     0-3

 
3. hardinfo

Hardinfo is a gtk based gui tool that generates reports about various hardware components. But it can also run from the command line only if there is no gui display available.

$ hardinfo | less
It would produce a large report about many hardware parts, by reading files from the /proc directory. The cpu information is towards the beginning of the report. The report can also be written to a text file.

Hardinfo also performs a few benchmark tests taking a few minutes before the report is displayed.

4. lshw

The lshw command can display limited information about the cpu. lshw by default shows information about various hardware parts, and the '-class' option can be used to pickup information about a specific hardware part.

$ sudo lshw -class processor
  *-cpu                   
       description: CPU
       product: Intel(R) Core(TM)2 Quad CPU    Q8400  @ 2.66GHz
       vendor: Intel Corp.
       physical id: 0
       bus info: cpu@0
       version: Intel(R) Core(TM)2 Quad CPU    Q8400  @ 2.66GHz
       slot: LGA 775
       size: 1998MHz
       capacity: 4GHz
       width: 64 bits
       clock: 333MHz
       capabilities: fpu fpu_exception wp vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx x86-64 constant_tsc arch_perfmon pebs bts rep_good nopl aperfmperf pni dtes64 monitor ds_cpl vmx est tm2 ssse3 cx16 xtpr pdcm sse4_1 xsave lahf_lm dtherm tpr_shadow vnmi flexpriority cpufreq
The vendor, model and speed of the processor are being shown correctly. However it is not possible to deduce the number of cores on the processor from the above output.

5. nproc

The nproc command just prints out the number of processing units available. Note that the number of processing units might not always be the same as number of cores.

$ nproc
4
6. dmidecode

The dmidecode command displays some information about the cpu, which includes the socket type, vendor name and various flags.

$ sudo dmidecode -t 4

SCRIPT
====================

export GREP_COLOR='1;32'

./VIRT.sh |  grep --color -i 'cluster\|ip


------------------------------------

model script

thirumak@vmias71377: /tmp $ cat >> VIRT.sh
## START
#!/bin/bash

File=$(<virtuals.txt)
IFS=$'\n'
for i in $File
do
    /ms/dist/laf/PROJ/lb/prod/bin/ltm_virtual get $i

    done
## END


COMMANDS
========

Link:http://www.cyberciti.biz/faq/how-do-i-find-the-largest-filesdirectories-on-a-linuxunixbsd-filesystem/


Type the following command at the shell prompt to find out top 10 largest file/directories:
# du -a /var | sort -n -r | head -n 10

To produce grand total of the /home directory size.
 
[root@fedora home]# pwd
/home
[root@fedora home]# du -csh *
492K bazz
48K botol
44K hamirul
22M kambing
48K kayu


If you want more human readable output try:
$ cd /path/to/some/where
$ du -hsx * | sort -rh | head -10


The above command will only work of GNU/sort is installed. Other Unix like operating system should use the following version (see comments below):

 
for i in G M K; do du -ah | grep [0-9]$i | sort -nr -k 1; done | head -n 11
 
Sample outputs:

179M	.
84M	./uploads
57M	./images
51M	./images/faq
49M	./images/faq/2013
48M	./uploads/cms
37M	./videos/faq/2013/12
37M	./videos/faq/2013
37M	./videos/faq
37M	./videos
36M	./uploads/faq
Find the largest file in a directory and its subdirectories using the find command

Type the following GNU/find command:

## Warning: only works with GNU find ##
find /path/to/dir/ -printf '%s %p\n'| sort -nr | head -10
find . -printf '%s %p\n'| sort -nr | head -10
 
Sample outputs:

5700875 ./images/faq/2013/11/iftop-outputs.gif
5459671 ./videos/faq/2013/12/glances/glances.webm
5091119 ./videos/faq/2013/12/glances/glances.ogv
4706278 ./images/faq/2013/09/cyberciti.biz.linux.wallpapers_r0x1.tar.gz
3911341 ./videos/faq/2013/12/vim-exit/vim-exit.ogv
3640181 ./videos/faq/2013/12/python-subprocess/python-subprocess.webm
3571712 ./images/faq/2013/12/glances-demo-large.gif
3222684 ./videos/faq/2013/12/vim-exit/vim-exit.mp4
3198164 ./videos/faq/2013/12/python-subprocess/python-subprocess.ogv
3056537 ./images/faq/2013/08/debian-as-parent-distribution.png.bak
You can skip directories and only display files, type:

 
find /path/to/search/ -type f -printf '%s %p\n'| sort -nr | head -10
 
OR

 
find /path/to/search/ -type f -iname "*.mp4" -printf '%s %p\n'| sort -nr | head -10


--------------------

find command

/var/tmp/testing $ find . -type f -iname antlr-*
./WEB-INF/lib/antlr-3.1.3.jar

grep -irl 503 ./*

-----------------------

memory command

what is sudo dmidecode -t 17

--------------------------------------------------------
for i in $(find . -name *.log -mtime +14); do gzip -9v $i; done
----------------------------------------------------------


to get root access if disk is full with 100%

1. mv ~/.envfile to ~/.envfile-backup 
2. ssh to the host 
3. change an env variable to redirect the write location for your kerberos inittab from /tmp to /dev/shm (RAM): 
1. export KRB5CCNAME=FILE:/dev/shm/krb5cc_12345 (file:/dev/shm/krb5cc_12345) 
2. kinit 
3. kuu ecroot 
4. remove offending files from /var/tmp 
5. remove the file you created in /dev/shm 
6. restore your ~/.envfile
you may need to furnish full path to call kuu
	04:09


-----------------------------------

tail -n 100000 xyz.txt > xyz.txt1

========================================================

[greepat@pi04idrc04:Active] ~ # zgrep -E 'Aug 31.+10.169.13.20.+down' /var/log/ltm* | grep -E '8100|16040|16060|16120|16140|16160|16280|16320|16340|16400|16420|16440|16480|16540|16600|16640|16660|16680|16700|16740|16760|16780|16920|17000|17020|17180|17220|17600|16980'
/var/log/ltm.7.gz:Aug 31 03:15:36 notice mcpd[3396]: 01070638:5: Pool member 10.169.13.20:16320 monitor status down.
/var/log/ltm.7.gz:Aug 31 03:15:36 notice mcpd[3396]: 01070638:5: Pool member 10.169.13.20:16320 monitor status down.
/var/log/ltm.7.gz:Aug 31 03:15:37 notice mcpd[3396]: 01070638:5: Pool member 10.169.13.20:16640 monitor status down.

-----------------------------------------------

[greepat@pi04idrc04:Active] ~ #for i in 8100 16040 16060 16120 16140 16160 16280 16320 16340 16400 16420 16440 16480 16540 16600 16640 16660 16680 16700 16740 16760 16780 16920 17000 17020 17180 17220 17600 16980; do
zgrep -Eh "Sep.+10.169.13.20:$i.+up"  /var/log/ltm*| awk '{print $1,$2,$3,$9,$NF}'| sort;done
Sep 6 11:38:51 10.169.13.20:8100 up.
Sep 6 11:38:51 10.169.13.20:8100 up.
Sep 6 11:41:58 10.169.13.20:16040 up.
Sep 6 11:41:58 10.169.13.20:16040 up.


===============================================================================================================



cd /appls; du -k -S |sort -r -n|grep applogs| more 



--------------------------------------------

What is shared memory

ipcs

To look at shared memory on a Linux system, you can try the ipcs command. This command is available on both Linux and Solaris systems, but your options will vary.

$ ipcs -m

------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch     status
0x00000000 2818049    root      644        52         2
0x00000000 2850820    root      644        16384      2
0x00000000 2883589    root      644        268        2
With the -a option (the default), you'll see some additional information, though the system in this example shows that there are no semaphore arrays and message queuesin use.

$ ipcs -a

--------------------------------------------------

Commands for Memory check:


*
free -m


8
top
top -m
top -c

*
vmstat 10
procs -----------memory---------- ---swap-- -----io---- --system-- ----cpu----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in    cs us sy id wa
 4  0    208  29376   8740 451324    0    0   530    19 1075   467 36 15 47  2
 1  0    208  35656   7500 391160    0    0     0     3 1156  2871 45 16 38  0
... 
You're after zeroes in the si and so columns. If there's any movement then the system is swapping so escalate immediately.

*
/proc/meminfo Statistics of note to look at include:
Swapcached


 ps aux|egrep  syslog-ng.+flume|grep -v $LOGNAME should give you a uniq list of processes for flume

--------------------------------------------------------------------

DISK Space

iNode ? ------ df -i

find /path/to/dir/ -printf '%s %p\n'| sort -nr | head -10
find . -printf '%s %p\n'| sort -nr | head -10

find /path/to/search/ -type f -iname "*.mp4" -printf '%s %p\n'| sort -nr | head -10

for i in $(find . -name *.log -mtime +14); do gzip -9v $i; done

unix command : strace

----------------------------------------------------------------

chown -R username:groupname foldername 

below are examples
chown -R thirumak:cc7577 agsa
-rw-r--r-- 1 thirumak cc7577   48 Feb  8 03:58 agsa
drwxr-xr-x 2 thirumak cc7577 4096 Feb  8 04:05 bin

----------------------------------------------

PAGE OF http://wiki-na.ms.com/Main/UserDumaresq/WebHome#HTTP_error_codes

-----------------------------------


Common Skills
http://wiki.ms.com/HST/WebFarms
https://www.ibm.com/support/knowledgecenter/en/SSZJPZ_11.3.0/com.ibm.swg.im.iis.found.admin.common.doc/topics/c_wsadmin_shutting_down_services.html

https://technet.microsoft.com/en-us/library/cc756339(v=ws.10).aspx


WINDOWS:
https://www.iis.net/learn/get-started/getting-started-with-iis/getting-started-with-appcmdexe

-----------------------------------------
to check heap size

ulimit -M
jmap

==================================================================


Silent installation procedure :

Installc.exe –silent –acceptlicense

To merge 3 zip files keep the same file name for all

To create response file : eclipse\IBMIM.exe –skipInstall “e:\tmp” –record “e:\tmp\myresponsefile.xml”

To install using own response file:
Eclipse\tools>imcl.exe –acceptLicense –input e:\temp\myresponsefile.xml –log e:\tmp\wassilent.xml


===================================================================

troubleshooting notes:

PRB00285129
Apache process binds with SM's LLAWP process, LLAWP process was not releasing apache process somehow so port was not getting free and apache instance went broken state. L2 killed the process and started to fix the issue.






```