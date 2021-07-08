# Docker 搭建 ElasticSearch + Kibana 及教程

> 首先上 Docker Hub 查看 Elasticsearch 和 kibana 版本信息 尽量使用一致版本 本次使用：7.13.2

## 安装

###  elasticsearch

#### 下载

```shell
# 搜索镜像 elasticsearch
docker search elasticsearch

# 拉取镜像 elasticsearch 
docker pull elasticsearch:7.13.2
```

#### 启动容器

```shell
# 首先创建一个 docker 网络，不创建也行，但是不推荐使用 --link
docker network create elk-net 

# 启动elasticsearch
-d								 # 后台启动
--name							 # 别名
-p 9200:9200 	 				  # 端口映射
-e "discovery.type=single-node" 	# 单节点模式
-e ES_JAVA_OPTS="-Xms64m -Xmx512m"  # 设置内存大小 这设置的很小。默认 1G
--network elk-net 					# 设置容器链接的网络，自定义的网络
docker run -d --name es -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" -e ES_JAVA_OPTS="-Xms64m -Xmx512m" --network elk-net elasticsearch:7.13.2 /bin/bash
```

#### 测试启动

elaticsearch 测试

![image-20210707103703888](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210707103703888.png)

### Kibana

#### 下载

```shell
# 搜索镜像 kibana
docker search kibana
# 拉取镜像 kibana
docker pull kibana
```



#### 启动

```shell
# 启动 kibana
-d			# 后台启动
--name		# 别名
-p  	 	# 端口映射
-v 			# 数据卷挂载
--network 	 # 设置容器链接的网络，自定义的网络
docker run -d --name kibana -p 5601:5601 -v /usr/docker/kibana/:/usr/local/share/kibana/ --network elk-net kibana:7.13.2 /bin/bash
```

#### 测试

> localhost:5601  由于我使用虚拟机测试 ip使用的虚拟机的ip

```shell
# 测试是否启动
curl localhost:5601
```

![image-20210707103902281](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210707103902281.png)

#### 安装问题

##### Kibana server is not ready yet 问题

```shell
# 未做数据卷挂载 如果做了数据挂载，直接在宿主机上修改
docker exec -it kibana /bin/bash
# 修改 config/kibana.yml 
elasticsearch.host: ["http://es:9200"]  # es 是创建的elasticsearch 容器名称 也可以直接写 IP地址
```

![image-20210707105003562](C:\Users\Administrator\Documents\test-project\finissage.wiki\Tools\elasticsearch-kibana.assets\image-20210707105003562.png)

##### 修改中文显示

```shell
# 修改 config/kibana.yml 添加一下内容
i18n.locale: "zh-CN"
```

![image-20210707105419848](C:\Users\Administrator\Documents\test-project\finissage.wiki\Tools\elasticsearch-kibana.assets\image-20210707105419848.png)

### 安装插件

#### elasticsearch-head

> 适用于浏览器于elasticsearch 交互的 web 项目

本次也采用docker方式安装


```shell
# 下载 elasticsearch-head 镜像
docker pull mobz/elasticsearch-head:5

# 启动镜像
docker run -d --name el-head -p 9100:9100 mobz/elasticsearch-head:5 

# 测试启动 或者 浏览器 localhost:9100 
curl localhost:9100

```

这里输入 elasticsearch 访问地址就能连接

![image-20210708131716926](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210708131716926.png)

连接不上问题

```shell
# 这个问题是 elasticsearch 没有配置跨域
# 进入容器内部
docker exec -it es --user root es /bin/bash 

# 找到 config/elastissearch.yml 添加一下内容
http.cors.enabled: true
http.cors.allow-origin: "*"

# 退出 elasticsearch 容器 重启容器
docker reatart es
```

#### IK 分词器（中文分词器）

> 插件地址：https://github.com/medcl/elasticsearch-analysis-ik
>
> 下载地址：https://github.com/medcl/elasticsearch-analysis-ik/releases/download/v7.13.2/elasticsearch-analysis-ik-7.13.2.zip  这里版本最好查看官方文档和 es 的对应关系

## Elasticsearch 核心概念

### 集群（cluster）

### 节点（node)

每个节点都是一个 elasticsearch 实例，每个节点都是集群中的一部分，每个节点都有存储数据，都有参与索引和检索数据的功能。

每个节点都有一个名称。在 elasticsearch 7.X 版本里，默认的节点名称就是安装部署的主机名称

我们可以修改节点名称

```shell
# 在 elasticsearch.yml 中添加。 重启 elsaticsearch
node.name: 节点名称

```

查看节点名称

![image-20210708134439466](C:\Users\Administrator\Documents\test-project\finissage.wiki\Tools\elasticsearch-kibana.assets\image-20210708134439466.png)

### 索引（index）

索引我们可以理解为一些具有想死特征的数据（文档）组成的集合 -》 类似于数据库中的表

### 类型（type）7版本之后启用

### 文档（document）

一个文档就是一条数据单元。类似于数据中的一行数据

### 字段（Field）

field 是 elasticsearch 的最小单位，一个 document 有多个 field

