### Installing
## Open ports 8500 and 9002 AWS Instance

### 1. Setting Access to AWS instance
Edit ssh config
```
sudo vim /etc/ssh/sshd_config
```
Find out PasswordAuthentication to yes:
```
PasswordAuthentication yes
```
Restart ssh service
```
sudo systemctl restart sshd
```

### 2. Initial Server Setup with Ubuntu 16.04


Set Locale
```
sudo locale-gen en_US.UTF-8
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
export GOPATH=$HOME/Developer/GoglandProjects
export PATH=$PATH:/usr/local/go/bin
```

Adding user
```
sudo adduser ort
```
SettingRoot Privileges
```
sudo usermod -aG sudo ort
```

Edit user profile
```
vim ~/.bash_profile
```
Add the following
```
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
export GOPATH=$HOME/Developer/GoglandProjects
export PATH=$PATH:/usr/local/go/bin
```
Updating ubuntu
```
sudo apt-get update  
sudo apt-get upgrade
sudo apt-get -y install supervisor
sudo systemctl enable supervisor
sudo systemctl start supervisor
```

### 3. Installing MySQL
```
sudo apt-get -y install mysql-server
sudo apt-get -y install mysql-client
```
Loggin
```
mysql -u root -p
```
Execute to create account
```
CREATE USER 'ort'@'localhost' IDENTIFIED BY '123456';  
GRANT ALL PRIVILEGES ON * . * TO 'ort'@'localhost'; 
quit
```
Enter Account
```
mysql -u ort -p
```
Enter password
```
create database nexus;
use nexus;
 CREATE TABLE `logger` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `imei` varchar(16) NOT NULL,
  `time_stamp` datetime DEFAULT NULL,
  `log` text,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=9678 DEFAULT CHARSET=utf8;

CREATE TABLE `positions` (
  `imei` varchar(16) NOT NULL,
  `latitude` decimal(10,6) DEFAULT NULL,
  `longitude` decimal(10,6) DEFAULT NULL,
  `altitude` int(11) DEFAULT NULL,
  `speed` float DEFAULT NULL,
  `azimuth` float DEFAULT NULL,
  PRIMARY KEY (`imei`)
) ENGINE=InnoDB AUTO_INCREMENT=3272 DEFAULT CHARSET=utf8;

quit
```
### 4. Installing GO
```
cd /tmp
wget https://dl.google.com/go/go1.12.1.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.12.1.linux-amd64.tar.gz 
cd ~
mkdir $HOME/Developer
mkdir $HOME/Developer/GoglandProjects
```
Installing dependencies
```
go get github.com/go-sql-driver/mysql  
go get github.com/gorilla/websocket
```
Installing the NEXUX go server
```
git clone https://github.com/gpscontrol/go.nexus.git
mv go.nexus nexus
cd nexus
vim nexus.go
```

Change ip address in nexus.go
Then compile
```
go build
./nexus
```

Installing conf file for supervisor
```
cd /etc/supervisor/conf.d
sudo vim nexusgo.conf 
```
Insert the following:
```
[supervisord]
logfile=nexusgo.log
loglevel=debug
nodaemon=true

[program:nexusgo]
command=/home/ort/Developer/GoglandProjects/nexus/nexus
directory=/home/ort/Developer/GoglandProjects/nexus
autostart=true
autorestart=true
startretries=3
```
Load script
```
sudo supervisorctl
```
Inside
```
reload
status
```
### 5. Installing python
Installing pip
```
sudo apt-get install python-minimal
sudo apt install python-pip
sudo apt install virtualenv
apt-get -y install libmysqlclient-dev
```
Installing subdirectory
```
cd ~/Developer
mkdir python
cd python
git clone https://github.com/gpscontrol/python.websocket.git
cd python.websocket
virtualenv venv
source venv/bin/activate
pip install SimpleWebSocketServer
pip freeze
```
Installing supervisor
```
cd /etc/supervisor/conf.d
sudo vim websocket.conf 
```
Insert the following:
```
[supervisord]
logfile=websocket.log
loglevel=debug
nodaemon=true


[program:websocket]
command=/home/ort/Developer/python/python.websocket/venv/bin/python2.7 websocket.py
directory=/home/ort/Developer/python/python.websocket
autostart=false
autorestart=false
startretries=0

```
Reload Process
```
sudo supervisorctl
reload
```
### 6. Installing REACT
```
sudo apt-get install nodejs
sudo apt-get install npm
nodejs -v
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
cd ~/Developer
mkdir react
cd react
git clone https://github.com/gpscontrol/react.nexus.git
npm install
```
**Edit src/ and change ip
```
sudo vim ~/Developer/react/react.nexus/src/SocketController.js
```
Installing supervisor
```
cd /etc/supervisor/conf.d
sudo vim nexusreact.conf

```
Insert the following:
```
[supervisord]
logfile=nexusreact.log
loglevel=debug
nodaemon=true

[program:nexusreact]
command=/usr/local/bin/npm start
directory=/home/ort/Developer/react/react.nexus

autostart=true
autorestart=false
startretries=0                           
```

### Install Virtual tracker
```
cd ~/Developer/python
git clone https://github.com/gpscontrol/python.emutracker.git
```
Edit program and change IP

Installing supervisor
```
cd /etc/supervisor/conf.d
sudo vim emu380.conf
```
Insert the following:
```
[supervisord]
logfile=emu380.log
loglevel=debug
nodaemon=true


[program:emu380]
command=/home/ort/Developer/python/python.websocket/venv/bin/python2.7 emulate-mvt380.py
directory=/home/ort/Developer/python/python.emutracker
autostart=false
autorestart=false
startretries=0
```
Reload
```
sudo supervisorctl
reload
restart all
```
