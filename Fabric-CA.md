## Fabric-ca

MSP可以通过openssl, cryptogen, fabric-ca三种方式生成证书

fabric-ca可以为client, peer, orderer等节点生成证书, 也可以为节点或组织的Admin角色生成证书

### 1.fabric-ca相关概念

- fabric-ca 分为server和client，其中Server数据存储支持db和ldap，默认使用SQLlite数据库
- 与server的交互可以是client，也可以是sdk，同时server发布了一些rest接口，通过rest接口来交互
- 一个服务器可以包含多个CAs，每个CA可以代表一个组织机构，一般是一个组织机构一个CA服务器
- Fabric-ca也可以配置中间ca，即rootCA签发中间ca，然后中间ca进行往下签发

### 2. fabric-ca安装

[安装文档](https://github.com/Agzs/fabric-samples/wiki/CA%E5%AE%89%E8%A3%85)



