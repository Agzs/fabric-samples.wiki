## Orderer service

- Orderer service 对节点收到的tx进行排序，并通过共识算法分发给各个节点

- orderer admin可以维护联盟的信息，联盟的信息保存在orderer的system channel 中

### 1. 交易处理流程
order service 上块处理过程，分为三个阶段：
- 客户端将请求发送给背书策略下的相关peer节点，peer节点进行背书，将背书后的提案返回给客户端
- 客户端收集到满足背书策略的背书提案后，将背书提案的tx提交给order节点，order会根据tx排序并打包成区块
- Orderer将打包好的区块分发给连接到orderer的peer节点

> 并非所有的peer都必须链接到order，peer之间共享账本可以通过gossip方式进行区块共享传递。每一个peer独立的校验接收到的区块，即验证区块是否正确的背书，如果验证不通过，不会更新world state

### 2. orderer service的实现
对于一个智能合约的开发者来说，order的实现是透明的。目前，fabric-v1.4.0支持solo和kafka，fabric-v1.4.1引入了raft，v1.4.2完成了迁移。

`fabric-samples/first-network/byfn.sh`文件默认`CONSENSUS_TYPE="solo"`，位于该文件493行，可以修改为`CONSENSUS_TYPE="kafka"`

#### 2.1 solo 模式
单节点此种方式使用于测试开发环境，因为此种方式无法提高系统的吞吐量，同时无法与order节点之间进行容错。

#### 2.2 kafka模式
kafka是一种cft容错的，一种基于zk实现leader-folower模式，kafka实际上是半去中心化

#### 2.3 raft模式
Raft是一种基于etcd的崩溃容错（CFT）排序服务。Raft遵循“领导者和追随者”模型，其中每个通道都会选举一个leader，而且它的决策会复制给追随者。和基于Kafka的排序服务相比，基于Raft的排序服务将变得更容易设置和管理，并且它的设计允许遍布全球的组织成为分散的排序服务贡献节点。
