Backup of Deployment Manager config :

scp amola@pojwsorddep01:/opt/IBM/WebSphere/UpdateInstaller/maintenance/6.1.0-WS-WAS-LinuxX32-FP0000045.pak .

cd /opt/IBM/WebSphere/AppServer7_64/profiles/Dmgr01/bin
./backupConfig.sh -nostop

Verify version :

./versionInfo.sh

Copy the Update Installer through win_SCP to /appls

cd /opt/IBM/WebSphere/
cp UpdateInstaller UpdateInstaller_18122012 -R

cd /opt/IBM/WebSphere/
mkdir UpdateInstaller_7.0.0.25
cp /appls/7.0.0.25-WS-UPDI-LinuxAMD64.tar.gz /opt/IBM/WebSphere/UpdateInstaller_7.0.0.25/
cd UpdateInstaller_7.0.0.25
gunzip 7.0.0.25-WS-UPDI-LinuxAMD64.tar.gz
tar -xvf 7.0.0.25-WS-UPDI-LinuxAMD64.tar
cd UpdateInstaller
cp responsefile.updiinstaller.txt responsefile.updiinstaller.txt.bak
rm -f responsefile.updiinstaller.txt
vi responsefile.updiinstaller.txt
=================================================================
-OPT silentInstallLicenseAcceptance="true"
-OPT allowNonRootSilentInstall="true"
-OPT disableOSPrereqChecking="true"
-OPT installLocation="/opt/IBM/WebSphere/UpdateInstaller"
=================================================================
./install -silent -options /opt/IBM/WebSphere/UpdateInstaller_7.0.0.25/UpdateInstaller/responsefile.updiinstaller.txt

cd /opt/IBM/WebSphere/UpdateInstaller/responsefiles
rm -f install.txt
vi install.txt
=================================================================
-OPT checkFilePermissions="true"
-OPT disableNonBlockingPrereqChecking="true"
-OPT disableDiskSpaceCheck="true"
-W maintenance.package="/opt/IBM/WebSphere/UpdateInstaller/maintenance"
-W product.location="/opt/IBM/WebSphere/AppServer7_64"
-W update.type="install"
=================================================================

cd /opt/IBM/WebSphere/UpdateInstaller/maintenance
cp /appls/7.0.0-WS-WAS-LinuxX64-FP0000025.pak /opt/IBM/WebSphere/UpdateInstaller/maintenance/
cd ..

** STOP APP Servers, Node Agent and DMGR **

cd /opt/IBM/WebSphere/UpdateInstaller
./update.sh -silent -options /opt/IBM/WebSphere/UpdateInstaller/responsefiles/install.txt

cd /opt/IBM/WebSphere/AppServer7_64/profiles/Dmgr01/bin
./versionInfo.sh
./historyInfo.sh


