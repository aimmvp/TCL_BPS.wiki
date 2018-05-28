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
5. Download TCL Sources
  1) fabric common sdk
```
git clone http://ec2-13-125-176-69.ap-northeast-2.compute.amazonaws.com:3000/bps/skcc-fabric-common-sdk.git
cd skcc-fabric-common-sdk
npm install
```
  2) fabric client sample
```
cd ../
git clone http://ec2-13-125-176-69.ap-northeast-2.compute.amazonaws.com:3000/bps/fabric-client-sample.git
cd fabric-client-sample
npm install
```
  3) webconsole
```
cd ../
git clone http://ec2-13-125-176-69.ap-northeast-2.compute.amazonaws.com:3000/bps/webconsole.git
cd webconsole
npm install
```

Default Env
  - fabric-client-samples/.env
  ```
IP 등 환경 설정???
  ~/project/fabric-client-sample/network-profile/channel_11_perm/network
  ```

http://cyberx.tistory.com/188