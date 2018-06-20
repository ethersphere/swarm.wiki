## Install Swarm with the new experimental network code

Follow the installation instructions from the Swarm user manual: http://swarm-guide.readthedocs.io/en/docs-overhaul/installation.html to set up the go environment.

However, get the code from our `ethersphere` fork, and checkout the `swarm-network-rewrite` branch:
```
git clone https://github.com/ethersphere/go-ethereum
cd go-ethereum
git checkout swarm-network-rewrite
```

Otherwise just follow the guide and install `swarm` and `geth`

## Connect to the Swarm cluster

Follow the instructions again from the swarm user manual (http://swarm-guide.readthedocs.io/en/docs-overhaul/gettingstarted.html), but launch swarm with the following command:

```
swarm --bzzaccount $BZZKEY --debug --bootnodes enode://e5c6f9215c919a5450a7b8c14c22535607b69f2c8e1e7f6f430cb25d7a2c27cd1df4c4f18ad7c1d7e5162e271ffcd3f20b1a1467fb6e790e7d727f3b2193de97@52.232.7.187:30399 --password path/to/password --verbosity 4 
```

You can choose a bootnode freely from this list:
https://gist.github.com/homotopycolimit/db446fa3269a199762e67b2ca037dbeb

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
