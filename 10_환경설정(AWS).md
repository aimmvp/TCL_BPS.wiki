1. Default
```
sudo apt-get -y update
sudo apt-get -y upgrade
```
2. Install npm & version 확인
```
sudo apt install npm
npm --version
  3.5.2
```
3. Install Node.js v8.x:
 - https://github.com/nodesource/distributions
``` 
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt install libtool libltdl-dev
```
4. Download Hyperledger Fabric Sources and Docker images
```
mkdir ~/project
cd ~/project
curl -sSL https://goo.gl/6wtTN5 | bash -s 1.1.0
sudo vi ~/.profile
    export PATH=$PATH:$HOME/project/fabric-samples/bin
source ~/.profile
```
r