## port mapping
|Organization   |               | port  |
| :-------------: |:-------------:| :-----|
| org0          | Zookeeper(zk1) | 2181 |
| org0          | Kafka(kafka1) | 9092:9999 |
| org0          | Orderer(orderer1) | 7050 |
| org0          | Orderer(orderer2) | 8050 |
| org1          | CA(ca1) | 7054 |
| org1          | Peer(peer1) | port:7051, chaincode listen port:7052, event port:7053 |
| org1          | Couch DB(couch1) | 5914:5984 |
| org1          | Peer(peer2) | port:7061, chaincode listen port:7062, event port:7063 |
| org1          | Couch DB(couch2) | 5924:5984 |
| org2          | CA(ca2) | 8054 |
| org2          | Peer(peer5) | port:8051, chaincode listen port:8052, event port:8053 |
| org2          | Couch DB(couch5) | 5954:5984 |
| org2          | Peer(peer6) | port:8061, chaincode listen port:8062, event port:8063 |
| org2          | Couch DB(couch6) | 5964:5984 |

## run_kafka_zookeeper
 1.  ```run-zookeeper.sh $KZ_TAG```
  - name : zk1
  - network : qa-test-net
  - port : 2181
 2.  ```run-kafka.sh $KZ_TAG```
  - name : kzfka1
  - link : zk1
  - network : qa-test-net
  - port : 9092, 9999
  - KAFKA_ZOOKEEPER_CONNECT : zk1:2181

## run_orderer
  ```
  TAG=$1
  name=$2
  port=$3
  msp_id=$4
  org_name=$5
  tls_enabled=$6
  docker_network=$7
  orderer_home=`pwd`/../provision/production/${name}
  ```
  ```
  docker run -itd \
   --name ${name} -p ${port}:7050 \
   --network="${docker_network}" \
   -e GRPC_TRACE=server_channel \
   -e GRPC_VERBOSITY=error \
   -e ORDERER_GENERAL_LEDGERTYPE=file \
   -e ORDERER_FILELEDGER_LOCATION=/var/hyperledger/production/ \
   -e ORDERER_GENERAL_LOGLEVEL=debug \
   -e ORDERER_GENERAL_LISTENADDRESS=0.0.0.0 \
   -e ORDERER_GENERAL_GENESISMETHOD=file \
   -e ORDERER_GENERAL_GENESISFILE=/etc/hyperledger/configtx/genesis.block \
   -e ORDERER_GENERAL_LOCALMSPID=${msp_id} \
   -e ORDERER_GENERAL_LOCALMSPDIR=/etc/hyperledger/msp \
   -e ORDERER_GENERAL_TLS_ENABLED=${tls_enabled} \
   -e ORDERER_GENERAL_TLS_PRIVATEKEY=/etc/hyperledger/tls/server.key \
   -e ORDERER_GENERAL_TLS_CERTIFICATE=/etc/hyperledger/tls/server.crt \
   -e ORDERER_GENERAL_TLS_ROOTCAS=[/etc/hyperledger/tls/ca.crt] \
   -e ORDERER_GENERAL_BATCHTIMEOUT=2s \
   -e ORDERER_GENERAL_BATCHSIZE_MAXMESSAGECOUNT=1000 \
   -e CORE_VM_DOCKER_HOSTCONFIG_NETWORKMODE=${docker_network} \
   -v `pwd`/../provision/production/${name}:/var/hyperledger/production/ \
   -v `pwd`/../generated:/etc/hyperledger/configtx \
   -v `pwd`/../generated/crypto/ordererOrganizations/${org_name}/orderers/${name}/msp:/etc/hyperledger/msp/ \
   -v `pwd`/../generated/crypto/ordererOrganizations/${org_name}/orderers/${name}/tls:/etc/hyperledger/tls/ \
   --workdir /opt/gopath/src/github.com/hyperledger/fabric/orderer \
   hyperledger/fabric-orderer:$TAG \
   orderer
  ```
 1. ```run-orderer.sh $FABRIC_TAG orderer1 7050 org0 org0 true qa-test-net ```
 2. ```run-orderer.sh $FABRIC_TAG orderer2 8050 org0 org0 true qa-test-net ```

## run_couchdb
  ```
   TAG=${1}
   name=${2:-couch0}
   port=${3:-5984}
   docker_network=${4:-hyp-net}
  ```
  ```
   docker run -itd \
    --name $name \
    --network="$docker_network" \
    -p $port:5984 \
    -e COUCHDB_USER=admin \
    -e COUCHDB_PASSWORD=admin!@34 \
    -v `pwd`/../provision/production/couchdb/$name/data:/opt/couchdb/data \
    -v `pwd`/../provision/production/couchdb/$name/var/log:/opt/couchdb/var/log \
    hyperledger/fabric-couchdb:$TAG
  ```
 1. ```./run-couchdb.sh $COUCHDB_TAG couch1 5914 qa-test-net x86_64-1.0.3```
 2. ```./run-couchdb.sh $COUCHDB_TAG couch2 5924 qa-test-net x86_64-1.0.3```
 3. ```./run-couchdb.sh $COUCHDB_TAG couch5 5954 qa-test-net x86_64-1.0.3```
 4. ```./run-couchdb.sh $COUCHDB_TAG couch6 5964 qa-test-net x86_64-1.0.3```

