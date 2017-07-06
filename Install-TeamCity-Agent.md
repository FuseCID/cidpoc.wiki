### Install TeamCity Agent on EC2

Follow the [server instructions](Install-TeamCity-Server) up until 'Install Oracle JDK'

    sudo mkdir -p /usr/local/java/TeamCity; cd /usr/local/java/TeamCity
    wget http://teamcity:8111/update/buildAgent.zip
    jar -xf buildAgent.zip

    sudo adduser teamcity
    sudo chown -R teamcity:teamcity /usr/local/java/TeamCity

As the team city user, do the following 

    sudo -u teamcity bash

Edit the buildAgent.properties file to specify the TeamCity server URL and the name of the agent. 

    cd /usr/local/java/TeamCity/conf
    mv buildAgent.dist.properties buildAgent.properties
    vi buildAgent.properties

Add the RSA key for fuse-cid to /home/teamcity/.ssh

    vi ~/.ssh/id_rsa
    chmod 400 ~/.ssh/id_rsa
    chmod 700 ~/.ssh

Add a global Git user

    git config --global user.email "fuse.cid@gmail.com"
    git config --global user.name "Fuse CI/CD"

#### Install TeamCity Agent Service

    sudo vi /usr/lib/systemd/system/teamcity-agent.service
    
```
[Unit]
Description=TeamCity Agent
After=network.target

[Service]
Type=forking
User=teamcity
WorkingDirectory=/usr/local/java/TeamCity
Environment=TEAMCITY_AGENT_MEM_OPTS=-Xmx496m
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

Authorize the agent in the Web UI.