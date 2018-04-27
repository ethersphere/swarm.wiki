## Install Swarm with the new experimental network code

Follow the installation instructions from the Swarm user manual: https://swarm-guide.readthedocs.io/en/latest/installation.html#installation

However, get the code from our `ethersphere` fork, and checkout the `swarm-network-rewrite` branch:
```
git clone https://github.com/ethersphere/go-ethereum
cd go-ethereum
git checkout swarm-network-rewrite
```

Otherwise just follow the guide and install `swarm` and `geth`

## Connect to the Swarm open test cluster

Follow the instructions again from the swarm user manual (https://swarm-guide.readthedocs.io/en/latest/simpleuser.html), but launch swarm with the following command:
```
swarm --bzzaccount $BZZKEY --debug --bootnodes enode://867ba5f6ac80bec876454caa80c3d5b64579828bd434a972bd8155060cac36226ba6e4599d955591ebdd1b2670da13cbaba3878928f3cd23c55a4e469a927870@13.79.37.4:30399 --password /password --port 30399 --verbosity 4 --maxpeers 32 --httpaddr 0.0.0.0 --bzzport 8500
```