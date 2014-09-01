There are two options for development environment:
  1. Setup development environment locally on your machine
  2. Running a virtual machine that has all the software installed

## Setup development environment on your machine
Install the following software:
  1. [JDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
  2. [Eclipse (Kepler)](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplerr) with the following plugins (choose Java EE IDE packaging)
    * [m2e](https://www.eclipse.org/m2e/) - Maven integration for Eclipse
    * [eGit](http://www.eclipse.org/egit/) - Git plugin for Eclipse
  3. [Maven](http://maven.apache.org/download.cgi)
  4. [Git client](http://git-scm.com/downloads)
  5. [storm 0.9.2-incubating](https://storm.incubator.apache.org/downloads.html)
  6. [kafka 2.8.0-0.8.1.1](http://kafka.apache.org/downloads.html)

You should be able to run unit tests without storm and kafka installed. Unit tests run storm and kafka in embedded mode downloading required modules using maven dependency resolution mechanism. For running end-to-end scenarios storm and kafka must be installed and configured on every machine that is meant to be running as SPEEDD server.

## Developing in a virtual machine
  1. Install [Oracle VM Virtual Box](https://www.virtualbox.org/wiki/Downloads) software on your machine
  2. Download VM image (.ova file) from the project's [FTP server: sftp://speedduser@143.233.226.91/VMs/speedd-dev-v0.1.ova](sftp://speedduser@143.233.226.91/VMs/speedd-dev-v0.1.ova) (~ 8Gb).
  3. Import the .ova file and create a new virtual machine.
  4. Start the VM and login with user livlab (password is "livlab")
  5. Open a terminal and update project code from github repository:
    1. cd ~/speedd
    2. git pull
  6. Build speedd-runtime project:
    1. cd ~/speedd/speedd-runtime
    2. mvn clean install assembly:assembly
  7. Verify setup by running a small test program:
    1. cd scripts
    2. sudo ./start-speedd-runtime
    3. open another terminal window, cd to ~livlab/speedd/speedd-runtime/scripts and run "./show-actions" script
    4. in the first terminal, run ./playevents simple-event.json

## Getting and building the source code for speedd-runtime
If you use the virtual machine as your development environment, you can skip this step because you already have the git repository and the dependencies ready on the machine (under ~livlab/ directory). Make sure though to pull the latest changes from github (see step 6 above).
To download and build the code follow instructions in the speedd-runtime [README](https://github.com/speedd-project/speedd/blob/master/README.md) file.