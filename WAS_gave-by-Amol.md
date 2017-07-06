```
http://www.slideshare.net/gummadi1/websphere-interview-questions#

Escalations from l2
Server builds, IMs, CMs, Outage Management, Aloha Call, Fix packs, SiteMinder, Plugin-file update

•what is session management ?
The HTTP session manager provides session replication capabilities for an associated application.
The session manager works with the Web container to create and manage the life cycles of HTTP sessions that are associated with the application.
Servers > Server Types > WebSphere application servers > server_name > Session management


•Session Affinity ?
It is use to indicate that within a cluster of servers, requests from the same client always get routed back to the same server.
Session affinity overrides the load-balancing algorithm by directing all requests in a session to a specific application server. 


•Session Persistence ?
We use persistence to permanently store data from an HTTP session object to enable failover and load balancing across a cluster of WebSphere Application Servers.
Two ways -
Database persistence - security
JVM in-memory session management for performance.
Example - shopping cart ; Banking site


•what is deadlock ?
A situation wherein two or more processes are unable to proceed because each is waiting for one of the others to do something.


•Challenges during WAS installation ?
Before installing WAS, first we check the system requirements, pre-requisite from eng Docs, if All the requirements are fulfiled, we edit the response file as per requirements & run install.sh command with responsefile path.
<was-setup>./install.sh -options <absolute path of response file> -silent\
If installation fails, check logs in /tmp/logs.txt
convertScriptCompatibility.sh - The convertScriptCompatibility command is used by administrators to convert their configurations from a mode that supports backward compatibility of WebSphere Application Server Version 5.x administration scripts to a mode that is fully in the Version 6.0.x configuration model.
Migration wizard :-
WASPreUpgrade command - The WASPreUpgrade command is a migration tool that saves the configuration and applications of a previous version or release to a Version 6.0.x application server node.
WASPostUpgrade command - The WASPostUpgrade tool retrieves the saved configuration that was created by the WASPreUpgrade tool from the backupDirectory that you specified. The WASPostUpgrade script reads the configuration from this directory to migrate to WebSphere Application Server Version 6.0.x. The tool adds all migrated applications into the app_server_root/installedApps directory for the WebSphere Application Server Version 6.0.x installation.


•Backups -
backupConfig.sh backup_file [options] -nostop / Output file - WebSphereConfig_yyyy-mm-dd.zip
restoreConfig.sh <filename.zip> -nostop


•Global security
To configure administration and the default application security policy. This security configuration applies to the security policy for all administrative functions and is used as a default security policy for user applications. 
Security Configuration types : 
Local operating system, Standalone LDAP registry & Standalone custome registry  - Federated repositories


•4 types of users available in Global security
1.administrator :can do all activities 
2.configurator :only can do configuration changes and deploys 
3.operator: can do the start and stop 
4.monitor:only monitoring the environment...


•IHS web server plugin file path
WebSphere Customization Toolbox (WCT). 
Windows: WASplugin, C:\IBM\WebSphere\Plugins.
UNIX/Linux: WASplugin, /opt/IBM/WebSphere

Windows: C:\IBM\HTTPServer\conf\httpd.conf.
UNIX/Linux: /opt/IBM/HTTPServer/conf/httpd.conf


•register SM command
./smreghost.sh


•WAS registry file - vpd.properties


•Dissable security
in security.xml file disable -OPT ws.secutiry="False"
/opt/IBM/WebSphere/AppServer7_32/profiles/Custom01/config/cells/poq6ws7dep01Cell01/security.xml


•JVM Ports -
serverindex.xml
/opt/IBM/WebSphere/AppServer7_32/profiles/Custom01/config/cells/poq6ws7dep01Cell01/nodes/poq6ws7app01Node01/serverindex.xml


•Clustering is a mechanism which provides workload management (WLM) and failover for applications that reside on the application server cluster.
Horizontal - Different physical machines - For high availability and scalability.
Vertical - Same physical machine. Disadvantage - Single point of failure.


•Security domains
Security domains can be defined to override and customize the security policies for user applications.
Different security attributes like user registry or login configurations.


•How to sync nodes from command line.
Stop Node agent
syncnode.sh <dmgr_hostname> <dmgr port> [options]
Types of sync operations :
1. Automatic synchronization.
2. Manual synchronization.
3. Startup synchronization.
System Administration > Node agents > File synchronization service > Automatic synchronization
Default Interval of auto sync - 60 seconds.


•NodeAgent
The node agent process serves as an intermediary between the application servers on the node and the deployment manager. The node agent process runs on every node and is specialized to perform node-specific administration functions, such as server process monitoring, configuration synchronization, file transfer, and request routing.


•Process defination ?
It specifies the run-time characteristics of an application server process.


•Verbose Garbage collection/class loading/min/max heap size
Application servers > JVM_Name > Process definition > Java Virtual Machine > check the box "Verbose garbage collection"
The verbose garbage collection output is written to either native_stderr.log or native_stdout.log for the Application Server


•Heap Dump - JVM facility that generates a dump of all live objects that are used by Java applications. OOM Errors. IBM HeapAnalyzer

•Thread Dump - Provides detailed information about all active Java threads. Hung Threads. IBM ThreadAnalyzer


•The Secure Sockets Layer (SSL) protocol provides secure communications between remote server processes or endpoints. SSL security can be used for establishing communications inbound to and outbound from an endpoint. To establish secure communications, a certificate and an SSL configuration must be specified for the endpoint.
ikeyman.sh ; requestCertificate.sh ; keytool
requestCertificate.sh -host<caHost> -port<caPort> -username<caUserName> -password<caPassword> 
-revocationPassword<revocationPassword> -keystoreAlias<keystoreAlias> -pkiImplClass<customCAClient>[options]
.jks ; .pfx  ; .p12


•Release, Refresh Pack, Fix Pack , Intrim Pack(update/patching)


•4 Types of JDBC drivers :
JDBC (Java Databse Connectivity) is an API (Application Program Interface) which is used to write a Java Program to connect any database & retrieve data from the database & utilize the data in Java program.
Type 1 : ODBC Bridge Driver.It is used for local connection.
Type 2 : Native API connection driver
Type 3 : Network connection driver.
Type 4 : Database Protocol driver


•JDBC Connection pooling reduces the time and resource usage of most operations.
The overall response time improves for each request processing.
It also reduces the database connections used which is limited and the database also has better scalability. 
You must use WebSphere Application Server connection pooling for better performance and scalability.


•The wsadmin tool manages the installation, configuration, deployment, and runtime operations for application servers, deployment managers, administrative agents, and job managers that run the same version or a higher version of the product. The wsadmin tool cannot connect to an application server, deployment manager, administrative agent, or job manager that runs a product version which is older than the version of the wsadmin tool. For example, a Version 6.x wsadmin client cannot connect to a Version 5.x application server. However, a Version 5.x wsadmin client can connect to a Version 6.x application server. This limitation exists because new functionality is added to the wsadmin tool in each product release. You cannot use new command functionality on application servers running previous product versions.


•Logs
1) JVM LOGS , (System.Out System.err) 
2) PROCESS LOGS (NATIVE LOGS) (stdout, stderr) (native_stdout , native_stderr)
3) IBM service log (activitylog)
4) Http Server plugin (http_plugin.log)


•How many objects are there in wasadmin script ? What is the use of each object ?
1.AdminConfig -- To configure the servers 
2.AdminControl -- To start and stop the servers
3.AdminApp -- Operations related to Application
4.AdminTask -- Changing IP hostname and MVS system name
5.Help -- for help


•Trace log
Troublshotting > logging and tracing > select jvms & choose Diagnostic trace. configure trace (*.all) 


•Http binding
The HTTP binding is designed to provide Service Component Architecture (SCA) connect


•PORTS -
Default SOAP PORT for DMGR profile - 8879
Administrative Console Port (WC_ adminhost) - 9060
Administrative Console Secure Port (WC_ adminhost_ secure) - 9043
HTTP Transport Port (WC_ defaulthost) - 9080
HTTPS Transport Secure Port (WC_ defaulthost_ secure) - 9443
Bootstrap Port (BOOTSTRAP_ ADDRESS) - 2809
LDAP PORTS - 389 ; SSL - 636


•Profiles ; Version Comparison-
5.1 - No concepts of profile. 4 types of Installation - Express Base ; Network Deployment and Enterprise. wsinstance script
6.1 - Cell Profile, Deployment Manager Profile, Application Server Profile and Custom Profile. Profile Management Tool(GUI)
7.0 - 
1) Cell profile
2) Application Server profile
3) Custom profle
4) Secure Proxy
5) Management - Administrative agent ; Deployment Manager & Job Manager.
Intelligent Run Time Provisioning in v7.0. At run time the server uses the activation plan to start only those components that are required inside the application server.


•Deployment descriptor must be called web.xml which contains the context_root of apps and it resides in a WEB-INF subdirectory at the web application root. 	
```