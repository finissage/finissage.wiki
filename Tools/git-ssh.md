# git-ssh 管理

## 管理单个ssh账户

### 生成ssh

#### 查看现有id_rsa

1. ~/.ssh 查看是否存在当前目录
2. 如果存在查看是否存在 id_rsa、id_rsa.pub

#### 创建新的

1. 如果没有现有id_rsa 此命令行后三次回车
2. 如果已经存在id_rsa 此处需要重命名

```shell
ssh-keygen -a rsa -C username@gmail.com 
# 重命名id 此处 id_rsa_test
Enter file in which to save the key (/home/schacon/.ssh/id_rsa): id_rsa_test
```

#### 配置 ssh

1. 打开id_rsa_test 文件，复制全部内容
2. 打开github > setting > SSH and GPG keys > SSH keys  添加SSH key

#### 测试

```shell
ssh -T git@github.com
```



## 单个设备管理多个ssh账户

### 生成ssh

```shell
# 1. 生成github key
ssh-keygen -a rsa -C github.user
# 重命名id 此处 id_rsa_github
Enter file in which to save the key (/home/schacon/.ssh/id_rsa): id_rsa_github

# 2. 生成gitlab key
ssh-keygen -a rsa -C github.user
# 重命名id 此处 id_rsa_gitlab
Enter file in which to save the key (/home/schacon/.ssh/id_rsa): id_rsa_gitlab

```

### 添加 ssh管理

```shell
# 查看现有
ssh-add -l
2048 SHA256:gZO6tyeOrp0FLGT5q2kBn3+9Et+P1shzjuyv3rUXWY0 /Users/wilson/.ssh/id_rsa_test (RSA)

# 添加刚刚生成的
ssh-add ~/.ssh/id_rsa_github
ssh-add ~/.ssh/id_rsa_gitlab

# 如果出现 Could not open a connection to your authentication agent 执行以下命令后再次添加
ssh-agent bash 
```

### 创建config

~/.ssh/config 如果不存在的创建该文件

添加以下内容

```vim
Host github
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_rsa_github

Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/id_rsa_gitlab
```

##### 配置说明：

- `Host` 别名 : `Host github` 表示自定义的host简称，以后连接远程服务器就可以使用命令 `ssh github` (注意下面有缩进)
- `HostName` 主机名 : 主机名可以是ip也可以是域名(如:github.com或者bitbucket.org);如果主机名中包含 `%h` ，则实际使用时会被命令行中的主机名替换。
- `Port` 端口 : 表示服务器open-ssh端口，默认22，默认时一般不写此行
- `User` 用户名 : `User git` 表示登录ssh的用户名，如 `git`
- `IdentityFile` ： 表示证书文件路径（如 `~/.ssh/id_rsa_*`)

其他SSH配置项：

- `IdentitiesOnly` 只接受 SSH Key 登录 可选 `yes` or `no`
- `PreferredAuthentications` 强制使用Public Key验证

### 测试

```shell
ssh -T git@github.com
ssh -T git@gitlab.com
```

