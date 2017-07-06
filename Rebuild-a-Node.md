```
Rebuild a Node
Definition: If a node host is rebuilt, then you'll need to reinstall/rebuild everything to get it back up and running. This is painful and annoying. Usually taking a whole 

weekend to do. 
Couple of pointers
Make sure the dmgr is down and stays down and dead. If someone restarts the dmgr before you're ready, it's all over
Try to get a host backup if you can
If not, run with the procedure, but note that you'll also need to reinstall flume, tansen, optier..
Just do a straight copy of the optier tier extension from a working box. Engineering has made so many custommizations to the tier extension, you'll never find them all. 

Just scp the files over. They're install under /opt/IBM/WebSphere/Optier
Make sure you create the paths under /appls, you can clone the structure from a working box. Apps break if it's not there.
Close
Here is the procedure to do this:

1. First, verify that the dmgr is indeed intact and still has a record of the node. (For example, you could start the deployment manager, then verify that the lost node is 

still listed in the dmgr's administrative console.) If the node is gone from the dmgr, then you won't be able to continue -- you need the node to be intact in the dmgr for 

this to work.

2. If the node's profile was lost or corrupted, you'll need to create a new profile in order to replace it.

Please be sure to choose the same profile name, cell name, and node name as the original profile. Also, do not federate this node as part of the process. You must leave 

this as a standalone node.

(If you are not sure about the cell name and node name, look in your dmgr profile's files. Look in the "config/cells" directory, and you will see the name of the cell 

listed in that directory. Then, navigate into that directory, and then navigate into the "nodes" directory. You will see the names of all the nodes in the "nodes" 

directory. One of the names is the deployment manager's node, and the other names would represent the appserver nodes. Those should help remind you of the node name you 

need.)

Also, if the application server profile was originally augmented for use with any feature packs (like "EJB3" or "CEA") or any stack products (such as "WebSphere Process 

Server"), then be sure to augment this profile in the same manner.

After the profile is created, don't start any servers inside of it. Just create the profile, and move to the next step.

3. Navigate to the following directory in your new application profile. Please be sure you are in the new application server profile on the standalone application server, 

not the dmgr.

APPSERVER_PROFILE/config

4. Delete the entire "cells" directory from "APPSERVER_PROFILE/config".

5. Copy the "cells" directory from DMGR_PROFILE/config/cells to APPSERVER_PROFILE/config/cells.

Note that this copies a large amount of configuration data to the node, including data that the node doesn't really need. The node will automatically delete the data which 

it doesn't need later, so do not worry if the size of this directory seems to shrink once the procedure is complete.

6. Navigate to APPSERVER_PROFILE/config/cells/CELLNAME/applications. Delete everything from that "applications" directory. (This is necessary to ensure that the 

applications are properly expanded on the node later. If you miss this step, your applications may still appear to be missing later.)

7. At this point, we will force this node to synchronize with the deployment manager. In order to do this, the deployment manager must be running. Start the deployment 

manager if it is not already running.

8. Navigate to APPSERVER_PROFILE/bin, and run the "syncNode" command. You will need to give it the hostname and port number of the deployment manager's SOAP port; for 

example:

./syncNode.sh dmgrserver 8879

(The port number is an optional parameter, but you need to specify it if the dmgr uses a different SOAP port than the default of 8879. If you are unsure of the dmgr's SOAP 

port, you can check the "serverindex.xml" file under DMGR_PROFILE/config/cells/CELLNAME/nodes/DMGR_NODENAME/serverindex.xml. The SOAP port is declared in that file.)

9. After the syncNode command completes, the node should be recovered. You can start the nodeagent associated with this profile as well as any application servers 

associated with it.



```