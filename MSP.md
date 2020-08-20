## Membership Service Providers (MSP)

证书的生成，是在fabric网络搭建之前，必须完成的

### 1. MSP的概念

- Msp是一套组件来指定用户执行某些操作的权限认证体系
- MSP需要设置在每个org，peer和order等等，这样就可以实现验证和签名操作
- MSP可以通过openssl, cryptogen, fabric-ca三种方式生成证书，推荐使用cryptogen
- 每个组织机构都有一个OrgMsp的id，且必须唯一

### 2. MSP的目录结构 
在`crypto-config`目录下，分为`peerOrganizations`和`ordererOrganizations`，其子目录`orgX.example.com`下，一般含有MSP目录，如下图：

![为Org3cli添加Orderer的host](https://github.com/Agzs/fabric-samples/blob/sample/wiki-Pictures/1564540127860.png)

> .pem和.crt是相同内容不同格式的文件

具体地，详细的目录如下：
- admincerts 目录，用来存放admin证书
- cacerts 目录，root ca的证书目录
- keystore 存放私钥的文件目录
- signcerts 存放该节点或角色的证书
- tlscacerts 可选tls根证书的目录，gRPCs通信
- intermediatecerts 目录，可选的中间CA的目录
- config.yaml 文件，可选的组织机构单元的配置文件
- crls 可选的撤销证书的目录url
- tlsintermediatecerts 可选tls中间证书的目录

### 3. MSP的特点

#### 3.1 基于x509证书格式

- X.509是定义公钥证书格式的一个标准

- .cer, .crt, .der 通常是二进制格式

- Pem-Base64编码的DER证书，包含在"-----BEGIN CERTIFICATE-----" and "-----END CERTIFICATE-----"

```
# X.509证书格式通过如下命令查看：
openssl x509 -in Admin\@org3.example.com-cert.pem -noout -text

# 签发机构证书 被签发机构证书
openssl verify -CAfile ca.org3.example.com-cert.pem Admin\@org3.example.com-cert.pem

```

#### 3.2 仅支持ECDSA (椭圆曲线数字签名算法)

#### 3.3 Docker-compose文件里面需要映射msp目录

以`docker-compose-cli.yaml`为例，`cli`字段下的`volumes`相关属性表示了映射目录，如下所示：
```
    volumes:
        # 本地目录: docker目录
        - /var/run/:/host/var/run/
        - ./../chaincode/:/opt/gopath/src/github.com/chaincode
        - ./crypto-config:/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/
        - ./scripts:/opt/gopath/src/github.com/hyperledger/fabric/peer/scripts/
        - ./channel-artifacts:/opt/gopath/src/github.com/hyperledger/fabric/peer/channel-artifacts
```

#### 3.4 在fabric启动的时候会对证书做校验

