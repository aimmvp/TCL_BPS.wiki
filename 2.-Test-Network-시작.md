### Test Network 구성(branch : freature-A)
  - Channel 1개(Orderer 2개, Organization 2개) 로 구성
  - org0 : zookeeper(zk1, port:2181), kafka(kafka1, port:9092 / 9999), orderer1(port:7050), orderer2(port:8050)
  - org1 : CA(ca1), Peer(peer1, port:7051), CouchDB(couch1, port:5914), 
                    Peer(peer2, port:7061), CouchDB(couch2, port:5924)
  - org2 : CA(ca2), Peer(peer5, port:8051), CouchDB(couch5, port:5954), 
                    Peer(peer6, port:8061), CouchDB(couch6, port:5964)
### 통합 shell 실행
  ```
  $ cd ~
  $ . startAllFabricNetwork.sh
  ```
### 수행 Task(startAllFabricNetwork.sh 에 포함)
 * Zookeeper 와 Kafka 실행
 ```
 $ run_kafka_zookeeper ${KZ_TAG}
  -->
  ./run-zookeeper.sh $KZ_TAG
  ./run-kafka.sh $KZ_TAG
 ```
 * Orderer 2개 실행
 ```
 $ run_orderer ${FABRIC_TAG}
  -->
  ./run-orderer.sh $FABRIC_TAG orderer1 7050 org0 org0 true qa-test-net
  ./run-orderer.sh $FABRIC_TAG orderer2 8050 org0 org0 true qa-test-net
### 실행결과

 ```
 * Couch DB 4개 실행(각 Peer에서 사용)
 ```
 $ run_couchdb ${COUCHDB_TAG}
  -->
  ./run-couchdb.sh $COUCHDB_TAG couch1 5914 qa-test-net x86_64-1.0.3
  ./run-couchdb.sh $COUCHDB_TAG couch2 5924 qa-test-net x86_64-1.0.3
  ./run-couchdb.sh $COUCHDB_TAG couch5 5954 qa-test-net x86_64-1.0.3
  ./run-couchdb.sh $COUCHDB_TAG couch6 5964 qa-test-net x86_64-1.0.3
 ```
 * Peer 4개 실행( org 당 2개씩)
 ```
 $ run_peer ${FABRIC_TAG}
  -->
  ./run-peer.sh $FABRIC_TAG peer1 7051 org1 org1 couch1 true peer1 true qa-test-net
  ./run-peer.sh $FABRIC_TAG peer2 7061 org1 org1 couch2 false peer1 true qa-test-net
  ./run-peer.sh $FABRIC_TAG peer5 8051 org2 org2 couch5 true peer5 true qa-test-net
  ./run-peer.sh $FABRIC_TAG peer6 8061 org2 org2 couch6 false peer5 true qa-test-net
 ```
 * CA 2개 실행( org 당 1개씩)
 ```
 $ run_ca ${FABRIC_TAG}
  -->
  ./run-ca.sh ca1 7054 peer org1 false $CA_TAG
  ./run-ca.sh ca2 8054 peer org2 false $CA_TAG
 ```
### 실행결과
![startallfabricnetwork](https://user-images.githubusercontent.com/1927756/39501750-99f23b22-4df7-11e8-9d6d-3e30e4fbe2e5.png)