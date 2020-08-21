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

### 3. 示例代码
具体的chaincode源码，详见`fabric-samples/chaincode/chaincode_example02/go/chaincode_example02.go`，该文件主要实现了用户间转账操作。

```
# 实例化合约
peer chaincode instantiate -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C mychannel -n mycc -v 1.0 -c '{"Args":["init","a", "100", "b","200"]}' -P "AND ('Org1MSP.peer','Org2MSP.peer')"

# invoke合约上块
peer chaincode invoke -o orderer.example.com:7050 --tls true --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C mychannel -n mycc --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt --peerAddresses peer0.org2.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt -c '{"Args":["invoke","a","b","10"]}'
#'{"Args":["delete","a"]}'

# 查询合约
peer chaincode query -C mychannel -n mycc -c '{"Args":["query","a"]}'
```

> 为什么`invoke`和`query`操作，要在`peer chaincode XXX`和`{"Args":["XXX",...]}`同时指定XXX操作?

 这是因为`invoke`操作，涉及到状态更改，需要满足一定的背书策略，而`peer chaincode invoke ...`命令中的具体节点和证书，便是满足背书策略的节点，所以此处需要指定`invoke`操作，进行背书；而`query`操作，不涉及到状态更改，不需要背书策略；所以需要通过`peer chaincode XXX`区分`invoke`和`query`操作。<br/>

`{"Args":["XXX",...]}`中的XXX操作是chaincode中命名的函数，用来区分其内部invoke的函数，相关代码如下所示：
```go
func (t *SimpleChaincode) Invoke(stub shim.ChaincodeStubInterface) pb.Response {
	fmt.Println("ex02 Invoke")
	function, args := stub.GetFunctionAndParameters()
	if function == "invoke" {
		// Make payment of X units from A to B
		return t.invoke(stub, args)
	} else if function == "delete" {
		// Deletes an entity from its state
		return t.delete(stub, args)
	} else if function == "query" {
		// the old "Query" is now implemtned in invoke
		return t.query(stub, args)
	}

	return shim.Error("Invalid invoke function name. Expecting \"invoke\" \"delete\" \"query\"")
}
```
