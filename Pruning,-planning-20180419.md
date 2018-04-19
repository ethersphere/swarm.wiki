The current pruning implementation promotes network volatility with smaller numbers of nodes:

If A prunes B, but B needs A to stay healthy, it will immediately reconnect. Upon doing so, that connection will be the newer, leading A to prune the now-oldest connection C, which may commence to behave similarly.

Even if one were to prevent B from connecting to A again for a period of time, B would try to connect to another node C, which in turn will keep B on the expense of pruning D, and so on.

----

Furthermore, sacrificing existing connections for new ones is an open invitation to DoS. 

----

The purpose of pruning is to enable naïve nodes to enter the network. But it is not desirable behavior to disconnect older connections _just because they are old_. The solution should accommodate both loyalty and solidarity with new nodes.

----

Instead, we keep three limitation parameters:

- minBinSize
    the minimum number of nodes needed for operation. If we don't have this number of nodes in a bin, we will always try to connect to known peers in that bin.
- pruneMaxSize
    the maximum number of permanent connections. Any additional peers that connect will be:
        1. passed relevant peers
        2. disconnected
        3. prevented from connecting again within a certain time period
- connMaxSize
    will reject any connection (not start up any protocols)

The minBinSize should be a constant number across all bins. Together with `minProxBinSize` (the required minimum cardinality of the fully connected nearest neighbourhood), it should be set so that `minBinSize < 2^(depth-bin)`.

The `connMaxSize` parameter should depend on network resources, while `prumeMaxSize` should take network size heuristics that makes sure that the node can cater for an expected number of connections under normal operation (this needs elaboration). For instance, `pruneMaxSize_i > 2*minBinSize_i` and `pruneMaxSize_i > 2*minBinSize` 