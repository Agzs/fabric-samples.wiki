### 一、Ledger 账本

> 账本是存储一系列的数据，存储的值是可以逐渐追加的，通过追加来动态的改变当前的值，但是其历史结果是不能篡改的

Fabric中的账本分为两部分:

- 1、区块链链条
    - 链式存储，它存储了整个state数据库的操作记录，可以导出当前state的值。而这种方式基本是采用文件方式来实现的，因为这种方式都采用了基本的追加方式。

- 2、`world state` 分布式数据库（如couchDB、levelDB）
    - couchDB，levelDB是基于key—value的格式进行存储,它用来存储账本的当前值。
    - 快速查找到当前的值，而无需通过hash的方式来查找。
    - 值可以进行新增，修改，和删除，而其所有的操作都会记录到区块链的账本上

- Tips: 
    - 无论是`world state` 还是链式存储都是分布式的存储，在多个节点里都存在副本的。通过共识保证数据在各个节点上的一致性。
    - couchDB和levelDB都可以作为state的数据库，但是couchDB在处理json和富查询方面有着独特的的优势。
    - fabric 可以支持插件方式的state数据库，可以是关系型，图形数据库等，这样便于fabric扩展。

### 二、Fabric中使用couchdb作为数据库

`fabric-samples/first-network/docker-compose-couch.yaml`文件中，可以看到：
- 每个peer分别对应一个couchDB：peer0依赖couchdb0，peer1依赖couchdb1
- 每个couchdb都可以设置用户名和密码：`COUCHDB_USER`和`COUCHDB_PASSWORD`

具体相关实战操作，在`fabric-samples/first-network`目录下，执行下列操作：
```
# 销毁之前的容器
./byfn.sh down

# 指定couchdb作为world state的数据库，并下载容器，启动容器
./byfn.sh up -s couchdb

# 上一条指令，等同于本条指令，其中-f file，up代表第一次启动，后续启动可以换成start，-d 后台运行
docker-compose -f  docker-compose-cli.yaml -f docker-compose-couch.yaml up -d

# 查看容器，可以看到4个couchdb和4个peer容器
docker ps -a

# 打开浏览器，web管理couchDB，网址格式：http://ip:5984/_utils/
http://127.0.0.1:5984/_utils/

```