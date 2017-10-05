# PSS roadmap

## remaining work for POC3

* successful inproc node tests
* exhaustive handshake tests
* comprehensive API documentation
* tutorials

## feature set

Feature set for imminent development. 

Dependencies:
* `sw3` = swap, swear, swindle
* `kad` = kademlia
* `rup` = resource updates
* `sim` = simulation framework

| description                 |sw3|pot|kad|rup|sim|target|
|-----------------------------|---|---|---|---|---|------|
| mailbox                     |(X)|   |   | X |   |      |
| multicast routing           |   |   | X |   |   |      |
| multiplex topics            |   |   |   |   |   |      |
| unencrypted messaging?      |   |   |   |   |   |      |
| message visualization       |   |   |   |   | X |      |
| adverse network scenario tst|   |   |   |   | X |      |
| [PKI][1]                    |(X)|   |   |   |   |      |
| Paper                       |   |   |   |   |   |      |
| test nodes in cluster       |   |   |   |   |   |      |
| incentivisation             | X |   |   |   |   |      |

## reference implementations

`pss` is at this stage best proven with concrete implementations that make use of the functionality, and expose shortcomings and weaknesses. 

This section should describe projects for which a satisfying feature set can be completed within a relatively short-term development period.

| Description                   |prt|hsh|clt|mbx|
|-------------------------------|---|---|---|---|
| Mainframe (chatroom)          |   |   |   | X |
| "Telegram for pss"            |   | X | X |   |
| Mist messenger chat prototype |   |   | X |   |
| irc                           |   |   |   |   |
| secure curses terminal IM     |   |   |   |   | 

## future concepts

This section outline high-level functionality to be supported by pss on the longer term.

TODO: elaborate topics

| Description                   |
|-------------------------------|
| certified delivery            | 
| guaranteed delivery           |
| aggregation                   |
| resource updates              |
| crash proofs                  |
| pot db protocols              |

[1]: https://github.com/ethereum/EIPs/issues/725