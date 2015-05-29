# Bootstrap Server

![Bootstrap Server](https://github.com/rmatil/p2pfs-bootstrap-server/wiki/images/bootstrap-server.png)

## Joining of the P2P network

The bootstrap server maintains a list of IP address-port-pairs connected to the P2P network with their time of joining. As soon as a peer wants to join the network, he requests the list of currently connected peers by sending a `GET` request to `/ip-addresses`. The peer will connect to the first peer which is responding. If no peer does respond, he will fail to join the network. If no peer is registered already, the joining peer will then start the filesystem as first peer. In each case, the peer will send its own IP address-port-pair to the server and the date (and time) of joining is saved along with the sent data.


## Leaving the P2P network
As soon as a peer wants to leave the network, he removes his IP address-port-pair from the list to prevent other joining peers to connect to himself.

## Maintaining

A simple mechanism is built in to maintain IP addresses which are connected to the P2P network: 

Each time, a new peer will attempt to push or remove its IP address, a check is made to scan for IP addresses 
of which their time-to-live is expired. These addresses will then be removed from the list. 
In case of churn (i.e. a peer crashes and could not remove its IP address-port pair), the time-to-live will eventually lead to a removal of the peers connection information. 