## run_peer
 ```
  TAG=${1}
  name=${2}                            # peer-container-name
  port=${3}                            # peer-port
  msp_id=${4}                          # peer msp id
  org_name=${5}                        # peer org name
  couchdb=${6}                         # couchdb-container-name
  is_orgleader=${7}                    # is_orgleader
  gossip_bootstrap=${8}                # bootstrap address
  tls_enabled=${9}                     # tls enabled
  docker_network=${10}                 # docker network
  chaincode_listen_port=`expr ${port} + 1`
  event_port=`expr ${port} + 2`
  fabric_version=x86_64-1.0.3
 ```
 ```
 docker run -itd \
   --name ${name} \
   --network="${docker_network}" \
   -p ${port}:7051 \
   -p ${chaincode_listen_port}:7052 \
   -p ${event_port}:7053 \
   -e CORE_LOGGING_LEVEL=debug \
   -e CORE_NEXT=true \
   -e CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock \
   -e CORE_PEER_ID=${name} \
   -e CORE_PEER_NETWORKID=${name} \
   -e CORE_PEER_ADDRESS=${name}:7051 \
   -e CORE_PEER_CHAINCODELISTENADDRESS=${name}:7052 \
   -e CORE_PEER_ENDORSER_ENABLED=true \
   -e CORE_PEER_LOCALMSPID=${msp_id} \
   -e CORE_PEER_MSPCONFIGPATH=/etc/hyperledger/msp/ \
   -e CORE_PEER_GOSSIP_USELEADERELECTION=false \
   -e CORE_PEER_GOSSIP_ORGLEADER=${is_orgleader} \
   -e CORE_PEER_GOSSIP_EXTERNALENDPOINT=${name}:7051 \
   -e CORE_PEER_GOSSIP_BOOTSTRAP=${gossip_bootstrap}:7051 \
   -e CORE_PEER_GOSSIP_SKIPHANDSHAKE=true \
   -e CORE_PEER_EVENTS_BUFFERSIZE=2000 \
   -e CORE_PEER_EVENTS_TIMEOUT=20ms \
   -e CORE_PEER_TLS_ENABLED=${tls_enabled} \
   -e CORE_PEER_TLS_CERT_FILE=/etc/hyperledger/tls/server.crt \
   -e CORE_PEER_TLS_KEY_FILE=/etc/hyperledger/tls/server.key \
   -e CORE_PEER_TLS_ROOTCERT_FILE=/etc/hyperledger/tls/ca.crt \
   -e CORE_PEER_PROFILE_ENABLED=false \
   -e CORE_VM_DOCKER_HOSTCONFIG_NETWORKMODE=${docker_network} \
   -e CORE_LEDGER_STATE_STATEDATABASE=CouchDB \
   -e CORE_LEDGER_STATE_COUCHDBCONFIG_COUCHDBADDRESS=${couchdb}:5984 \
   -e CORE_LEDGER_STATE_COUCHDBCONFIG_USERNAME=admin \
   -e CORE_LEDGER_STATE_COUCHDBCONFIG_PASSWORD=admin!@34 \
   -e CORE_LEDGER_STATE_HISTORYDATABASE=true \
   -v /var/run/:/host/var/run/ \
   -v `pwd`/../provision/production/${name}:/var/hyperledger/production/ \
   -v `pwd`/../generated/crypto/peerOrganizations/${org_name}/peers/${name}/msp:/etc/hyperledger/msp \
   -v `pwd`/../generated/crypto/peerOrganizations/${org_name}/peers/${name}/tls:/etc/hyperledger/tls \
   --workdir /opt/gopath/src/github.com/hyperledger/fabric \
   hyperledger/fabric-peer:$TAG \
   peer node start
 ```
 1. ```./run-peer.sh $FABRIC_TAG peer1 7051 org1 org1 couch1 true peer1 true qa-test-net```
 2. ```./run-peer.sh $FABRIC_TAG peer2 7061 org1 org1 couch2 false peer1 true qa-test-net```
 3. ```./run-peer.sh $FABRIC_TAG peer5 8051 org2 org2 couch5 true peer5 true qa-test-net```
 4. ```./run-peer.sh $FABRIC_TAG peer6 8061 org2 org2 couch6 false peer5 true qa-test-net```

## run_ca
 ```
  name=${1:-ca1}  # name of the container and CA server
  port=${2:-7054} # listening port for CA server
  type=${3:-peer}  # 'peer' or 'orderer'
  org_name=${4:-org1} # organization name
  tls_enabled=${5:-${FABRIC_CA_SERVER_TLS_ENABLED:-false}} # TLS is enabled or not: true | false
  fabric_version=$6
 ```
 ```
  docker run -itd \
   --name ${name} \
   -p ${port}:7054 \
   -e FABRIC_CA_SERVER_HOME=/etc/hyperledger/fabric-ca-server-home \
   -e FABRIC_CA_SERVER_PORT=7054 \
   -e FABRIC_CA_SERVER_DEBUG=${FABRIC_CA_SERVER_DEBUG:-false} \
   -e FABRIC_CA_SERVER_TLS_ENABLED=${tls_enabled} \
   -e FABRIC_CA_SERVER_CA_NAME=${name} \
   -e FABRIC_CA_SERVER_CA_KEYFILE=/etc/hyperledger/fabric-ca-server/ca/${keyfile} \
   -e FABRIC_CA_SERVER_CA_CERTFILE=/etc/hyperledger/fabric-ca-server/ca/${certfile} \
   -e FABRIC_CA_SERVER_DB_TLS_ENABLED=false \
   -e FABRIC_CA_SERVER_LDAP_ENABLED=false \
   -v ${host_base_dir}/ca:/etc/hyperledger/fabric-ca-server/ca \
   -v ${fabric_ca_server_home}:/etc/hyperledger/fabric-ca-server-home \
   hyperledger/fabric-ca:${fabric_version} \
   fabric-ca-server start -b admin2:admin1234
 ```
 1. ```./run-ca.sh ca1 7054 peer org1 false $CA_TAG```
 2. ```./run-ca.sh ca2 8054 peer org2 false $CA_TAG```