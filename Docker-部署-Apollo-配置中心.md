### 部署准备

#### 部署说明

采用最新apollo-1.7.1版本，可以通过Docker Hub快速部署

参考文档：[apollo/wiki/分布式部署指南#23-docker部署](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2Fctripcorp%2Fapollo%2Fwiki%2F%E5%88%86%E5%B8%83%E5%BC%8F%E9%83%A8%E7%BD%B2%E6%8C%87%E5%8D%97%2323-docker%E9%83%A8%E7%BD%B2)

#### 部署依赖

| 依赖   | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| MySQL  | 版本要求：5.6.5+                                             |
| Docker | 下载较慢可修改Docker Hub源，参考[Docker Hub 镜像加速器](https://www.jianshu.com/p/5a911f20d93e) |

#### 端口分配

> 由于服务器上sprinboot项目的端口是8080，因此这边把80XX端口都改成70XX

| 服务                              | 端口 |
| --------------------------------- | ---- |
| Apollo Config Service（配置中心） | 7080 |
| Apollo Admin Service（后台服务）  | 7090 |
| Apollo Portal（前台服务）         | 7070 |

### 部署步骤

#### 创建 docker 网络

```
docker network create -d bridge apollo
```

查看创建的网络

```
docker netwokr ls
```

<img src="https://cdn.kkrepo.com/uPic/2020-11-20/image-20201120103127050-0CmBJT.png" alt="image-20201120103127050" style="zoom:67%;" />

查看这个网络对应的主机ip

```
ifconfig
```

<img src="https://cdn.kkrepo.com/uPic/2020-11-20/image-20201120103318834-tMIv1Y.png" alt="image-20201120103318834" style="zoom:67%;" />

> 可以看到这儿的网络标识就是上面的docker创建的网络id；同时看一看到宿主机ip为 172.19.0.1

#### 数据库配置

##### 创建数据库

| 数据库         | sql脚本                                                      |
| -------------- | ------------------------------------------------------------ |
| ApolloPortalDB | [apolloportaldb.sql](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2Fctripcorp%2Fapollo%2Fblob%2Fmaster%2Fscripts%2Fsql%2Fapolloportaldb.sql) |
| ApolloConfigDB | [apolloconfigdb.sql](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2Fctripcorp%2Fapollo%2Fblob%2Fmaster%2Fscripts%2Fsql%2Fapolloconfigdb.sql) |

**修改ApolloConfigDB数据库ServerConfig表的eureka.service.url=http://host.docker.internal:7080/eureka/**

> host.docker.internal是docker内部域名。如果Apollo Config Service 和Apollo Admin Service不在同一个宿主机，需要调整为Apollo Config Service的主机url。

##### 创建数据库用户

以root用户登录MySQL，创建并授权

```
create user 'apollo'@'172.19.%' identified by '密码';

grant select,delete,update,insert on ApolloConfigDB.* to 'apollo'@'172.19.%';
grant select,delete,update,insert on ApolloPortalDB.* to 'apollo'@'172.19.%';
```

> 注意上述网段，必须和上面的 apollo 的网络的网段一致，即 172.19.%
>
> 查看用户网段：
>
> ```
> select user, host from mysql.user where user='apollo';
> show grants for apollo@'localhost';
> ```
>
> 修改密码：
>
> ```
> alter user 'apollo'@'172.19.%' identified by 'pwss';
> ```
>
> 修改网段：
>
> ```
> update mysql.user set host='172.19.%' where user='apollo';
> grant select,delete,update,insert on ApolloConfigDB.* to 'apollo'@'172.19.%';
> grant select,delete,update,insert on ApolloPortalDB.* to 'apollo'@'172.19.%';
> ```

<img src="https://cdn.kkrepo.com/uPic/2020-11-20/image-20201120105436447-BNhmH9.png" alt="image-20201120105436447" style="zoom:50%;" />

#### Apollo Config Service（配置中心）

1. 获取镜像

```bash
docker pull apolloconfig/apollo-configservice:1.7.1
```

2. 运行镜像

```bash
docker run -p 7080:7080 --network={docker_network} \ 
-e SPRING_DATASOURCE_URL="jdbc:mysql://{db_url}:{db_port}/ApolloConfigDB?characterEncoding=utf8&serverTimezone=UTC" \
-e SPRING_DATASOURCE_USERNAME={db_username} \
-e SPRING_DATASOURCE_PASSWORD={db_password} \
-e EUREKA_INSTANCE_HOME_PAGE_URL=http://{eureka_home_url}:7080 \
-d -v /tmp/logs:/opt/logs --name apollo-configservice apolloconfig/apollo-configservice:1.7.1
```

参数说明：

- SPRING_DATASOURCE_URL: 对应环境ApolloConfigDB的地址
- SPRING_DATASOURCE_USERNAME: 对应环境ApolloConfigDB的用户名
- SPRING_DATASOURCE_PASSWORD: 对应环境ApolloConfigDB的密码
- EUREKA_INSTANCE_HOME_PAGE_URL: 配置中心主页url

需要修改参数：

- {docker_network}: 自定义网卡，用于config、admin、portal三者通讯
- {db_url}: 数据库地址
- {db_port}: 数据库端口
- {db_username}: 数据库用户名
- {db_password}: 数据库密码
- {eureka_home_url}: 配置中心主页url,**需要在内网能访问到**

3. Dome

```shell
docker run -p 7080:8080 --network=apollo \
-e SPRING_DATASOURCE_URL="jdbc:mysql://172.19.0.1:3306/ApolloConfigDB?characterEncoding=utf8&serverTimezone=Asia/Shanghai" \
-e SPRING_DATASOURCE_USERNAME=apollo \
-e SPRING_DATASOURCE_PASSWORD=数据库密码 \
-e EUREKA_INSTANCE_HOME_PAGE_URL=http://172.19.0.1:7080 \
-d -v /opt/apollo/logs:/opt/logs --name apollo-configservice apolloconfig/apollo-configservice:1.7.1
```

#### Apollo Admin Service（后台服务）

1. 获取镜像

```bash
docker pull apolloconfig/apollo-adminservice:1.7.1
```

2. 运行镜像

```bash
docker run -p 7090:7090 --network={docker_network} \
-e SPRING_DATASOURCE_URL="jdbc:mysql://{db_url}:{db_port}/ApolloConfigDB?characterEncoding=utf8&serverTimezone=UTC" \
-e SPRING_DATASOURCE_USERNAME={db_username} \
-e SPRING_DATASOURCE_PASSWORD={db_password} \
-d -v /tmp/logs:/opt/logs --name apollo-adminservice apolloconfig/apollo-adminservice:1.7.1
```

参数说明：

- SPRING_DATASOURCE_URL: 对应环境ApolloConfigDB的地址
- SPRING_DATASOURCE_USERNAME: 对应环境ApolloConfigDB的用户名
- SPRING_DATASOURCE_PASSWORD: 对应环境ApolloConfigDB的密码

需要修改参数：

- {docker_network}: 自定义网卡，用于config、admin、portal三者通讯
- {db_url}: 数据库地址
- {db_port}: 数据库端口
- {db_username}: 数据库用户名
- {db_password}: 数据库密码

3. Demo

```shell
docker run -p 7090:8090 --network=apollo \
-e SPRING_DATASOURCE_URL="jdbc:mysql://172.19.0.1:3306/ApolloConfigDB?characterEncoding=utf8&serverTimezone=Asia/Shanghai" \
-e SPRING_DATASOURCE_USERNAME=apollo \
-e SPRING_DATASOURCE_PASSWORD=数据库密码 \
-d -v /opt/apollo/logs:/opt/logs --name apollo-adminservice apolloconfig/apollo-adminservice:1.7.1
```

#### Apollo Portal（前台服务）

1. 获取镜像

```bash
docker pull apolloconfig/apollo-portal:1.7.1
```

2. 运行镜像

```bash
docker run -p 7070:7070 --network={docker_network} \
-e SPRING_DATASOURCE_URL="jdbc:mysql://{db_url}:{db_port}/ApolloPortalDB?characterEncoding=utf8&serverTimezone=UTC" \
-e SPRING_DATASOURCE_USERNAME={db_username} \
-e SPRING_DATASOURCE_PASSWORD={db_password} \
-e APOLLO_PORTAL_ENVS=dev \
-e DEV_META=http://host.docker.internal:7080 \
-d -v /tmp/logs:/opt/logs --name apollo-portal apolloconfig/apollo-portal:1.7.1
```

参数说明：

- SPRING_DATASOURCE_URL: 对应环境ApolloPortalDB的地址
- SPRING_DATASOURCE_USERNAME: 对应环境ApolloPortalDB的用户名
- SPRING_DATASOURCE_PASSWORD: 对应环境ApolloPortalDB的密码
- APOLLO_PORTAL_ENVS(可选): 对应ApolloPortalDB中的[apollo.portal.envs](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2Fctripcorp%2Fapollo%2Fwiki%2F%E5%88%86%E5%B8%83%E5%BC%8F%E9%83%A8%E7%BD%B2%E6%8C%87%E5%8D%97%231-apolloportalenvs---%E5%8F%AF%E6%94%AF%E6%8C%81%E7%9A%84%E7%8E%AF%E5%A2%83%E5%88%97%E8%A1%A8)配置项，如果没有在数据库中配置的话，可以通过此环境参数配置
- DEV_META/PRO_META(可选): 配置对应环境的Meta Service地址，以${ENV}_META命名，需要注意的是如果配置了ApolloPortalDB中的[apollo.portal.meta.servers](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2Fctripcorp%2Fapollo%2Fwiki%2F%E5%88%86%E5%B8%83%E5%BC%8F%E9%83%A8%E7%BD%B2%E6%8C%87%E5%8D%97%232-apolloportalmetaservers---%E5%90%84%E7%8E%AF%E5%A2%83meta-service%E5%88%97%E8%A1%A8)配置，则以apollo.portal.meta.servers中的配置为准

需要修改参数：

- {docker_network}: 自定义网卡，用于config、admin、portal三者通讯
- {db_url}: 数据库地址
- {db_port}: 数据库端口
- {db_username}: 数据库用户名
- {db_password}: 数据库密码

**需要将Apollo Portal的127.0.0.1:7070暴露到内网域名便于访问**

3. Demo

```shell
docker run -p 7070:8070 --network=apollo \
-e SPRING_DATASOURCE_URL="jdbc:mysql://172.19.0.1:3306/ApolloPortalDB?characterEncoding=utf8&serverTimezone=Asia/Shanghai" \
-e SPRING_DATASOURCE_USERNAME=apollo \
-e SPRING_DATASOURCE_PASSWORD=数据库密码 \
-e APOLLO_PORTAL_ENVS=dev \
-e DEV_META=http://172.19.0.1:7080 \
-d -v /opt/apollo/logs:/opt/logs --name apollo-portal apolloconfig/apollo-portal:1.7.1
```

### 遇到的问题及解决方案

#### docker 不同network互访

由于springboot应用和apollo使用了不同的bridge网络，他们之间不能正常访问。

<img src="https://cdn.kkrepo.com/uPic/2020-11-20/image-20201120161757955-qEF0GZ.png" alt="image-20201120161757955" style="zoom:50%;" />

查看这两个桥接网络的网络名称

```
ifconfig
```

<img src="https://cdn.kkrepo.com/uPic/2020-11-20/image-20201120162228657-Ir2Uwj.png" alt="image-20201120162228657" style="zoom:50%;" />

查看iptables配置

```
iptables -t filter -nvL
```

<img src="https://cdn.kkrepo.com/uPic/2020-11-20/image-20201120162006896-QyIe9w.png" alt="image-20201120162006896" style="zoom:50%;" />

可以看到这两个网络之间没有映射关系。

添加两个网络的映射关系。

```
iptables -I DOCKER-USER -i br-366dd1ae5f14 -o br-9bbfa1a78c9f -j ACCEPT
iptables -I DOCKER-USER -o br-366dd1ae5f14 -i br-9bbfa1a78c9f -j ACCEPT
```

再次查看iptables配置

```
iptables -t filter -nvL
```

<img src="https://cdn.kkrepo.com/uPic/2020-11-20/image-20201120162556830-0vur1S.png" alt="image-20201120162556830" style="zoom:50%;" />



本文参考：https://www.jianshu.com/p/442d325e1afa