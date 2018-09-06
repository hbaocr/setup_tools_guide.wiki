# Optional Install useful libs and tools
[Optional helpful tools](https://github.com/hbaocr/setup_tools_guide/wiki/Ubuntu-useful-tools-and-Libs-setup)

# Install docker and docker composer
[docker install help](https://github.com/hbaocr/setup_tools_guide/wiki/Setup-Docker)

# Install Go
[Go lang setup help](https://github.com/hbaocr/setup_tools_guide/wiki/Setup-Go) 

# Install NodeJs
[NodeJS setup help](https://github.com/hbaocr/setup_tools_guide/wiki/Setup-NVM-and-NodeJs)

# Install Hyperledger Fabric prerequisite

## Download the released Docker images for Hyperledger Fabric 1.2.0

`$ curl -sSL https://goo.gl/6wtTN5 | bash -s 1.2.0`

or

`$ curl -sSL http://bit.ly/2ysbOFE | bash -s 1.2.0`

To see what docker images you are already successful to download

`$ docker images`

## Run example build your first network (byfn.sh)

**To have the "Hyperledger Fabric sample code"**

`$ git clone https://github.com/hyperledger/fabric-samples.git`

`$ cd fabric-samples/first-network`

**To generates all of the certificates and keys for all our various network entities, including the genesis block used to bootstrap the ordering service and a collection of configuration transactions required to create a channel.**

`$ ./byfn.sh -m generate`

**To start the network with the following command:**

`$ ./byfn.sh -m up`

**Logs will appear in the command line, showing containers being launched, channels being created and joined, chaincode being installed, instantiated, and invoked on all the peers, as well as various transaction logs.**

Do **Control+C** to exit the current execution

Then, run the following command to kill your containers, remove the crypto material and four artifacts, and delete the chaincode images from your Docker Registry

`$ ./byfn.sh -m down`

**Troubleshooting Note:** 
If you have difficulties with the two previous commands and you suspect that your Docker images may be at fault, you can start back from scratch, which will delete and untag the Docker images.

`$ docker rmi -f $(docker images -q)`

Once you run this command, return to the Installing Hyperledger Fabric Docker Images and Binaries page, at the beginning of this section.


[To see more details about this example here](https://hyperledger-fabric.readthedocs.io/en/latest/write_first_app.html)

