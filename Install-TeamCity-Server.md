### Install TeamCity on EC2

#### Update installed Packages 

    sudo yum update -y
    sudo yum install -y wget git

#### Install TCL
    
    sudo yum remove tcl -y
    wget http://downloads.activestate.com/ActiveTcl/releases/8.6.4.1/ActiveTcl8.6.4.1.299124-linux-x86_64-threaded.tar.gz
    tar xzf ActiveTcl8.6.4.1.299124-linux-x86_64-threaded.tar.gz 
    sudo ActiveTcl8.6.4.1.299124-linux-x86_64-threaded/install.sh

Follow the ActiveTcl install routine, then

    sudo ln -s /opt/ActiveTcl-8.6/bin/tclsh /usr/bin
    sudo ln -s /opt/ActiveTcl-8.6/bin/teacup /usr/bin
    sudo teacup create
    sudo teacup link make "/lib/teapot" /usr/bin/tclsh
    sudo teacup install rest

#### Install Oracle JDK

    wget --no-cookies \
    --no-check-certificate \
    --header "Cookie: oraclelicense=accept-securebackup-cookie" \
    http://download.oracle.com/otn-pub/java/jdk/8u131-b11/d54c1d3a095b4ff2b6607d096fa80163/jdk-8u131-linux-x64.rpm
    
    sudo rpm -ivh jdk-8u131-linux-x64.rpm
    java -version

#### Install TeamCity

    sudo mkdir /usr/local/java
    wget https://download.jetbrains.com/teamcity/TeamCity-2017.1.2.tar.gz
    sudo tar xzf TeamCity-2017.1.2.tar.gz -C /usr/local/java

    sudo adduser teamcity
    sudo chown -R teamcity:teamcity /usr/local/java/TeamCity

Add the RSA key for fuse-cid to /home/teamcity/.ssh
 
#### Install TeamCity Service

    sudo vi /usr/lib/systemd/system/teamcity.service
    
```
[Unit]
Description=TeamCity Server
After=network.target

[Service]
Type=forking
User=teamcity
WorkingDirectory=/usr/local/java/TeamCity
Environment=TEAMCITY_DATA_PATH=/usr/local/java/TeamCity/.BuildServer
Environment=TEAMCITY_SERVER_OPTS=-Djava.awt.headless=true
ExecStart=/usr/local/java/TeamCity/bin/teamcity-server.sh start
ExecStop=/usr/local/java/TeamCity/bin/teamcity-server.sh stop
TimeoutSec=300

[Install]
WantedBy=multi-user.target
```
    sudo systemctl daemon-reload
    sudo systemctl enable teamcity
    sudo systemctl start teamcity

#### Setup via Web UI

http://teamcity:8111

Continue with installation of various [feature plugins](TeamCity-Features).

#### Install TeamCity Agent

On another EC2 instance, follow the instructions above up until 'Install Oracle JDK'

    sudo mkdir -p /usr/local/java/TeamCity; cd /usr/local/java/TeamCity
    wget http://teamcity:8111/update/buildAgent.zip
    jar -xf buildAgent.zip

    sudo adduser teamcity
    sudo chown -R teamcity:teamcity /usr/local/java/TeamCity

    sudo -u teamcity bash
    cd /usr/local/java/TeamCity/conf
    mv buildAgent.dist.properties buildAgent.properties
    vi buildAgent.properties

Edit the buildAgent.properties file to specify the TeamCity server URL and the name of the agent. 

#### Install TeamCity Service

    sudo vi /usr/lib/systemd/system/teamcity-agent.service
    
```
[Unit]
Description=TeamCity Agent
After=network.target

[Service]
Type=forking
User=teamcity
WorkingDirectory=/usr/local/java/TeamCity
Environment=TEAMCITY_DATA_PATH=/usr/local/java/TeamCity/.BuildServer
Environment=TEAMCITY_SERVER_OPTS=-Djava.awt.headless=true
ExecStart=/usr/local/java/TeamCity/bin/agent.sh start
ExecStop=/usr/local/java/TeamCity/bin/agent.sh stop
TimeoutSec=300

[Install]
WantedBy=multi-user.target
```
    sudo systemctl daemon-reload
    sudo systemctl enable teamcity-agent
    sudo systemctl start teamcity-agent

### Optionally

#### Install Maven

    wget http://mirror.synyx.de/apache/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.tar.gz
    
    sudo mkdir /usr/local/java
    sudo tar xzf apache-maven-3.5.0-bin.tar.gz -C /usr/local/java
    sudo ln -s /usr/local/java/apache-maven-3.5.0 /usr/local/java/apache-maven
    sudo ln -s /usr/local/java/apache-maven/bin/mvn /usr/local/bin/mvn
    mvn --version 

