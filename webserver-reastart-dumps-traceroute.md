```
Example where trace route is slow
traceroute to 10.196.211.68 (10.196.211.68), 30 hops max, 60 byte packets
 
1  10.100.3.11 (10.100.3.11)  2.251 ms  2.235 ms  2.225 ms
 2  10.100.1.85 (10.100.1.85)  2.213 ms 10.100.1.93 (10.100.1.93)   2.203 ms 10.100.1.85 (10.100.1.85)  2.191 ms
 3  10.100.0.58 (10.100.0.58)  2.180 ms 10.100.0.54 (10.100.0.54)  2.172 ms   2.163 ms
 4  10.100.0.214 (10.100.0.214)  2.155 ms 10.100.0.222 (10.100.0.222)  2.146 ms  2.136 ms
 5  10.100.4.53  (10.100.4.53)  2.126 ms 10.100.4.57 (10.100.4.57)  2.119 ms 10.100.4.77 (10.100.4.77)  2.107 ms
 6  10.100.5.2 (10.100.5.2)   2.099 ms 10.100.4.238 (10.100.4.238)  3.953 ms 10.100.4.254 (10.100.4.254)  3.939 ms
 7  10.195.1.249 (10.195.1.249)  2.131  ms  2.108 ms 10.196.1.206 (10.196.1.206)  2.100 ms

---------------------------------------
TO CHECK WEBPROXY : curl -s -v -x proxy-app.gslb.ms.com:8080 http://--.com 2>&1 |grep 'Your web proxy is'
-----------------------------------------------------
Xyz(ad22) get group list |grep -i edge |grep -i matrix|grep -i login|grep -i prod | grep -i -v preprod
------------------------------------------------------------
To see the status of the files, according to splunk:
$ curl -k -u admin:changeme https://dd894c3n12:10000/services/admin/inputstatus/TailingProcessor:FileStatus | grep -C2 -E  'parent.+/v/region/na/appl/mswm/3dasgsplunk/data/3dasgsplunk_dev/'
----------------------------------------------------------------------
$servinfo hq208c1n12 | grep -iE 'prodperim|status'
-------------------------------------------------------
sed -n '/Jun 17 13:39:54/ , /Jun 18 10:50:28/p' <log file name>
---------------------------------------
last -x reboot
---------------------------------------------------

Thread Dump

Thread dumps can be particularly useful for:
•	Detecting deadlocks.
•	Debugging a hung application.
•	Quick inspection of the running application.

Jps -> to list running java process
jstack -l <pid>
https://www.youtube.com/watch?v=MzfrSZ7LiL8
google search word :  IBM Thread and Monitor Dump Analyzer for Java
https://www.ibm.com/developerworks/community/groups/service/html/communityview?communityUuid=2245aa39-fa5c-4475-b891- 14c205f7333c

Heapdump -    jmap -dump:format=b,file=/var/tmp/heapdump.hprof PID
                Take 3 Threaddumps in 3 minute intervals – 
ps -ef| grep "PROID"| grep "port"  -- Gives you the PID 
jstack PID > /var/tmp/threaddump.log
==========================================================================
iisreset /stop

In the same command prompt window type browse to c:\windows\system32\inetsrv\ type appcmd list apppool and press enter.  This utility displays all IIS application pool processes (W3WP.EXE) currently being run on the host.
 iisreset /start

IIS6
 iisreset /stop
In the same command prompt window type iisapp and press enter. This utility displays all IIS application pool processes  (W3WP.EXE) currently being run on the host.
iisreset /start 

-----
Step 2: Recycle the application pool
From Command Prompt on a Windows 2003 box
Take the RDP session of the host.
Open command prompt and run iisapp command. This shows you a list of running application pool processes and their process  ids. Note the PID of the pool you want to recycle.
Run iisapp /p (pid) /r where (pid) is the process id of the affected pool process and that will recycle the application  pool.
Run iisapp again (several times if necessary), checking for the same pool name to appear with a different PID, and that the  instance with the old PID is gone. If the old PID does not exit within 5 minutes, kill the process.
NOTE: If you rerun the iisapp command you may see two instances of the recycled application pool under different pids as  all the connections are handed off gracefully with time.

From Command Prompt for IIS 7
To start an application pool, use the following syntax:
Appcmd list apppool
appcmd start apppool /apppool.name: string (appcmd start apppool / ‘<app pool name>’)
The variable string is the name of the application pool that you want to start. For example, to start an application pool  named Marketing, type the following at the command prompt, and then press ENTER:
appcmd start apppool /apppool.name: Marketing
To stop an application pool, use the following syntax:
appcmd stop apppool /apppool.name: string
---------------------------------------------------------------------
Restarting Apache
apachectl -k stop
apachectl -k graceful
apachectl -k restart
apachectl -k graceful-stop
---------------------------------------------------------

Starting and Stopping the Tomcat Server
On Linux: /opt/Oracle/Middleware/opdq/server/tomcat/bin
On Windows: c:\Oracle\Middleware\opdq\server\tomcat\bin
On Linux: ./startup.sh
On Windows: % startup.bat
On Linux: ./shutdown.sh
On Windows: % shutdown.bat

------------------------------------------------------------------
backup script
#!/bin/bash
# Create archive filename.
#day=date
#archive_file="backup_$day.tgz"
# Backup the files using tar.
tar czf /v/global/user/t/th/thirumak/backup/backup_$(date +%F).tgz /v/global/user/t/th/thirumak/TASK3990922
echo "Backup finished"

---------------------------------------------------------------------






```