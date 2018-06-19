1. Web Console Source clone
```
$ cd ~/project
$ git clone http://ec2-13-125-176-69.ap-northeast-2.compute.amazonaws.com:3000/bps/webconsole.git
```
2. install npm package 
```
$ cd ~/project/webconsole
$ npm install
```
3. 인증파일/디렉토리 복사 & 불필요 파일 삭제
```
$ cd network-profile
$ cp -rf channel_11_perm/ channel_local
$ cd channel_local
$ rm -rf adminCerts/ tlsCerts/ channel.tx
$ cd network
$ rm -rf aaa.tar copy/
$ cd channel-artifacts
$ rm -rf channel.tx
$ cd ../crypto-config
$ rm -rf *
```
4. FabricNetwork 에서 인증파일 복사
```
$ cd ~/project/webconsole/network-profile/channel_local/network/channel-artifacts
$ cp ~/project/TCL_BPS/generated/channel.tx .
$ cd ../crypto-config
$ cp -rf ~/project/TCL_BPS/generated/crypto-config/* .
```







network > ./copyForClientTool.sh copy라는 폴더가 생성되고... 현재까지 삭제한 파일들이 생성됨.
2. 인증서를 붙이기 위해서 불필요한 파일 삭제
```

```