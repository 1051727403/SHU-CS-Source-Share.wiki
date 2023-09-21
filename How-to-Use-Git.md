# How to Use Git
## 1. Download & Install
[Git 官网](https://git-scm.com/downloads) 给出了各系统下载安装 Git 的方式, 请选择最新版本安装.
- **注意**: 本文只解释如何使用 **Git Bash (终端)** 进行版本控制.

## 2. Settings
### 2.1. User
当利用 Git 进行版本管理, 并希望提交一些改动时, 需要提供提交者 (user) 的信息;  
具体来说, 你需要设置 (工作区或全局的) :

- user.name
- user.email

**你的所有 commit 记录中都会包含你设定的 user 信息.**  

如果设置了全局 user 信息, 那么当你在其他工作区进行版本管理时, 会始终使用已设置的全局信息, 除非取消了全局信息设定或设定了工作区 user 信息.  
设定全局 user 信息的方法如下.

打开终端 (git bash), 输入以下指令设置 `user.name`:
```
git config --global user.name "Your_Name"
```
接着输入以下指令设置 `user.email`:
```
git config --global user.email "your_email@example.com"
```

如果只想设置当前工作区的 user 信息, 请将终端的当前路径切换到工作区的路径下, 例如:
```
cd D:/project/my_test_repo
```
然后输入
```
git config user.name "Your_local_Name"
```
以及
```
git config user.email "your_local_email@example.com"
```

- **注意**: 当切换到其他工作区, 如果未设置全局 user 信息, 需要重新设置 user 信息.

### 2.2. Proxy
由于本地 repo 连接的远程 repo 的服务器 (例如 GitHub) 可能位于国外, 可能需要设置代理才能稳定连接.  

这里只提供 http/https 代理的设置方式,  
ssh 连接和设置代理的方式请移步 [Git&GitHub 03 使用 SSH 协议](https://www.cnblogs.com/jamesnulliu/p/usesshprotcol.html).

设置 http 代理 (请将 `<IP>` 和 `<PORT>` 替换为代理的 IP 地址和端口):
```
git config --global http.proxy <IP>:<PORT>
```
设置 https 代理:
```
git config --global https.proxy <IP>:<PORT>
```
取消 http 代理:
```
git config --global --unset http.proxy
```
取消 https 代理:
```
git config --global --unset https.proxy
```

## 3. Local Repo
### 3.1. Initialize Local Repository

将终端路径设置为工作区路径, 输入以下指令可以将当前工作区创建为一个本地储存库 (Local Repository).  

```
git init
```

**本地 Repo 可以记录开发过程中不同版本 (version), 分支 (branch) 等信息.**

### 3.2. Commit Your Modifications to Local Repository

当工作区内的文件发生更改, 输入以下指令可以查看更改详细信息:

```
git status
```

可以利用以下指令将工作区内的更改 **add** 到 Staged Area (add 后, 更改还没被正式记录下来, 只是被缓存了):

```
git add <Your modified file's path>
```

接着利用以下指令可以正式将更改 **commit** 到 Local Repository:

```
git commit -m "Write Some Message Here to Explain What has Been Changed"
```

**commit** 完成后, 当前的工作区内的所有内容将成为一个 **版本**, 之后如果开发出现问题, 可以进行 **版本回退**, 这里不多赘述.

- **注意**: 只有将更改 **commit** 到本地 Repo 后, 才能进一步 **push** 到远程 Repo (如 GitHub Repo)


## 4. Remote Repo