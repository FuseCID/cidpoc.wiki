### Install TeamCity on EC2

#### Update installed Packages 

    sudo yum update -y
    sudo yum install -y wget git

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

#### Install TeamCity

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

http://52.214.125.98:8111

#### Install GitHub Plugin

See link:index.html[Building Pull Requests]

    wget http://teamcity.jetbrains.com/guestAuth/repository/download/bt398/lastest.lastSuccessful/teamcity.github.zip
    sudo cp teamcity.github.zip /usr//local/java/TeamCity/.BuildServer/plugins
    sudo systemctl restart teamcity

#### Install Webhooks Plugin

See link:index.html[GitHub Webhooks]

    wget https://teamcity.jetbrains.com/guestAuth/repository/download/TeamCityPluginsByJetBrains_TeamcityCommitHooks_Build/.lastPinned/teamcity-commit-hooks.zip
    sudo cp teamcity-commit-hooks.zip /usr//local/java/TeamCity/.BuildServer/plugins
    sudo systemctl restart teamcity

#### Install VCS Labeling Pluging

[options="nowrap"]
    wget http://teamcity.jetbrains.com/guestAuth/repository/download/bt398/lastest.lastSuccessful/teamcity.github.zip
    sudo cp teamcity.github.zip /usr//local/java/TeamCity/.BuildServer/plugins
    sudo systemctl restart teamcity
    