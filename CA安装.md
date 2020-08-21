## Fabric-CA安装

### 1. docker方式安装

1.1 编写`docker-compose-ca-server.yaml`文件，位于`fabric-samples/first-network/`

1.2 启动compose文件，默认使用的sqllite数据库
```
docker-compose -f docker-compose-ca-server.yaml up -d
```

1.3 根据`docker-compose-ca-server.yaml`文件中的`volumes`，查看映射目录`fabric-ca-server`，如下所示
```
fabric-ca-server/
├── ca-cert.pem
├── fabric-ca-server-config.yaml
├── fabric-ca-server.db
├── IssuerPublicKey
├── IssuerRevocationPublicKey
└── msp
    └── keystore
        ├── 103785a4ccb67bdd82538021cff9137694c16f2839fd66582c463ac79b62bb22_sk
        ├── IssuerRevocationPrivateKey
        └── IssuerSecretKey

2 directories, 8 files
```

1.4 fabric-client初始设置
```
# 设置映射目录
export FABRIC_CA_CLIENT_HOME=$HOME/fabric-ca/clients/

# （必须）登录admin账户，注册证书
fabric-ca-client enroll -u http://admin:adminpw@localhost:7054 
```
查看证书列表，`cd $HOME/fabric-ca/clients/`，目录结构如下：
```
fabric-ca/clients/
├── fabric-ca-client-config.yaml
└── msp
    ├── cacerts
    │   └── localhost-7054.pem
    ├── IssuerPublicKey
    ├── IssuerRevocationPublicKey
    ├── keystore
    │   └── 227919dc2880b5001b90c3662df86343457cb73dcf9270913e5e72f79f057387_sk
    ├── signcerts
    │   └── cert.pem
    └── user

5 directories, 6 files
```


1.5 fabric-client删除组织
```
# 查看机构列表
fabric-ca-client  affiliation list

# 删除原有的org
fabric-ca-client  affiliation remove --force org1

fabric-ca-client  affiliation remove --force org2
```

1.6 fabric-ca-client添加组织
```
# 添加现有的org
fabric-ca-client  affiliation add com
fabric-ca-client  affiliation add com.example
fabric-ca-client  affiliation add com.example.org1
fabric-ca-client  affiliation add com.example.org2

# 为节点注册获取根证书，该证书实际上是Orderer的证书
fabric-ca-client getcainfo -M example.com/msp
```
查看证书列表，`cd $HOME/fabric-ca/clients/`，目录结构如下：
```
fabric-ca/clients/
├── example.com
│   └── msp
│       ├── cacerts
│       │   └── localhost-7054.pem
│       ├── IssuerPublicKey
│       ├── IssuerRevocationPublicKey
│       ├── keystore
│       ├── signcerts
│       └── user
├── fabric-ca-client-config.yaml
└── msp
    ├── cacerts
    │   └── localhost-7054.pem
    ├── IssuerPublicKey
    ├── IssuerRevocationPublicKey
    ├── keystore
    │   └── 227919dc2880b5001b90c3662df86343457cb73dcf9270913e5e72f79f057387_sk
    ├── signcerts
    │   └── cert.pem
    └── user

11 directories, 9 files
```

1.7 fabric-ca-client为client注册证书
```
# （必须）登录admin账户，注册证书
fabric-ca-client enroll -u http://admin:adminpw@localhost:7054 

# 为admin用户注册证书，密码为ordererpwd
# admin等用户都属于client，注意和上面的节点证书区分
fabric-ca-client  register --id.name Admin@example.com --id.type client --id.affiliation "com.example" --id.attrs '"hf.Registrar.Roles=client,orderer,peer,user","hf.Registrar.DelegateRoles=client,orderer,peer,user",hf.Registrar.Attributes=*,hf.GenCRL=true,hf.Revoker=true,hf.AffiliationMgr=true,hf.IntermediateCA=true,role=admin:ecert' --id.secret ordererpwd

# （必须）登录orderer.admin账户，注册证书
fabric-ca-client enroll -u http://Admin@example.com:ordererpwd@localhost:7054 -H example.com/users/Admin@example.com
```
查看证书列表，`cd $HOME/fabric-ca/clients/`，目录结构如下：
```
fabric-ca/clients/
├── example.com
│   ├── msp
│   │   ├── cacerts
│   │   │   └── localhost-7054.pem
│   │   ├── IssuerPublicKey
│   │   ├── IssuerRevocationPublicKey
│   │   ├── keystore
│   │   ├── signcerts
│   │   └── user
│   └── users
│       └── Admin@example.com
│           ├── fabric-ca-client-config.yaml
│           └── msp
│               ├── cacerts
│               │   └── localhost-7054.pem
│               ├── IssuerPublicKey
│               ├── IssuerRevocationPublicKey
│               ├── keystore
│               │   └── 2836cf7141306430a9d36d22d591fd0a8fad4e6b90fab6226b1c002a11838b74_sk
│               ├── signcerts
│               │   └── cert.pem
│               └── user
├── fabric-ca-client-config.yaml
└── msp
    ├── cacerts
    │   └── localhost-7054.pem
    ├── IssuerPublicKey
    ├── IssuerRevocationPublicKey
    ├── keystore
    │   └── 227919dc2880b5001b90c3662df86343457cb73dcf9270913e5e72f79f057387_sk
    ├── signcerts
    │   └── cert.pem
    └── user

18 directories, 15 files
```

### 2. 源码方式安装
