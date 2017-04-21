([What is PSS?](https://gist.github.com/zelig/d52dab6a4509125f842bbd0dce1e9440))

Collection of contributed usecases for development of the PSS protocol and the PSS RPC API.

Please feel free to add your project and fill in your requirements. 

### Status / Basi PSS messenger (example)

- subscription to notifications of when a certain peer comes online and goes offline
- join/leave chat rooms (topic subscriptions?)
- ability to specify only partial destination address unencrypted with intended beneficiary revealed on when addressee decrypts the message 
- 

### Raiden

* subscription to peers (connections up and down) with custom handshake-like info
* receive: subscription to requests 
* send: send request to particular peer 

### Golem

* potentially ephemeral secure /file transfer from anonymous sender to nodes

### Message preservation 

Implicit persistance (mailbox) service 
messages sent to destination but stuck are preserved

Message is held at the peers that cannot pass to fully specified peer:
* destination underspecified recipient and no route to any node closer than self
* destination to specified offline peer msgs



