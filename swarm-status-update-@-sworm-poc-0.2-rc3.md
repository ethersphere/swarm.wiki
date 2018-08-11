# This page is out of date
please see https://swarm.ethereum.org for the current Swarm homepage


----



Following up on [the initial POC 0.2 announcement](https://github.com/ethersphere/go-ethereum/wiki/sworm---swarm-poc-0.2), status update on swarm is long overdue.

## Team, partners, allies and community halo

Swarm development is speeding up thanks to our new team members as well as more and more help from the community.

Nick Johnson (arachnid) joined the dream team a month ago. His efforts will be mainly dedicated to swarm. Aron Fischer also joined Ethersphere to work on web3. He will be leading the academic wing of our R&D efforts (orange paper series and the orange lounge research group sessions) as well as taking care of the suite of scripted scenarios for the network testing. 

Our vision of building interplanetary decentralised web3 infrastructure is an ambitious one. As our team are working out the technical foundations we keep publishing the ideas in a series of orange papers (technical research papers coloured by bleeding edge innovation). We also benefit from the foundation committing to allocating more resources to projects building decentralised base layer infrastructure for the third web, such as whisper and swarm so further expansion of our team is on the horizon. 

Swarm and web3 profits from synergising entanglements, i.e., collaborative partnerships with other teams and projects in the space. This ranges from open source contributors and volunteer research group participants to companies and projects with overlapping objectives (IPFS, bigchaindb, Jaak, etc).

We would like to thank the community for their continued support in our vision. Special thanks to those that gave us feedback on [the orange papers](http://swarm-gateways.net/bzz:/swarm/#the-thsph-orange-paper-series). 

## Code status and roadmap

The latest sprint identified and fixed various inefficiencies, edge-cases, and well... blatant bugs (in the chunker, uploader, connection manager as well as syncronisation). Some of these fixes just cover up the need for complete refactoring which is subsumed under the core tracks of our [tentative roadmap](https://github.com/ethereum/go-ethereum/wiki/swarm-roadmap). 

We are currently at sworm POC 0.2 rc3. In this context of prealpha software 'rc' is more adequately read as 'rewritten codebase' :)
This releasoid is an important milestone in the life of the project as it runs the first (meant-to-be)reliable fully featured MVP on an actual testnet. [Install instructions](https://gist.github.com/zelig/ebe6b907d6483ef69d19). 

### Network testing and the testnet.

Since the last update we ran many basic network tests on a private toy network using a [rudimentary testing framework](https://gist.github.com/zelig/b00d7307ba777543091a105233c94b63#file-swarm-e2e-md) allowing for scripted scenarios. 
As we proceed with algorithmic improvements and various funky features (see [roadmap](https://github.com/ethereum/go-ethereum/wiki/swarm-roadmap)) as part of the [coming  POC series](https://github.com/ethereum/go-ethereum/wiki/swarm---POC-series), it is imperative we always check network behaviour in various scenarios in a repeatable way and have reliable benchmarks for multiple scales. 
A suite of network tests is a crucial feature we will need throughout the next phase of development. 

This work is being continued, Nick has done a great job creating docker deployment on Azure, which enables a much more streamlined way of managing cloud clusters. Aron will start looking into creating an extensive suite of network tests and benchmarks as scripted scenarios. Actual benchmark targets will be specified on the roadmap once we come up with the appropriate set of target OKRs.

We are ready to open up the network to developers who are keen to help us with testing. A reasonable assumption to be able to download what you upload requires relative stability of participating nodes. Since the network uses no long-term incentives right now, 
we pledge those community members who could commit to a relatively stable set of nodes to join, of course we have no way to enforce this, but your swarm experience might depend on it.  

### ENS integration

Nick accomplished a feat: he dreamt up, spec-ed out and implemented a DNS compatible [Ethereum Name Service (ENS)](https://github.com/arachnid/ens/). Among other things, the system is capable of serving as a name resolver to content addresses (much like DNS on www). Nick [authored an ERC on ENS](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-XXX.md), integrated community feedback, implemented [registrar and resolver contracts]() in solidity and wrote the [go native bindings](https://github.com/ethereum/go-ethereum/tree/swarm/swarm/services/ens/ens.go) for it using abigen.

Sworm now comes with an integrated support for ENS via an open registrar predeployed on the testnet. Name resolution has long been a working feature, however, now the system is finally serious. The predeployed ENS contract can be  configured to any custom registrar. You will hear about this and ENS governance on devcon 2.

### Merge into main repo

The forthcoming RC4 is a the target release that gets merged into the main go-ethereum repository's   development branch. After adapting our code to [Felix's new ethclient backend](http://twurst.com/articles/geth-1.5-api.html) (rpc client implementing the eth interface API), swarm can be run as a standalone daemon using your favourite eth client for blockchain access. 
The merge also means that my learned colleagues can no longer break swarm code by their PRs, and as a result the swarm team will be somewhat relieved from the never-ending git rebasing on top of the develop branch.

### Examples

#### Swarm file manager

Daniel Nagy and Igor Shadurin are working on adapting an open source js file manager to serve as a frontend for a swarm hosted virtual server described with a swarm manifest (efficiently retrievable routing table, FS directory tree, database index). A preview deployment is [available on the testnet](http://swarm-gateways.net/bzz:/filemanager.swarm/#/3f9a163ede6952c87f5fd1df173e2571e1ba01d7fe4e4542b067eca0b432b658/).

#### Photo album 

The distributed photo album was the first example of using swarm for dapps. It saw many improvements by Dani and Igor. The latest version is deployed as a [publicly accessible on the testnet](http://swarm-gateways.net/:bzz/album.swarm)


## POC roadmap 

The [roadmap for the forthcoming POC releases](https://github.com/ethereum/go-ethereum/wiki/swarm---POC-series) is being reviewed. 
  
## Projects

These projects build on swarm infrastructure, community contributions with ideas, suggestions are always welcome.

### Documentation

Our aim to consolidate documentation on swarm has been repeatedly delayed, but as public interest is growing we must address this by creating user and dapp-developer documentation on the bzz rpc/js api, the http api, using swarm in dapps minitutorial,  the config options, documenting command line options, as well as tester and contributor docs on
submitting bugreport, logging, debugging, testing.

### Decentralised Dropbox

The decentralised dropbox is the signature dapp and most likely be integrated into mist. This work has not been speced out and we solicit contributors to implement it.

### pss, bzz whispered or postal services on swarm

Swarm kademlia routing implements deterministic routing over a dynamic  an efficient address based messaging system. Such direct messaging using deterministic routing finds a series of applications

* swap payment network for payment channels  
* [crash proof of custody](http://swarm-gateways.net/bzz:/swarm/ethersphere/orange-papers/2/smash.pdf)
* p2p messaging and 'public chatroom' apps
* VOIP or webRTC signalling
* file transfer without saving

We are going to work  with Vlad (the author of C++ whisper) who joined the go team and started working on Whisper. The whisper spec and the code he works on can be used directly by swarm. By subsuming pss under the whisper API, we hope to arrive at a system covering the full spectrum of messaging systems with user configurable trade-off between anonymity and latency. Benefits of integration include potentially completely anonymous browsing and data retrieval for swarm on the one hand and the availability of deterministic routing (unicast, multicast and broadcast) with ensured storage and swap-incentivised forwarding without POW for spam protection for dapps.

We teamed up with Heiko Hess's brainbot to provide [the network layer for Raiden](https://github.com/raiden-network/raiden/milestone/7) (the ethereum lightning network of offchain payments). The third orange paper on payment channels on swap networks is in the making. 

### swatch 

The swatch project uses pss to broadcast camera input. We are looking into taking a js webRTC library that we can easily adapt to use swarm as communication backend. The goal is to live stream and archive devcon2 talks. Credit goes to  Bob Summerwill for this idea, community contributor [0mkara](https://github.com/0mkara) has started [research on this](https://gist.github.com/0mkara/04ad18d4798102d7aef4121de4a181c9).

### Git and github on swarm

Alex Beregszaszi aka [axic](https://github.com/) [implemented Mango](https://medium.com/@alexberegszaszi/mango-git-completely-decentralised-7aef8bcbcfe6), a decentralised gitter client using IPFS or swarm as its storage backend. Our ultimate goal is to have an ethereum web3 version of github. We solicit partners and collaborators for this project. 

### swarm db 

The swarm database project is targeting an important component of web apps, a scalable decentralised shared offchain database, serving as the equivalent of mysql in the old web LAMP stack. This will also be the basis for incentivised guaranteed communication services as well as the base infrastructure for [sword](https://gist.github.com/zelig/aa6eb43615e12d834d9f), swarm on-demand retrieval of ethereum state and blockchain data, offering a resource adaptive light client. More details on this project on devcon. 

### contract support

This project is mainly about adding source code verification support to geth using swarm as [contract info (source, abi, dev doc etc)](https://github.com/ethereum/solidity/pull/645) storage and revamp natspec support (security measure using natural language transaction confirmations generated from code smart comments). 

## swarm resources

* swarm landing page with link to orange papers http://swarm-gateways.net/bzz:/swarm/
* source https://github.com/ethereum/go-ethereum/tree/swarm
* toynet monitor http://146.185.130.117/
* public gateway http://swarm-gateways.net
* examples:
  * file manager (not ready): http://swarm-gateways.net/bzz:/filemanager/
  * photo album: http://swarm-gateways.net/bzz:/album/
