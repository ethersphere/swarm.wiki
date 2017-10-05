# PSS roadmap

## remaining for POC3

* successful inproc node tests
* exhaustive handshake tests
* comprehensive API documentation
* tutorials

## feature set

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

| Description                   |prt|hsh|clt|mbx|
|-------------------------------|---|---|---|---|
| Mainframe (chatroom)          |   |   |   | X |
| "Telegram for pss"            |   | X | X |   |
| Mist messenger chat prototype |   |   | X |   |
| irc                           |   |   |   |   |
| secure curses terminal IM     |   |   |   |   | 

## future concepts

| Descirption                   |   |   |   |   |
|-------------------------------|---|---|---|---|
| certified delivery            |   |   |   |   | 
| guaranteed delivery           |   |   |   |   |
| aggregation                   |   |   |   |   |
| resource updates              |   |   |   |   |
| crash proofs                  |   |   |   |   |
| pot db protocols              |   |   |   |   |

[1]: https://github.com/ethereum/EIPs/issues/725