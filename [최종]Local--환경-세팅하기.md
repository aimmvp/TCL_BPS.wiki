
1. source clone from Gogs
```
cd ~/project
git clone -b tclbps http://tclbps.uze.kr:3000/bps/tcl_bps.git
git clone -b tclbps http://tclbps.uze.kr:3000/bps/webconsole.git
```

2. [TCL_BPS]start Fabric Network
```
cd ~/project/tcl_bps/generated
./execute_cryptogen.sh
./execute_configtxgen.sh
cd ../
./startAllFabricNetwork.sh
```

3. [WEBCONSOLE]
```
cd ~/project/webconsole
npm install
./
./deleteWebconsole.sh
./copyTxFromTclBps.sh
pm2 restart app
```