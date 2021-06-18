# Redis Command

## 启动 Redis
```shell
# 启动 redis 服务
redis-server

# 启动 redis 服务并制定启动配置文件
redis-setver ../config/redis.conf

# 打开一个 Redis 链接
redis-cli

# 给定主机和端口启动
redis-cli -h 127.0.0.1 -p 6379

```

## 通用命令

```shell
# 返回所有 key 数量
dbsize

# 选择切换数据库(默认16个数据库 0-15 用户隔离数据)
select [0 - 15]

# 清除当前数据库
flushdb

# 清除所有数据库
flushall

```

### 单 key 操作

```shell
# 返回key的类型
type key

# 返回 key 的实际数据类型
object encoding key 

# 删除
del key

# 判断key 是否存在
extsis key

# 强制重命名
rename key newKeyName

# 设置过期时间
expire key timeout

# 查看过期时间
ttl key

# 去除过期时间
persist key
```

### 多 key 操作

```shell
# 返回所有键(支持正则)
keys *

# 扫描
scan
```



## Redis 类型

###  字符串 (String)

``` shell
# 设置键值
set key value

#获取指定键的值
get key

# 批量设置键值
mset key value [key1 vlaue1...]

# 批量设置键值（仅当他们不存在时候）
msetnx key value [key1 value1...]

# 批量获取指定键的值
mget key [key1...]

# 给指定的键设置新值，并返回旧值
getset key value

# 获取键上的子串(包含 start end)
getrange key start end 

# 设置键值得到期时间(毫秒)
psetex key timeout value
```

### 哈希 (hash)

> 适合存储对象，每个hash 可存储 40多亿

```shell
# 判断是否存在的哈希
hexists key value

# 设置哈希
hset key field value

# 当字段不存在时才设置字段的值
hsetnx key field value

# 多字段设置哈希
hmset value field value [field1 value1...]

# 删除哈希字段
hdel key value

# 查看哈希(返回所有field和value)
hgetall key

# 查看单个key的value
hget key field

# 查看多有field(返回所有字段)
hkeys key

# 获取所有value(返回所有值)
hvals key

# 返回key的field的个数
hlen key

# 返回指定字段的值
hmget key field [field1...]

```

### 列表 (list)

>  有序，不唯一，左右两边都可以插入和弹出 长度达40亿

```shell
# 左边插入
lpush key value [value1...]

# 右边插入
rpush key value [value1...]

# 中间插入(指定之前还是之后，指定一个value的位置)
linsert key before|after value newValue

# 左边弹出(弹出最左边的值)
lpop key 

# 右边弹出(弹出最右边的值)
rpop key

# 遍历删除(count>0从左往右遍历，count<0从右往左遍历，count=0删除所有，count要删除的个数，value要删除的值)
lrem key count value

# 剪切列表
ltrim key start end

# 修改
lset key index newValue

# 查看
lrange key start end

# 获取指定位置的value
lindex key index

# 获取列表长度
llen key
```

### 集合 (set)
>  无序，唯一，长达40亿
>
>  添加、删除、查找复杂度O(1)

内操作

```shell
# 添加(如果结果存在则添加失败)
sadd key element 

# 查看集合个数
scard key

# 查询集合数据
smembers key

# 删除(将集合中的element溢出)
srem key element 

# 判断 element 是否存在
sismember key element

# 从集合中随机挑选出 N 个元素
srandmember key n
```

集合间操作

```shell
# 差集
sdiff key1 key2

# 并集
sinter key1 key2

# 交集
sunion key1 key2

# 合并两个无需列表到新的列表中
sinterstore newkey key1 key2
```

### 有序集合 (zset)
> 有序(分数）、唯一（key)。 每个元素都会关联一个分数，用于排序 集合长度达 40亿 时间复杂度 O(1)

