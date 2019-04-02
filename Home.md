### Installing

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
quit
```