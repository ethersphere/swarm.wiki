# Swarm Standup minutes - 10 November 2017

Hi to all,

Here are some of the issues we highlighted during today's Swarm standup, that we should work on and improve in the future:

1. Approval process when merging to ethereum/go-ethereum: Do we need one reviewer or two reviewers per PR? Once approved, PRs will be merged by go-ethereum team, but it is up to us to define if we want one or two reviewers for Swarm code (according to @fjl).

2. Deployment process: It'd be nice if we have an easy way to deploy and release from master (probably best to deploy from ethersphere/master, rather than go-ethereum/master, as we have control over it). I will work on this, as part of the test cluster setup that is underway (together with Aron), but we should probably address point 3 in the meantime.

3. Outstanding branches and PRs: Situation currently is a bit confusing with regard to fixing bugs - it is not clear which branch new PRs should be based on. We have a few outstanding PRs and branches:

| link                                                | title                                                                                        | opened      | branches                                                                           | notes |
|-----------------------------------------------------|----------------------------------------------------------------------------------------------|-------------|------------------------------------------------------------------------------------|-------|
| ethereum go-ethereum repo                           |                                                                                              |             |                                                                                    |       |
| https://github.com/ethereum/go-ethereum/pull/15427  | swarm/storage: Fix chunk overwrite on store restart #15427                                   | 5 days ago  | ethereum:master from ethersphere:dbstore-fix                                       |       |
| https://github.com/ethereum/go-ethereum/pull/15329  | swarm/api: bug fix exact match for manifest #15329                                           | 23 days ago | ethereum:master from holisticode:exact-match-fix                                   |       |
| https://github.com/ethereum/go-ethereum/pull/15207  | P2p simulation mocker #15207                                                                 | 27 Sep 2017 | ethereum:master from holisticode:p2p-simulation-mocker                             |       |
| https://github.com/ethereum/go-ethereum/pull/15198  | p2p/simulations: Various fixes #15198                                                        | 25 Sep 2017 | ethereum:master from ethersphere:p2p-simulations-fixes                             |       |
| https://github.com/ethereum/go-ethereum/pull/3780   | swarm sync fixes #3780                                                                       | 13 Mar 2017 | ethereum:master from ethersphere:swarm-db-sync-fix-tests                           |       |
|                                                     |                                                                                              |             |                                                                                    |       |
| ethersphere go-ethereum repo                        |                                                                                              |             |                                                                                    |       |
| https://github.com/ethersphere/go-ethereum/pull/132 | swarm: Binary fix #132                                                                       | 16 days ago | ethersphere:swarm-network-rewrite from ethersphere:swarm-binary-fix                |       |
| https://github.com/ethersphere/go-ethereum/pull/126 | pss/network tests: increase unix socket buffer size ; increase subscription buffer size #126 | 29 days ago | ethersphere:pss-networktest from nonsense:pss-networktest-tcp-and-unix-buffer-size |       |
| https://github.com/ethersphere/go-ethereum/pull/120 | swarm network layer rewrite phase 1 - connectivity #120                                      | 18 Sep 2017 | ethersphere:p2p-simulations from ethersphere:network-testing-framework-kademlia    |       |
		
apart from getting all PRs towards ethereum:master merged, we have a bunch of branches, that should be also be merged to ethereum:master:
				
* ethersphere:swarm-network-rewrite				

* ethersphere:pss-networktest				

* ethersphere:p2p-simulations				

We seem to be introducing code changes in different ways:

* Some PRs go to master on ethereum/go-ethereum

* Some PRs go to different branches on ethersphere/go-ethereum , but not to master.

In my opinion we should prioritise all outstanding branches and PRs and move to a system where we have all latest Swarm code under ethersphere/go-ethereum master and gradually push code and sync to ethereum/go-ethereum.

I suggest we all think about 1, 2 and 3, and come up with a set of guidelines that we agree on during next standup?

Thanks,

Anton
