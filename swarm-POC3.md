## Install Swarm with the new experimental network code

Follow the installation instructions from the Swarm user manual: http://swarm-guide.readthedocs.io/en/docs-overhaul/installation.html to set up the go environment.

However, get the code from our `ethersphere` fork, and checkout the `swarm-network-rewrite` branch:
```
git clone https://github.com/ethersphere/go-ethereum
cd go-ethereum
git checkout swarm-network-rewrite
```

Otherwise just follow the guide and install `swarm` and `geth`

## Connect to the Swarm open test cluster

Follow the instructions again from the swarm user manual (http://swarm-guide.readthedocs.io/en/docs-overhaul/gettingstarted.html), but launch swarm with the following command:

```
swarm --bzzaccount $BZZKEY --debug --bootnodes enode://867ba5f6ac80bec876454caa80c3d5b64579828bd434a972bd8155060cac36226ba6e4599d955591ebdd1b2670da13cbaba3878928f3cd23c55a4e469a927870@13.79.37.4:30399 --password path/to/password --verbosity 4 
```

## Public gateway

http://open.swarm-gateways.net/

## New POC3 documentation WIP

http://swarm-docs.s3-eu-west-1.amazonaws.com/index.html

## Caveats

POC3 series is not backward compatible. Old swarm clients will not be able to join and all no old content is preserved or carried over to the new network.

Since POC3 changes the hash algorithm used, already registered ENS content hashes no longer work even if you upload exactly the same assets. If you upload new content and register the resulting hash, domain name resolution will work.

Alpha software and release candidate warnings apply. 

## Reporting bugs 

http://swarm-docs.s3-eu-west-1.amazonaws.com/introduction.html#reporting-a-bug-and-contributing
