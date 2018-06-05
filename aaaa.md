https://blog.theloop.co.kr/2017/03/15/%EB%B8%94%EB%A1%9D%EC%B2%B4%EC%9D%B8-%EA%B8%B0%EC%88%A0-%EA%B0%9C%EC%9A%94/
https://www.slideshare.net/bumkyuleea/pow-97011423

[TCL_BPS : 2018.06.05 ... 진행한 아주 거친 스크립트]
 
 
<사전준비>
vi run-orderer.sh :  blockchain .> ubuntu  그룹정보를 로그인한 그룹정보로 변경해야 함.
tcl_bps/provision_script/generated
crypto 생성
 
<webconsole 붙이기>
인증서만 있으면 되는 것이기 때문에 ... client에 필요한 것만 가져와서 구성함.
기존것 복사
 ../webconsole/network-profiles / cp-rf channel_11_perm/ channel_local
cd channel_local
아래 4개의 파일은 삭제
channel_local> rm -rf adminCerts
    rm -rf key
    rm -rf tlsCerts
    rm -rf channel.tx

 
channel_local> cd network
network>rm -rf aaa.tar
rm -rf copy 
 
network >channel-artifacts> rm challen.tx 
network > crypto-conig> rm -rf *
copy ... 폴더
network > channel-artifacts > cp ~/Desktop/work/dev/tcl_bps/provision_script_generate/channel.tx ./
network > crypto-conig > cp ~/Desktop/work/dev/tcl_bps/provision_script_generate/crypto-config/* ./
network > ./copyForClientTool.sh
 copy라는 폴더가 생성되고... 현재까지 삭제한 파일들이 생성됨.
 
webconsole/network-profiles/channel_local > 
 setting.json
  기본적으로 member계정이 올라가야 하며, 가입이 되어야 함.
  Admin에 하나 존재함. (crypto-config 채널을 올릴때 필요)
  registrar : 어디 CA가서 등록을 하겠는가. CA의 admin과 PWD => 설정은 ... CAS/ 비밀번호 그대로 생성(run-cas... 파일) .
 channelConfig.json
  execute_configtxgen.sh  ... 채널 정의
  url : 127.0.0.1로 변경
 enPolicy.json 파일 변경해야 함.
  chaincode 올렸을때 규칙.
  org1, org2 중의 하나에 sign받으면 통과시켜라.
 
webconsole > vi .env
127.0,0.1:4500/channel
 Channel > Join Channel  클릭하여 조인함.
 
goLang .. zip으로 북어서 올림.
 Node.js는 initiate 는 느린듯...

<WebStorm>
Express ... 
swagger ... API 설계

Q: 채널목록을 확인할 수 있는 방법 
 127.0.0.1:5914 > 채널을 생성하면 CouchDB에 추가됨.  
 API도 있음.
  
웹콘솔 : http://13.125.176.69:4500/
