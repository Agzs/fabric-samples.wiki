Fabric-ca


生成证书

Docker安装

源代码安装


fabric-ca 分为server和client

通过与server的交互可以是client，也可以是sdk，
同时server发布了一些列的rest接口，通过rest接口来交互

一个服务器可以包含多个CAs，每个CA可以代表一个
组织机构


Server数据存储支持db，ldap

Fabric-ca也可以配置中间ca

