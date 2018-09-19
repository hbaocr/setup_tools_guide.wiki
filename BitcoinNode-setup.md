## Docker pull ubuntu 16.04 env
`docker pull ubuntu:16.04`

## Run docker image and mapping data to outside path
`docker run -ti --name=bitcoinTestNode -v $(PWD):/home/dataBitcoin -p9000:9000 -p9001:9001 ubuntu:16.04 bash`
## Setup libs and tools for running image 
**In running docker image terminal**

`apt-get update`

`apt-get install -y tmux wget curl build-essential`

`wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash`

`source ~/.bashrc`

`nvm install v8`

`source ~/.bashrc`

`npm install -g pm2`

## Setup bitcoin.conf 

**file bitcoin.conf store in /home/dataBitcoin/dockershareData**

>  regtest=1

>  port=9002

>  rpcuser=user

>  rpcpassword=pass

>  rpcport=9001

>  rpcbind=0.0.0.0

>  rpcallowip=::/0

>  discover=0

>  server=1

>  txindex=1

>  rpcssl=0

>  #if you have the server already run, please add them by using the following config

>  #addnode=54.190.57.49:9002

>  #addnode=127.0.0.1:9003


## Download bitcoind from [https://bitcoincore.org](https://bitcoincore.org)

`cd /home/dataBitcoin/dockershareData`

`wget https://bitcoincore.org/bin/bitcoin-core-0.16.3/bitcoin-0.16.3-x86_64-linux-gnu.tar.gz`

`tar xvfz bitcoin-0.16.3-x86_64-linux-gnu.tar.gz`

`cp -rf bitcoin-0.16.3/* /usr/`

`which bitcoind`

## Run bitcoind with previous bitcoin.conf
[https://en.bitcoin.it/wiki/Running_Bitcoin](https://en.bitcoin.it/wiki/Running_Bitcoin)

**To test cmd**

`bitcoind -conf="${PWD}/bitcoin.conf" -datadir="${PWD}" -debug=1 -printtoconsole`

**Control + C to terminate test.Then create the the bash script to run.Create start.sh script**


> #!/bin/bash
> bitcoind -conf="${PWD}/bitcoin.conf" -datadir="${PWD}" -debug=1 -printtoconsole

**change mode to let it run**

`chmod +x start.sh`


## Run start.sh as service with pm2

`pm2 start start.sh`

## To check running service

**To check network is open or not**

`netstat -pant`

**To check bitcoin rpc service run or not. Run bitcoin-cli**

`bitcoin-cli -regtest -rpcconnect=127.0.0.1 -rpcport=9001 -rpcuser=user -rpcpassword=pass getblockchaininfo`

**To check peer info**

`bitcoin-cli -regtest -rpcconnect=127.0.0.1 -rpcport=9001 -rpcuser=user -rpcpassword=pass getpeerinfo`

**To gen addr**

`bitcoin-cli -regtest -rpcconnect=127.0.0.1 -rpcport=9001 -rpcuser=user -rpcpassword=pass getnewaddress`

**To generate new block**

`bitcoin-cli -regtest -rpcconnect=127.0.0.1 -rpcport=9001 -rpcuser=user -rpcpassword=pass generate 1`

**To get balance**

`bitcoin-cli -regtest -rpcconnect=127.0.0.1 -rpcport=9001 -rpcuser=user -rpcpassword=pass getbalance`

## For BitcoinQt for mac

* **Setup bitcoin core package as default. [bitcoin-0.16.3.tar.gz](https://bitcoincore.org/bin/bitcoin-core-0.16.3/bitcoin-0.16.3.tar.gz).**

* The Bitcoin-Qt application execution will in this path /Applications/Bitcoin-Qt.app/Contents/MacOS/Bitcoin-Qt

* Copy above bitcoin.conf to working folder (ex : /home/bitcoindata)

* Jump to folder where you store bitcoin.conf. Then create the bash script file startBitcoinQt.sh

> #!/bin/bash

> /Applications/Bitcoin-Qt.app/Contents/MacOS/Bitcoin-Qt -conf="${PWD}/bitcoin.conf" -datadir="${PWD}" -debug=1 -printtoconsole

* change mode 

 `chmod +x startBitcoinQt.sh`

* Do not directly run by default execution application. Run by this script startBitcoinQt.sh to start your stagging env

`./startBitcoinQt.sh`



