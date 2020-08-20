## 智能合约（chaincode）

- 实现自己业务逻辑的一串代码

- 通过编译部署在区块链上

- 通过sdk或其他方式进行调用

- 它是与区块链账本的入口

fabric的智能合约分为：普通合约和系统合约

### 1. 普通合约

普通合约就是用户自己定义开发的合约，用于完成用户的业务需求，独立运行在自己的容器里

- 普通智能合约开发语言支持go，node,java
- 合约操作：install, instantiate and upgrade
- 普通智能合约是运行在docker里面的，而且此docker会自动生成和启动

```
# 启动容器
docker-compose -f docker-compose-cli.yaml -f docker-compose-couch.yaml start

# 查看容器
docker ps -a

# 进入容器
docker exec -it cli bash

# chaincode查询
peer chaincode query -C mychannel -n mycc -c '{"Args":["query","a"]}'

```

### 2. 系统合约

运行在peer节点中，和peer共享一个容器，而不是独立的容器中。
所有系统的智能合约不符合install, instantiate and upgrade这样的生命周期。

- Lifecycle System Chaincode (lscc) ：合约部署安装、实例化、升级等操作的请求
- Query System Chaincode (qscc) ：查询区块等操作的请求
- Configuration System Chaincode (cscc) ：创建联盟、添加组织等操作的请求
- Endorsement system chaincode (ESCC) 
- Validation system chaincode (VSCC)

…………
