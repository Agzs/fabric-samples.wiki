## Orderer service


Orderer service 对节点收到的tx进行排序，并通过共识算法分发给各个节点

orderer admin可以维护联盟的信息，联盟的信息保存在orderer的system channel 中


order service 上块处理过程，分为三个阶段
1、客户端将请求发送给peer节点，peer节点进行背书，将背书后的提案返回给客户端。

2、此阶段客户端将背书提案的tx提交给order节点，order会根据tx排序并打包成区块。

3、此阶段将打包好的区块分发到连接到order的peer节点，并非所有的peer都必须链接到order，peer之间共享账本可以通过gossip方式进行区块共享传递。每一个peer独立的对接收到区块做校验，来验证是否正确的背书，如果验证不通过，但是不会更新world state


orderer service的实现

solo 模式
单节点此种方式使用于测试开发环境，因为此种方式无法提高系统的吞吐量，同时无法与order节点之间进行容错。

kafka模式
kafka也是一种cft容错的一种基于zk实现leader-folower模式。kafka半去中心化。

对于一个智能合约的开发者来说，order的实现是透明的。
