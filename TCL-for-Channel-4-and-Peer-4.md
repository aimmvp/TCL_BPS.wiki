[tcl_bps]
```
./execute_cryptogen.sh
./execute_configtxgen_all.sh
```
[webconsole]
* 불필요 파일 삭제
```
cd network-profile/channel_local
rm -rf adminCerts/ key/ tlsCerts/ network/copy network/channel-artifacts/*.tx network/crypto-config/* channel.tx
```

* channelConfig.json 수정

* directory 이름을 기준으로 이후 프로세스가 진행되므로, 경로명 주의
```
cp -rf channel_local channel0
cp -rf channel_local channel1
cp -rf channel_local channel2
cp -rf channel_local channel3
rm -rf channel_local
```

* 각 channel 별 경로에 들어가서 작업(channel0)
```
cp ~/project/tcl_bps/generated/channel0.tx network/channel-artifacts/channel.tx
cp -rf ~/project/tcl_bps/generated/crypto-config/* network/crypto-config/
```
* 각 channel 별 경로에 들어가서 작업(channel1)
```
cp ~/project/tcl_bps/generated/channel1.tx network/channel-artifacts/channel.tx
cp -rf ~/project/tcl_bps/generated/crypto-config/* network/crypto-config/
```
* channel_config.json 에서 channelName 수정
```
vi channelConfig.json
"channelName": "channel0" 으로 수정
```

* ```network/copyForClientTool.sh``` 수정
```
cp channel-artifacts/channel.tx copy/
-->
cp channel-artifacts/channel.tx copy/channel0.tx
```

* etc
```
./copyForClientTool.sh
cd ../
cp -rf ./network/copy/* .
mv channel0.tx channel.tx
```

*.env 수정
  - CLIENT_DEFAULT_CHANNEL_NETWORK=channel0 으로 수정
