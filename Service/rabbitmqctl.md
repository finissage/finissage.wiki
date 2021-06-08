# rabbitmqctl (管理RabbitMQ节点的工具)
> rabbitmqctl 是用来管理 RabbitMQ 服务器节点的命令行工具，他通过在专用 CLI 同居通信端口上链接到目标 RabbitMQ 节点并使用共享秘钥(成为 cookie 文件)进行身份验证来执行所有操作

## 命令格式
`rabbitmqctl [-n] [-q]`
`-n` node 默认 node 名称 `rabbit@server`
`-q` 安静输出模式，信息会被禁止输出

## 用户管理
> rabbitmq 角色用户可以分为五类，超级管理员，监控着，策略制定者，普通管理者以及其他  
* 超级管理员(`adminstrator`)： 可登陆管理控制台(启用 `management plugin` 的情况下)，可查看所有信息，并且可以对用户，策略(`pilicy`)进行操作。
* 监控着(`monitoring`)：可登陆管理控制台(启用 `management plugin` 的情况下),同事可以查看`rabbitmq`节点的相关信息(进程数，内存使用情况,磁盘使用情况等)
* 策略管理者(`policymaker`)：可登陆管理控制台，同事可以对`policy`进行管理，但无法查看节点的相关信息
* 普通管理者(`management`)：仅可登陆管理控制台，无法查看节点信息，也无法对策略进行管理
* 其他：无法登陆控制台，就是普通的生产者或者消费者

```shell
# 添加用户
# rabbitmqctl add_user username password
rabbitmqctl add_user root root

# 删除一个用户
#rabbitmqctl delete_user username
rabbitmqctl delete_user root

# 修改用户密码
# rabbitmqctl change_password username newPassowrd
rabbitmqctl change_password root 123456

# 查询用户列表
# rabbitmqctl list_users
rabbitmqctl list_users

# 设置用户权限
# rabbitmqctl set_user_tags username tags 
rabbitmqctl set_user_tags root adminstrator
```

### 用户权限
> 用户权限指的是用户对 `exchange`,`query`的操作权限，包括配置权限，读写权限。配置权限会影响到`exchage`,`query`的声明和删除。读写权影响到从`query`里读取消息，想`exchange`发送消息以及`query`和`exchange`的绑定(`bing`)操作。  
> 例如:  
> 将`query`绑定到某个`exchange`上，需要具有`query`的可写权限，已经`exchange`的可读权限  
> 向`exchange`发送消息需要具有`exchenge`的可写权限，从`query`里读取数据需要具有`query`可读权限

```shell
# 设置用户权限
# rabbitmqctl set_permissions -p VHostPath Confp WriteP ReadP
rabbitmqctl set_permissions -p / root "." "." ".*" 

# 查看（指定 hostpth)所有用户的权限信息
# rabbitmqctl list_permissions [-p VHostPath]
rabbitmqctl list_permissions -p /

# 查看指定用户的权限信息
# rabbitmqctl list_user_permissions username
rabbitmqctl list_user_permissions root

# 清理用户的权限信息
# rabbitmqctl clear_permissions [-p VHostPath] username
rabbitmqctl clear_permissions -p / root
```