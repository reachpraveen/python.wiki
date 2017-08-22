```
1. why apache should be frontend and tomcat as backend

    1.    Tomcat is not as fast as Apache when it comes to static pages.
     2.    Tomcat is not as configurable as Apache.
     3.    Tomcat is not as robust as Apache.
     4.    Tomcat may not address many sites' need for functionality found only in Apache modules (e.g. Perl, PHP, etc.). 
5. Apache at front end would be more security for Tomcat.
==========================================================================================================================

Difference between WebSphere vs JBoss

Prolifics has compared the latest WebSphere Application Server v8.5 and latest JBoss EAP v6 from many different angles and found that over the period of 5 years “free” JBoss is 35% more expensive than IBM product. Particularly Prolifics has found that reliability, performance, ease of use, administrative efficiency, high availability, transactional recovery and security are key WebSphere advantages over JBoss.

QUOTE: “Prolifics first compared JBoss EAP 6 and WAS ND 8.5 for feature differences. We found that Red Hat has focused on improving performance and manageability with EAP 6 and has made significant strides in these areas. JBoss EAP version 6 is now faster and easier to manage compared to version 5, however, it has been a considerable change to the JBoss code base and still carries forward some issues of the previous version. IBM, on the other hand, who already had a high-performing and easily manageable product family, has focused on adding powerful new features to its stable and mature code base. A brief comparison:
•WAS ND 8.5 now includes Intelligent Management, a unique feature set that includes Dynamic Clustering, Intelligent Routing, Health Management and Application Edition Management. JBoss EAP does not provide similar capabilities.
•IBM has released the Liberty Profile for WAS, a lightweight framework that installs in seconds and significantly improves developer productivity and provides seamless transition to production WAS.
•WebSphere has always provided role-based administrative security. JBoss now has administrative security enabled by default, but it is still not role-based.
•WAS has comprehensive tooling to support audit of all administrative actions and configuration changes, and to restrict who may set the auditing rules. JBoss has no audit capability. This makes JBoss unsuitable for environments that require regulatory or industry compliance for information security.
•The XA (2 phase commit) transactional integrity bug that was never fixed in EAP 5 still exists in EAP 6, making JBoss unsuitable for any application that must guarantee integrity of simultaneous updates to 2 or more data sources.
•WAS has always supported code consistency across all members of the family, from WAS Express to WAS Base, WAS ND and WAS for z Series. The code base is also consistent across releases, and when migration is necessary IBM provides migration tooling. JBoss is a significant rewrite with EAP 6, meaning that administrators will have to relearn the product and rebuild their shell scripts used to manage JBoss.
•IBM bundles JDK, LDAP, HTTP server, Cache, DB2, WLM servers and application virtualization (dynamic cluster management) with WAS ND at no additional charge while EAP customers must purchase the license or subscription for most of this software separately. EAP 6 includes some features of the open source Infinispan cache, but its capabilities are limited. (unless there is already existing LDAP, WLM and other software in place that can be reused). Note that JBoss EAP6 does not offer application virtualization.
•WebSphere tops the SPECjEnterprise 2010 performance benchmarks; Red Hat has never submitted a benchmark for JBoss EAP.
•WebSphere outperforms JBoss on Web Service hosting by a factor of almost two to one, and still outperforms JBoss on web applications.
•JBoss EAP 6 is a major rewrite, and has all of the risks associated with a “dot zero” version. As of the date of publication of this paper there are no enterprise applications deployed on EAP 6 that we could find.

. . .
 The conclusion reached in this study is that in most environments, while acquisition costs for JBoss EAP are lower, IBM WAS ND provides lower overall TCO due to its advantages in stability, high availability, manageability, documentation and performance. We also identified scenarios where long-standing defects in JBoss that still carry into EAP 6 would absolutely preclude its use when coordination of updates between multiple data sources is required.” END QUOTE
=========================================================================================================================
WebSphere plugin log file : http_plugin.log ( ath : /opt/IBM/HTTPServers/Plugins/logs/webserver1 )

==========================================================================================================================


```