### 分片和复制（shards & replicas）

索引都是存在每个节点中的，在每个节点中，索引也都存储在分片上

在 elasticsearch7 之前，每个索引默认分片是5个，之后默认 1 个，并且所有版本单个索引最大支持分片数量是 1024。

### 映射和设置（mappings & settings）

mapping 用来定义索引中文文档的字段信息 类似于 数据库创建表结构

setting 设置一个索引的基本信息，如分片数量等

### 总结

| Data base          | elasticsearch    |
| ------------------ | ---------------- |
| 数据库（database） | 索引（index）    |
| 表（table)         | type（弃用）     |
| 行（rows）         | document（文档） |
| 字段（column）     | field（字段）    |
| 约束（schema）     | mapping(映射)    |



## Rest 风格说明

| Method | Url地址                                         | 描述                   |
| ------ | ----------------------------------------------- | ---------------------- |
| PUT    | localhost:9200/索引名称/类型名称/文档ID         | 创建文档（指定文档id） |
| POST   | localhost:9200/索引名称/类型名称                | 创建文档（随机文档id） |
| POST   | localhost:9200/索引名称/类型名称/文档ID/_update | 修改文档               |
| DELETE | localhost:9200/索引名称/类型名称/文档id         | 删除文档（根据id）     |
| GET    | localhost:9200/索引名称/类型名称/文档id         | 查询文档（指定id）     |
| POST   | localhost:9200/索引名称/类型名称/_search        | 查询所有数据           |

### 字段类型

#### 字段类型概念

* ![img](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/1853022-20200920102635101-1577990369.png)

#### 详细介绍

##### 一、字符串类型

1. String： 5以后版本不支持 被 text 和 keyword 替代
2. text：当一个字段要被全文搜索，设置成 test 类型，字段内容会被分析，生成倒排序索引之前会被分词器分成一个一个词项，**text 不能用于排序，很少用于聚合。**
3. keyword: 适用于索引结构化字段，如果字段需要进行过滤、排序、聚合，keyword 只能通过精确值搜索到。

##### 二、整数类型

![img](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/1853022-20200920103014761-1336209051.png)

在满足需求的情况下，尽可能选择范围小的数据类型。

##### 三、浮点类型

![img](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/1853022-20200920103101812-379053606.png)

##### 四、date类型

日期类型标识格式可以是一下几种, elasticsearch 内部会将日期数据转为 UTC，并存储为 `milliseconds-since-the-epoch` 的long整形。

1. 日期字符串：`2020-01-01` 或 `2020-01-01 12:00:00`
2. long 类型的毫秒数
3. Integer 的秒数

##### 五、boolean 类型

逻辑类型（布尔类型）可以接受 `true`、`false`、`"true"`、`"false"`

##### 六、 binary 类型

二进制类型是指 `base64` 来标识索引中存储的二进制数据，可以来存储二进制形式的数据，二进制类型只支持 `index_name` 属性。

##### 七、array 类型

elasticsearch 中没有专门的 Array 数据类型，在默认情况下，任意一个字段都可以包含0或多个值，这意味着每个字段都是数组类型，只不过，数组类型的各个元素必须是相同类型。

##### 八、ip 类型

ip 类型的字段用于存储 `IPv4` 或者 `IPv6` 的地址



### 文档操作

添加数据

版本：新建状态都是1，乐观锁

状态：创建状态

![image-20210708142344675](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210708142344675.png)

修改员工

PUT修改（不建议）：因为是全文档修改，容易出现问题

POST修改（建议）：修改指定 field

![image-20210708142917758](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210708142917758.png)

简单查看员工（根据id）

![image-20210708143025385](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210708143025385.png)

删除员工

![image-20210708143255507](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210708143255507.png)

## 结构化查询

#### term

> term 精确匹配，比如数字、日期、布尔值

```json
{
    "query": {
        "term": {
            "age": 26
        }
    }
}
```

terms

> 类似 term ，但 terms 可指定多个条件，如某个字段多个值

```json
{
    "query": {
        "terms": {
            "age": [26, 30]
        }
    }
}
```

range

> 范围查询

```json
// 查询年龄大于等于26 小于30的数据
{
    "query": {
        "range": {
            "age": {
                "gte": 26,
                "lt": 30
            }
        }
    }
}
```

exists

> 查询某个字段是否存在某个值， 类似于 sql 中的 is null

```json
{
    "query": {
        "exists": {
            "name": "张"
        }
    }
}
```

match

> 标准查询，模糊、精确都可以

```json
{
    "query": {
        "match": {
            "name": "张"
        }
    }
}
```

bool

> 合并多个条件查询

* must: 多个条件完成匹配，相当于 and
* must_not: 多个条件相反匹配，相当于 not
* shouId: 至少有一个查询条件匹配，相当于 or

```json
// 查询年龄在 小于30 的男性数据
{
    "query": {
        "bool": {
            "must": {
                "match": {
                    "sex": "男"
                }
            },
            "must_not": {
                "range": {
                    "age": {
                        "gt": 30 // gt 大于
                    }
                }
            }
        }
    }
}
```

