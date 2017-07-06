```
1. How to check the health of the environment ?
[a]. JVMs Health
Navigate to "Servers" section in admin console and click on "Deployment Environments" to see if all the components are up (full Green:-)).
Alternatively go to "WebSphere Application Servers" and check if all 20 JVMs are up. (12 App cluster JVMs, 4 Messagining and 4 Support).
Alternatively you can check if all 3 clusters are up and running by clicking "WebSphere application server clusters" link
[b]. Web Servers Health
Navigate to "Servers" section in admin console and click on "Web servers" under "Server Types" to make sure all 8 web servers are running.
2. How to restart the environment ?
DMgr & Nodeagent Restart
For entire environment restart, please follow below steps to start Dmgr & Nodeagent with “krun –java” command , this is essential for Kerberos initialization.
1. Navigate to "Servers" section in Admin Console and click on "Deployment Environments" and issue stop
2. Stop the Nodeagent & DMgr from Admin console or command line
3. Start DMgr through command krun -java ./startManager.sh from waytopath  
4. Start Nodeagent through command krun -java ./startNode.sh from waytopath
5. Navigate to "Servers" section in Admin Console and click on "Deployment Environments" and issue start
Deployment Environments (DE) Restart
you can navigate to "Servers" section in Admin Console and click on "Deployment Environments" and issue stop/start.
Alternatively, you can stop App cluster/JVMs, Support cluster/JVMs, Messaging cluster/JVMs in this order and start them in the reverse order i.e. Messaging, Support & App Cluster/JVMs.
App JVMs Restart
You can restart entire app cluster and all 12 JVMs when the app dev is OK for outage or if we are in maintenance window for restarts.
Recommended Approach Please Stop and then Start one JVM from each node i.e. 4 JVMs from 4 different nodes. Repeat the same for the next set of 4 app JVMs one from each node. This is to avoid outage to the application.
Please note that stopping both the app JVMs in a node would cause an application outage based on the topology architecture implemented, even though all other 6 app JVMs are up from the app cluster. F5 monitoring and fix to avoid this situation is planned
3. How to access the host?
These are Linux servers hosted in ISG environment. Use "putty" to access them using "xyz" id
sudo -s -H -u xyz --> would work for most of us to be able to access the WebSphere install directories
4. Where can I find the WebSphere and Apache installations / Logs?
On BPM Hosts
WebSphere install dir --> /opt/IBM/BPM/WebSphere
Apache install dir --> /opt/IBM/BPM/Apache
WebSphere JVM logs dir (Sample) --> /opt/IBM/BPM/WebSphere/AppServer/profiles/xyz/logs
Apache WebServer logs dir (Sample) --> /opt/IBM/BPM/Apache/servers/bwf/logs
On WBM Hosts
WebSphere install dir --> /opt/IBM/WBM/WebSphere
Apache install dir --> /opt/IBM/WBM/Apache
6. How to find the PIDs of JVMs & Webservers ?
ps -ef | grep "" OR ----> JVM pid
ps -ef | grep java ----> Java process pid
ps -ef | grep httpsd ----> Web server PIDs
8. Common or frequent requests from xyz
Incident requests to restart the environment. Refer to #2
Incident requests for Web server restarts. Refer to #5
Request to kill processes. Refer to #6
Change requests for updating configs from admin console
Change requests for application deployment

3.4 PLUGIN INSTALLATION
1.	Download the WebSphere 7.0 Plugin Module for Apache Webserver. File name: xyzL.tar.gz
o	/v/global/user/u/ud/uddvij/Apache_WebserverPlugin_WAS7
2.	Unzip the tar file and put them into a folder which you have full access & the folder available.
o	tar -zxvf xyzL.tar.gz -C /var/BPM/Plugins
3.	Once extracted go to
o	cd /var/BPM/Plugins/
4.	Create an empty file in the /opt/IBM/BPM751/Apache/servers/bwf/conf & as well on /opt/IBM/BPM/Apache/servers/bwfpeweb/conf
o	echo > wasplugin.conf
o	or Directly
o	$ echo > /opt/IBM/BPM/Apache/servers/bwf/conf/wasplugin.conf
o	$ echo > /opt/IBM/BPM/Apache/servers/bwfu/conf/wasplugin.conf
5.	Create two folders under /opt/IBM/BPM/WebSphere
o	Plugins(This is for bwf)
o	PluginsWeb(This is for bwfpb)
o	mkdir Plugins PluginsWeb
6.	Copy the websservice07-responsefile.txt.(Provided by xtz team)(corresponding name of the name for the corresponding servers) under this folder /var/BPM/Plugins/plugin
o	(You can find the default responsefile.txt @ /var/BPM/Plugins/plugin)
7.	Next set the java home varaiable
8.	set JAVA_HOME=/opt/IBM/BPM/WebSphere/AppServer/java
             export JAVA_HOME
9.	Run the install command on the respective hosts.
10.	./install -options "websservice07-responsefile.txt" –silent
11.	            ./install -options "xyz-responsefile.txt" –silent
           ./install -options "pqy-responsefile.txt" –silent
o	Note: This text file is for specific machine host.
12.	Next go to verify /opt/IBM/BPM751/Apache/servers/bwfb & /opt/IBM/BPM751/Apache/servers/bwfe (make sure u run on bwfb first and then bwfe the above install cmds)
13.	Edit the file vi wasplugin.conf on both bwfb & bwfe. (Make sure the wasplugin.conf file & make sure its 32bit.)
14.	Change
15.	            LoadModule was_ap22_module             To 
            LoadModule was_ap22_module 
16.	Next include this wasplugin.conf file reference in the httpsd.conf file on both bwfe & bwfb folders.
o	vi httpsd.conf
o	For all the http +siteminder web server installation, please also update the httpsd.conf file
o	               In the file there is a session call:
o	               ### access_control ###
o	                   Location/
o	                   LimitExcept GET POST
o	                   Order allow,deny
o	                   Deny from all
o	                   /LimitExcept
o	                   /Location
o	     Please add PUT and DELETE to the LimitExcept
o	                   Location /
o	                   LimitExcept GET POST PUT DELETE
o	                  Order allow,deny
o	                  Deny from all
o	                  /LimitExcept
o	                  /Location
                  
17.	Also add this below line to the end of the httpsd.conf file.
o	Include conf/wasplugin.conf
18.	Next perform stop and start commands and test the url.
o	module load webinfra/kuula/3.6
19.	Go to cd /opt/IBM/BPM751/WebSphere/Plugins/config/bwfe03
o	/opt/IBM/BPM751/WebSphere/PluginsWeb/config/bwfb03
o	we should see plugin key files there.
20.	Go to
o	/opt/IBM/BPM/WebSphere/PluginsWeb/logs/bwfb03&
o	/opt/IBM/BPM/WebSphere/Plugins/logs/bwfe03
o	browse through http_plugin.log.
21.	COMPLETED & CONFIGURED on UNIX.
3.5 ADMIN CONSOLE CONFIGURATION
This Plugin Configuration can be done mannually using admin console or just run the script that generated at waytopath.sh
1.	Now we have to generate and propagate the PLUGIN from the admin console.
2.	Login to PE Admin Console 
3.	Add the Apache webserver as new.
4.	Select New Server and choose web server, click Next
5.	Enter Server Name: xyz
6.	And select Apache Web Server
7.	Click Next
8.	Enter port number pqr
9.	Plugin location: way to path
10.	Click Next
11.	Click Finish
12.	Save Change
13.	Select New Server and choose web server, click Next
14.	Enter Server Name=bwfpeservice03 (add respectively)
15.	And select web server type Apache Web Server
16.	Click Next
17.	Click Next
18.	Enter Port 10443
19.	Enter location : /opt/IBM/BPM751/WebSphere/Plugins
20.	Click Next
21.	Click finish
22.	Click Save change
23.	Click on Web Server bwfpeweb01
24.	Click on Plug-in Properties
25.	Click on Custom Properties to add the following property:
26.	KeyringLocation =waytopath.kdb
27.	StashfileLocation=
Waytopath.sth
1.	Repeat the same steps for bwfe01, Please use the following parameters:
2.	KeyringLocation = /opt/IBM/BPM/WebSphere/Plugins/config/bwfe03/bwfs.kdb
3.	StashfileLocation= /opt/IBM/BPM/WebSphere/Plugins/config/bwfe03/bws.sth
4.	Make sure now the Webservers should be showing GREEN like .
5.	Update all app servers to disable admin port(http & https)
6.	Update all app servers to disable SIP container port(security & non-secuirty)
7.	Click on each and remove the checkbox for Enabled.
8.	Update all app servers to update http port & https port hostname from * to 127.0.0.1
127.0.0.1 is the loopback Internet protocol (IP) address also referred to as the “localhost.” The address is used to establish an IP connection to the same machine or computer being used by the end-user.
1.	Make sure all the apps which contain web modules to include the webservers (mapping of the webserver to the apps)
2.	Now select the webserver and click on Generate Plug-in and then click on Propagate Plug-in.

```