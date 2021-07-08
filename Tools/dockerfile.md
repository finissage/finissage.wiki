## Docker File

> Dockerfile 是一个用来构建的文本文件，文件包含了一条条构建镜所需要的指定和说明

### Docker File 的基本结构

docker file 一般为四个部分

1. 基础镜像信息
2. 维护者信息
3. 镜像操作命令
4. 容器时执行指令
5. `#` 为注释

### Docker File 文件说明

docker是以从上到下的顺序执行 Dockerfile 的指令，所以第一条必须是 `FOMR`，

### Dockerfile 指令

FROM

> 指定基础镜像，必须为第一个命令

```dockerfile
# 格式
FROM image
FROM image:tar
FROM image@digest
# 示例
FROM mysql:5.6
# 注
tag和digest 是可选的，如果不适用两个值，会适用 latest 版本镜像
```

MAINTAINER

> 维护者信息

```dockerfile
# 格式
MAINTAINER name
# 示例
MAINTAINER james
MAINTAINER james<james@163.com>
```

RUN 

> 构建镜像时执行的命令 两种格式命令 `exec` 形式呗解析未 `json` 数组，必须使用 `(")`，不能使用`(')`

RUN 在下一次构建期间。指令的缓存不会自动失效。类似指令的缓存 `RUN apt-get dist-upgrade -y` 将会在下次构建期间重用，可以通过 `--no-cache` 标示使指令的高度缓存无效 `docker build --no-cache`

可以将多个 RUM 指令合为一个 使用 `\` 合并多个指令（减少docker 体积 -->docker 分层）

```dockerfile
# 格式(shell)
RUN command
# 格式(exec) exec 形式呗解析未 json 数组，必须使用 双引号，不能使用单引号
RUN ["executable", "param1", "param2"]
```

ADD 

> 将班底文件添加到容器中，tar 类型文件会自动解压（网络压缩资源不会被解压），可以访问网络资源，类似 wget

```dockerfile
# 格式
ADD str dest
ADD ["str", "dest"]
# 示例
ADD /docker/*.tar /usr/local/  #  添加docker文件夹下所有 tar 文件
ADD /docker/* /usr/local/ # 添加docker 文件夹下所有文件
ADD /docker/* subdir/ # 添加docker 文件夹下所有文件 到 $WORKDIR/subdir/ 下
```

COPY 

> 功能类似 [ADD](ADD),但是不会自动解压，也不能访问网络资源

CMD

> 构建容器后调用，也就是在容器启时才进行调用

EENTRYPOINT

> 配置容器，使其可执行化，配合 [CMD](CMD)可以省去

ENV 

> 设置环境变量

```dockerfile
# 格式
ENV key value # key 之后所以内容都被视为 value，只能设置一个
ENV key=value ... # 可以设置多个
# 示例
ENV name zhangsan
ENV name zhangsan age 18 
ENV name=zhangsan age=18
```

EXPOSE

> 指定于外界交互的端口

```dockerfile
# 格式
EXPOSE PORT ... # 可设置多个
# 示例
EXPOSE 80 443
EXPOSE 8080/top 8089/udp
```

VOLUME

> 用于指定持久化目录

```dockerfile
# 格式
VOLUME ["path/dir"]
# 示例
VOLUME ["/data"]
VOLUME ["/var/www", "/var/logs"]
```

WORKDIR

> 工作目录

```dockerfile
# 格式
WORKDIR path
# 示例
WORKDIR /usr/local/
```

USER

> 指定运行容器时的用户名或 `UID`，后续的 `RUN` 也会使用指定用户名，使用 `USER` 指定用户时，可以使用用户名、`UID`或`GTD`，或两者的组合，当服务不需要管理员权限时，可以通过该命令指定运行用户。并且可以在之前创建所需要的用户

```dockerfile
# 格式
USER user
USER user:group
USER uid
USER uid:gid
USER user:gid
USER uid:group
# 示例
USER root
```

ARG

> 用于指定传递给构建运行时的变量

```dockerfile
# 格式
ARG name
ARG name=value
# 示例
ARG aa
ARG aaa=www
```

