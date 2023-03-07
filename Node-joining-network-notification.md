# Node joining network notification

This document describes proposal of new event broadcasted through network, which will notify other yagna daemons, that new Node joined. Each module in yagna will be able to listen for this event and react to it. This will allow us to implement new functionalities including Agreement permissions propagation.

## Currently existing mechanism

### Offers propagation

To propagate Offers in p2p manner, Yagna Nodes are using concept of local neighborhood. Each Node have set of neighbors and relay Server is responsible for managing and returning information about neighborhoods. Neighborhood is only virtual, it has nothing to do with network topology and is computed based on hamming distance between NodeIds.

Each Node sends subset of Offer ids known to him in random intervals. This subset always includes all his Offers and some part of Offers collected from other Nodes. Node receiving broadcasts checks if he saw Offer id before and if he didn't than:
- He asks other Nodes for Offer details
- Rebroadcasts Offer id to his neighborhood

Offers are propagated by other occasions as well, like when Offer is first time subscribed on the market.

As you can see, new Offer will be propagated to entire network, but old Offers will stop being propagated in the local neighborhood.

### Drawbacks of propagation

In this mechanism there is tradeoff between amount of unnecessary data sent through network and mean time, after which Requestor will get any Offer. We can regulate this by changing mean random broadcast time.
But there is another problem related to neighborhood. To avoid making to many requests on relay, neighborhood is cached on yagna Node and cache is invalidated every few minutes. New Node joining network is invisible to other neighbors until cache timeout elapses.

So the mean time, when Requestor gets Offers depends on configuration of these to value on other Nodes in the network and the size of the network.

### `NewNeighbor` notification

To improve mean Offer receiving time on Requestor side, notification mechanism was introduced. After Node joins the network it immediately sends `NewNeighbor` message to all neighbor Nodes. Market and net module of yagna daemon is listening for these broadcasts and does 2 things on receiving:
- Invalidates neighborhood cache, so next broadcast will query relay for neighbors
- Sends random subset of Offers known to this Node (in the same way as in cyclic broadcast case)

This way Requestor receives Offers very fast and cyclic broadcast interval and cache invalidation could be made bigger, making network traffic smaller.

## Mechanism proposed

We could extend the same mechanism to make generic functionality for notifying, that Node appeared in the network.
It would be enough to implement propagation mechanism like Offers broadcasting described.

### Problems and challenges

- This mechanism is rather optimization, because of it's unreliable nature. Broadcasts can be lost and yagna Node should still function properly, no code should depend on it.
- We need to keep track of Nodes that appeared lately in the network to have stop condition for propagation, otherwise we will spam the network. There is a question how long we should keep Nodes registry (What in case when Node is shutdown few times in row?)
- How should we handle lost network connection? This mechanism assumes, that we send message only on start, but maybe we should do this after we lost connection.
- We will have scaling problems when network will grow. Offers broadcasting will for sure be replaced somehow, when sharding will be implemented. I don't have idea how to replace this mechanism.


### Additional network traffic

We need to evaluate if it is worth to add additional network traffic, that most of the Nodes won't use anyway.
My estimation is that we shouldn't add much less than Offers broadcasting causes, because Provider joining network is always subscribing Offers on the beginning.
This event will be rather more lightweight, than broadcasts. It could contain our default NodeId and all secondary ids.

## Agreement Permissions case

There are 2 problems to solve:
- Sharing ACL list between Nodes for Agreement
- Synchronizing all the data for Agreement (Activities, Payments etc)

Each Node having ACL list for any Agreement should track `NodeJoined` (name??) notifications.
When receiving notification for Node on one of his list, he should send `AgreementSync` (name??) message to this Node.
It is up to receiver to decide, if he wants to synchronize his state (or part of it??).

### Problems and challenges

- If we want to propagate anything, we need to know NodeIds. That means that ACL list should include NodeIds. This may limit access methods, which we can implement.
- This can be only optimization mechanism. Nodes having ACL list should try repeatedly notify all other `grantees`. If `NodeJoined` will be missed, Node will have long time, before he gets synchronization.
    - After we notified Node, we don't have to spam him anymore, because he will always keep ACL information
    - If ACL changes we need notification
    - Node having Agreement Permissions assigned should be later responsible for synchronizing state (after he was notified for the first time)

