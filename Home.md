Brainstorm:

Looks like a stripped down version of [Kademelia](http://www.scs.stanford.edu/~dm/home/papers/kpos.pdf) would work. We wouldn't need all the Kademelia rpcs. STORE or FIND-VALUE can be dropped just PING and FIND-NODE are needed. Ping could include verification.

A new rpc, INTRODUCE, may be necessary for NAT hole punching.

There is something called KAD ICE (go library?). ICE is a NAT thing, it has it's own RFC.

TLS and/or DTLS look like acceptable transport options.

It would be real nice if we could be agnostic of low level transport. Perhaps wrawl could even work over BLE, NFC, USPS.

Wrawl nodes should be able to proxy for each other. This means a node id might have multiple valid addresses. This gets us around firewalls across transport type boundaries such as IPV6 to BLE.

If Wrawl nodes can proxy for each other, how do we prevent cyclical proxies?

[Discover](https://github.com/tristanls/discover) is a js library with many similarities to wrawl.

[Kademlia implementation in js](https://github.com/nikhilm/kademlia)

[js-libp2p-swarm](https://github.com/libp2p/js-libp2p-swarm) abstracts transport.

[https://github.com/libp2p/interface-connection](https://github.com/libp2p/interface-connection)

Look through [awesome-peer-to-peer](https://github.com/kgryte/awesome-peer-to-peer) to see if wrawl already exists by a different name.

Similar: [https://github.com/cjdelisle/cjdns](https://github.com/cjdelisle/cjdns) [https://en.wikipedia.org/wiki/Cjdns](https://en.wikipedia.org/wiki/Cjdns)