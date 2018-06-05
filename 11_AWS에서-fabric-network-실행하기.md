### 0. 사전점검 & fabric network source clone
 - docker network 목록 확인(qa-test-net)
 ```
 $ docker network ls
 ```
 - 시스템 user ID 확인
 ```
 $ whoami  # blockchain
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
 - crypto
 - network start
 ```
 $ ./startAllFabricNetwork.sh
 ```
