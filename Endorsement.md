## 背书（endorsement）

- 背书: 在提交tx之前，进行签名的过程，上块的所有操作都需要进行背书。
- 背书节点: 进行背书的节点
- 背书策略: 背书的规则

### 1. 背书策略（policy）

- 系统级别的策略  --> 系统channel和chaincodes
- Chaincode级别的策略 --> 普通channel和chaincodes
- Key级别的策略（较少用）--> key-value数据库

#### 1.1 系统级别的策略  
```
‘Org1.admin’: Org1MSP的admin

‘Org1.member’: Org1MSP的任一成员

‘Org1.client’:  Org1MSP的任一client

‘Org1.peer’:  Org1MSP的任一peer节点
```

```
OR('Org1.member', 'Org2.member')

AND('Org1.member', 'Org2.member', 'Org3.member')

OR(AND('Org1.member', 'Org2.member'), AND('Org1.member', 'Org3.member'), AND('Org2.member', 'Org3.member'))

OutOf(2, 'Org1.member', 'Org2.member', 'Org3.member')
```

#### 1.2 Chaincode级别的策略 