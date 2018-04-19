We keep three limitation parameters:

- minBinSize
    the minimum number of nodes needed for operation. If we don't have this number of nodes in a bin, we will always try to connect to known peers in that bin.
- pruneMaxSize
    the maximum number of permanent connections. Any additional peers that connect will be:
        1. passed relevant peers
        2. disconnected
        3. prevented from connecting again within a certain time period
- connMaxSize
    will reject any connection (not start up any protocols)

The minBinSize should be a constant number across all bins.
The *MaxSize paramters should depend on the bin. One suggestion for the `pruneMaxSize` is `2^(depth-bin)`, but not less than `minBinsize*2`