编写docker-compose-ca 文件

启动compose文件，默认使用的sqllite数据库。

export FABRIC_CA_CLIENT_HOME=$HOME/fabric-ca/clients/

fabric-ca-client enroll -u http://admin:adminpw@localhost:7054 

fabric-ca-client  affiliation list

删除原有的org

fabric-ca-client  affiliation remove --force org1

fabric-ca-client  affiliation remove --force org2

添加现有的org

fabric-ca-client  affiliation add com

fabric-ca-client   affiliation add com.example

fabric-ca-client   affiliation add com.example.org1

fabric-ca-client  affiliation add com.example.org2

fabric-ca-client getcainfo -M example.com/msp

fabric-ca-client  register --id.name Admin@example.com --id.type client --id.affiliation "com.example" --id.attrs '"hf.Registrar.Roles=client,orderer,peer,user","hf.Registrar.DelegateRoles=client,orderer,peer,user",hf.Registrar.Attributes=*,hf.GenCRL=true,hf.Revoker=true,hf.AffiliationMgr=true,hf.IntermediateCA=true,role=admin:ecert' --id.secret ordererpwd



fabric-ca-client enroll -u http://Admin@example.com:ordererpwd@localhost:7054 -H example.com/users/Admin@example.com

