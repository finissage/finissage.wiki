# Docker

## Docker 介绍

> Docker 是一个开源的应用引擎，给予 Go 语言，并遵循 Apache2.0 开源协议
>
> 官方地址：https://www.docker.com/
>
> 文档地址：https://docs.docker.com/
>
> 仓库地址：https://hub.docker.com/

### Docker 版本

* Community Edition（社区版） 我们用这个
* Enterprise Edition （企业版）

### Docker 有点

Docker 是一个用于开发，交付和运行应用程序的开放平台。Docker 是你能够将应用程序与基础架构分开，从而可以快速交付软件，

### Docker 架构

Docker 包含三基本概念：

1. 镜像（Image）：相当于一个 root 文件系统，比如官方镜像ubuntu 16.04 就包了完整的一套 ubuntu 16.04最小的 root文件系统
2. 容器（Container）：镜像和容器的关系就相当于Java中类和实例对象的关系一样，镜像是静态定义的，容器是是镜像运行的实体。
3. 仓库（Repository）：仓库可以看成一个代码控制中心，用来保存镜像；DockerHub 类似于 GitHub 一样

![image-20210702163642134](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210702163642134.png)

### Docker Run 的工作流程

![image-20210705092939211](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210705092939211.png)

### Docker 是怎么工作的

> docker 是一个 client-server 结构的系统，Docker 的守护进程运行在主机上，通过 Socket。从客户端访问.DockerServer 接收到 docker-client 的指令就会执行这个命令



![image-20210705093814836](https://cdn.jsdelivr.net/gh/finissage/image-repository/data/image-20210705093814836.png)



### Docker 为什么比虚拟机快

1. docker 有比虚拟机更少的抽象层
2. docker 利用的是宿主机的内核，虚拟机则需要 guest OS







## Docker 安装/卸载

### 安装

#### Window 、 Mac

下载地址：https://docs.docker.com/engine/install/

#### Linux

官方教程地址:https://docs.docker.com/engine/install/centos/

1. 先卸载旧版本 Docker， 如果没有安装过执行当前命令也不会报错

```shell
# 先卸载旧版本Docker
sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
```

2. 设置存储库，安装yum-utils包(它提供yum-config-manager实用程序)并设置稳定的存储库

```shell
sudo yum install -y yum-utils
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
```

3. (可选)切换yum 源

```shell
# 切换阿里云源地址
sudo yum-config-manager \
    --add-repo \
    http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
# 切换官方源地址
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
```

4. 安装 Docker Engine-Community

```shell
# 安装Docker 
sudo yum install docker-ce docker-ce-cli containerd.io
```

5. 启动 Docker

```shell
systemctl start docker
```

### Docker 卸载

1. 卸载 docker 依赖

```shell
yum remove docker-ce docker-ce-cli containerd.io
```

2. 删除资源文件

```shell
rm -rf /var/lib/docker # /var/lib/docker  是docker 默认工作路径
```



## Docker 镜像

> 当运行容器时，使用的镜像如果在本地中不存在，docker 就会自动从docker镜像仓库中下载，默认是从 docker hub 公共镜像源中下载[参考](#Docker Run 的工作流程)

### 命令

docker images 查看所有本机上的镜像

```shell
docker images 
# 可选项
-a, --all	# 列出所有镜像
-q, --quite	# 只列出镜像id
# 解释
REPOSITORY  # 镜像的仓库源
TAG 		# 镜像标签（版本）
IMAGE ID	# 镜像的id
CREAATE		# 镜像创建时间
SIZE		# 镜像大小
```

docker search 搜索镜像

```shell
docker search mysql
# 可选项
--filter	# 过滤条件 key=value 例：STARS=2000 
# 解释
NAME		# 镜像名称
DESCRIPTION  # 镜像描述
STARS 		# 收藏量，类似于github中的star
OFFICIAL 	# 是否为Docker官方发布
AUTOMATED	# 自动构建
```















## Docker 容器

## Docker 数据卷

## Docker 网络

## Docker Compose

## Docker machine