```shell
## 添加
zadd key score element

# 增加分数
zincrby key incresocre element

# 返回元素的分数
zscore key element 

# 返回元素的总个数
zcard key

# 返回升序的排名名次
zfrank key element

# 查看区间
zrange key start end [withscores]

# 查询所有
zrange key 0 -1 withscores 

# 根据 score 获取区间
zrangebyscore key min max withscore

# 统计分数
zcount key minScore maxScore

# 删除
zrem key element [element1...]

# 根据排名删除
zremrangebyrand key start end

# 按照分数删除
zremrangebycount key minScore maxScore

```

### 特殊类型

#### Geospatial

> GEO 在 3.2 版本添加的一个特性 用于计算地理位置信息相关的一些功能
>
> GEO可以存储经纬度、计算两地之间的距离、范围计算等
>
> 底层使用 zset 实现 可以使用 zram 命令进行删除

```shell
# 添加到空间元素，如果已存在则更新[经度 维度 命名]
geoadd key logitude latitude member [logitude latitude meber...]

# 返回一个数组，第一个是经度，第二个是维度，如果给定位置不存在则为空
geopos key member [member...]

# 计算出距离，浮点数返回，如果给定元素不存在则返回空
# unit 为单位常量 m(米)、km(千米)、mi(英里)、ft(英尺)
geodist key member1 memeber2 [unit]

# 已给定的经纬度为中心，和半径(radius)距离，返回该区域内所有元素
# unit: 为单位常量 m(米)、km(千米)、mi(英里)、ft(英尺)
# withdist：返回元素同时返回与中心距离，单位与给定单位一致(unit)
# withcoord: 将位置和经纬度一并返回
# withhash: 已 52 位有符号形式返回，实际作用不大
# asc|desc: 排序规则 asc[近-远] desc[远-近]
# count: 返回的数据个数[数据还是会全盘扫描 类似于mysql group by 后的 limit]
georadius key lonitude latitude radius [unit] [witchcoord] [withdist] [withhash] [asc|desc] [count]

# 已给定的命名，和半径(radius)距离，返回该区域内所有元素
# 参数同上
georadiusbymember key member radius [unit] [witchcoord] [withdist] [withhash] [asc|desc] [count]

```



#### HyperLogLog

> Redis 在 2.8.9 版本添加了 HyperLogLog 结构
>
> HyperLogLog 是用来做技术统计的算法 占用内存是固定的 12KB，淡水可以计算 2^64 个不同元素的基数
>
> 基数：不重复的元素

HyperLogLog 一般作为统计站点 UV(独立访客:unique visitor)和PV(页面浏览量：page view), HyperLogLog 存在一定的误差`（0.81%)`，如果要求0容错不建议使用 

```shell
# 添加一个集合元素 
# 1.如果内存存在 element 则返回 0 否则返回 1
# 2.如果不给定 element 则会创建一个空的 hyperloglog 并返回 1
pfadd key element [element...]

# 返回 hperloglog 包含的唯一元素的近似数量（存在 0.81%) 的误差
# 单个 key 复杂度O(1) 多个 O(N)
pfcount key [key...]

# 将多个 hyperloglog 合并为一个，合并后是一个并集 复杂度 O(N)
pfmerge destkey sourcekey [sourcekey...]
```



#### BitMap

> Redis 在 2.2.0 版本添加 BitMap
>
> BitMap, 位图，其实就是 byte 数组， 用二进制表示， 只有0、1两个数字

```shell
# 对 key 所存储的字符串值，设置或清除指定偏移量上的位
# 1. 返回该位之前的值
# 2. value 取值范围 0、1
# 3. offset 从0 开始，即使位图只有10位，offset 可以去 1000
setbit key offset value

# 获取 key 指定偏移量的位上的值
getbit key offset

# 获取指定范围内中位值为 1 的个数， 如果不指定 start 与 end 则取全部值
bitcount key [start end]

# 做多个 bitmap 的交集、并集、非、异或操作，并将结果保存在 destkey 中
bitop destKey key1 [key2...]

# 计算位图指定范围第一个偏移量对应的值等于 targetBit 的位置
# 1. 找不到返回-1
# 2. start 与 end 没有设置则取全部
# 3. targetBit 取值范围 0、1
bitpos key tarttgetBit [start end]
```

