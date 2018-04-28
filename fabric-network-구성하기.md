
### docker network 만들기
```
docker network create qa-test-net
```

### (option)crypto-config template 생성하기
```
cd ~/work/src/github.com/hyperledger/fabric
mkdir generated
cd generated
cryptogen showtemplate > crypto-config.yaml
```

### 채널 인증정보 생성
```
cd ~/project/TCL_BPS/generated
. execute_cryptogen.sh
```
 - OrdererOrganization, peerOrganization 의 인증정보 정의 및 인증서, 개인키 발급
  ```
    generated/crypto-config 에 /ordererOrganizations
                              /peerOrganizations 생성됨
  ```

### 채널 구성정보 생성
```
$ . execute_configtxgen.sh
```
 - 채널구성정보 정의, Genesis block 생성
  ```channel.tx```, ```org1Anchors.tx```, ```org2Anchors.tx```, ```genesis.block```




### chaincode 작성하기
```
mkdir -p ~/work/src/github.com/hyperledger/fabric/chaincode/emp-node
cd ~/work/src/github.com/hyperledger/fabric/chaincode/emp-node
sudo apt install node-gyp
npm install
```
