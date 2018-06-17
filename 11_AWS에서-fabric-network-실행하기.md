### 0. 사전점검 & fabric network source clone
 - docker network 목록 확인(qa-test-net)
 ```
s0wnd@s0wnd-ubuntu:~/project/TCL_BPS$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
80360ce1b4b0        bridge              bridge              local
c3dccba84344        host                host                local
095937be80e7        none                null                local
487c90520708        qa-test-net         bridge              local
 ```
 - qa-test-net이 없으면
 ```
 $ docker network create qa-test-net 
 ```
 - 시스템 user ID 확인
 ```
 $ whoami  # s0wnd
 ```
 - fabric network source clone
 ```
 $ git clone -b "feature-A" https://github.com/aimmvp/TCL_BPS.git
 ```
### 1. docker process stop / delete / volume rm
 ```
 $ cd TCL_BPS
 $ ./alldelete.sh
 ```
### 2. fabric network start
 - network 관련 user ID를 시스템 user ID로 변경(대상 : peers/run-peer.sh, cas/run-ca.sh, kafka/run-orderer.sh)
 - execute_cryptogen.sh실행
  ```
  s0wnd@s0wnd-ubuntu:~/project/TCL_BPS/generated$ . execute_cryptogen.sh 
  org1
  org2
  ```
  * symbolic link ```crypto``` 생성됨
  * ```cryptogen: 명령을 찾을 수 없습니다``` 에러가 날 경우,
  ```
  mkdir ~/project
  cd ~/project
  curl -sSL https://goo.gl/6wtTN5 | bash -s 1.1.0
  sudo vi ~/.profile
      export PATH=$PATH:$HOME/project/fabric-samples/bin
  source ~/.profile
  ```
 - execute_configtxgen.sh실행
 ```
 $ ./execute_configtxgen.sh
 ```
 - network start
 ```
 $ cd ../
 $ ./startAllFabricNetwork.sh
 ```

### 3. Webconsole 붙이기
  - webconsole clone
  ```
  cd ~/project
  git clone http://ec2-13-125-176-69.ap-northeast-2.compute.amazonaws.com:3000/bps/webconsole.git
  cd webconsole
  npm install
  ```