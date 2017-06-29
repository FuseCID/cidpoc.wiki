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

#### Install TeamCity Service

    sudo wget https://gist.githubusercontent.com/tdiesler/853b241ea7937f79d72b1d9c9addcd5a/raw/9e91cd904618232a0b3750fa48a18c2c9a53ddef/teamcity.service \
    -O /usr/lib/systemd/system/teamcity.service
    
    sudo systemctl daemon-reload
    sudo systemctl enable teamcity
    sudo systemctl start teamcity

#### Setup via Web UI

http://teamcity:8111

Continue with installation of various [feature plugins](TeamCity-Features).

### Optionally

#### Install Oracle JDK

    wget --no-cookies \
    --no-check-certificate \
    --header "Cookie: oraclelicense=accept-securebackup-cookie" \
    http://download.oracle.com/otn-pub/java/jdk/8u131-b11/d54c1d3a095b4ff2b6607d096fa80163/jdk-8u131-linux-x64.rpm
    
    sudo rpm -ivh jdk-8u131-linux-x64.rpm
    java -version

#### Install Maven

    wget http://mirror.synyx.de/apache/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.tar.gz
    
    sudo mkdir /usr/local/java
    sudo tar xzf apache-maven-3.5.0-bin.tar.gz -C /usr/local/java
    sudo ln -s /usr/local/java/apache-maven-3.5.0 /usr/local/java/apache-maven
    sudo ln -s /usr/local/java/apache-maven/bin/mvn /usr/local/bin/mvn
    mvn --version 

