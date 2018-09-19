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

 `regtest=1`

 `port=9002`

 `rpcuser=user`

 `rpcpassword=pass`

 `rpcport=9001`

 `rpcbind=0.0.0.0`

 `rpcallowip=::/0`

 `discover=0`

 `server=1`

 `txindex=1`

 `rpcssl=0`

 `#addnode=127.0.0.1:18002`

 `#addnode=127.0.0.1:18003`


