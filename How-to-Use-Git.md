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

## 3. Local Repository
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


## 4. Remote Repository
### 4.1. Create a GitHub Repository
请创建一个**属于你的** GitHub Repo, 该 Repo 将作为 Remote Repo.

### 4.2. Clone Your GitHub Repository to Local

如 Fig.1 所示, 在 repo 主页点击 `<> Code` 图标 (绿色), 在弹出窗口复制 https url.

<p align="center">
<img src=https://github.com/1051727403/SHU-CS-Source-Share/assets/88996356/644730e0-74e3-4035-bcc1-f1fa01e093b3 width=400><br>
Figure 1. 点击绿色 Button 后点击红圈圈出的 Button 复制 URL.
</p>

打开终端, 将路径切换到本地的某个文件夹下, 例如: 

```
cd D:/MyProjects
```

输入以下指令将 GitHub Repo 至 clone 本地 (请将 `<Your Repo's URL>` 替换为上一步你复制的内容):

```
git clone <Your GitHub Repo's URL>
```

> 如果出现网络连接或者端口错误, 可以参考 [Settings-Proxy](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#22-proxy).

Clone 完成后, 本地文件内将出现一个新的文件夹, 该文件夹名与 GitHub repo 的名称相同;  
文件夹内部存在一个隐藏的 .git 文件夹, 因此该文件夹是一个 Git repo, 并且该 Git repo 连接到了 remote GitHub repo.

将终端路径切换到 clone 下来的文件夹内部, 目前该文件夹是我们的工作区 (Workspace Area), 也就是真正的项目文件夹.

