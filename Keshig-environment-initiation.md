# Keshig instance deploy and configuration

## Deploy RH

```
git clone https://github.com/subutai-io/subos.git
cd subos
./autobuild.sh -v -t 201 // choose unique id in order to avoid conflict with yr test env-t
```
Copy requisites inside RH
```
scp templ/management.tar.gz templ/buildmng.sh ubuntu@rhIP:~
```
Ssh into your newly created RH and perform these commands
```
sudo subutai import management
sudo subutai clone master worker
sudo lxc-attach -n worker
sudo su // to get container environment variables
apt-get update

// Install required packages
apt-get install git vim curl openssh-server software-properties-common fakeroot sshpass wget -y

//install Oracle Java 8
add-apt-repository ppa:webupd8team/java
apt-get update
apt-get install  oracle-java8-installer oracle-java8-set-default -y

//install maven 3.3.3
wget http://mirrors.sonic.net/apache/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.tar.gz
tar -zxf apache-maven-3.3.3-bin.tar.gz
sudo mv apache-maven-3.3.3 /usr/local
sudo ln -s /usr/local/apache-maven-3.3.3/bin/mvn /usr/bin/mvn
mvn --version // check maven version
rm apache-maven-3.3.3-bin.tar.gz
```

Get Subutai-io/base repository and install required maven plugin
```
git clone https://github.com/subutai-io/base.git
cd base/management
mvn clean install -P deb // first maven build
```
### Install golang
### Clone Keshig repo
### Build Keshig
### Configuration details
### Keshig as system service
### Portforwarding on RH
### GitHub webhook configuration
### Tests


