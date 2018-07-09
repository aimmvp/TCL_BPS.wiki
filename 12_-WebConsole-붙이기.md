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
3. 인증파일/디렉터리 복사 & 불필요 파일 삭제
```
$ cd network-profile
$ cp -rf channel_11_perm/ channel_local
$ cd channel_local
$ rm -rf adminCerts/ key/ tlsCerts/ channel.tx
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
5. crypto & cert 관련 파일 생성 --> copy 디렉터리 생성
```
$ cd ~/project/webconsole/network-profile/channel_local/network
$ ./copyForClientTool.sh
$ cd ../
$ cp -rf ./network/copy/* ./
```
6. channl setting 정보 확인
 - ```webconsole/network-profile/channel_local/settings.json``` 확인 
   - 현재는 동일한 정보를 사용하여 수정할내용은 없음
   - registrar : org의 name, password 는 TCL_BPS/cas/run-ca.sh 에서 fabric-ca-server start 시에 입력
 - ```webconsole/network-profile/channel_local/channelConfig.json``` 수정
   - 서비스 실행 서버의 IP로 수정(169.59.90.135 --> 127.0.0.1 로 확인하면서 수정)
     ``` :%s/169.56.90.135/127.0.0.1/gc ```

7. 정책설정파일 
  ```
   webconsole/network-profile/channel_local/enPolicy.json
  ```

8. webconsole .env 파일 수정
  ```
  $ cd ~/project/webconsole
  $ vi .env
  ```
  CLIENT_DEFAULT_CHANNEL_NETWORK 수정

9. app.js 실행
  ```
  $ cd ~/project/webconsole
  $ node app.js
  ```
