# How to Use Git
## 0. 基本概念和定义
|名称|译名|意义|
|:---:|:---:|:---:|
|Git|/|分布式版本控制系统, 通俗地说是帮你在开发中管理不同版本的项目的软件|
|GitHub|/|基于 web 的版本控制和协作平台, 通俗的说是个程序员上传分享代码的网盘|
|Workspace Area|工作区|你在开发一个项目, 这个项目的所有内容一定统一存放在一个根目录中, 这个根目录就是当前项目的工作区|
|(Local) Git Repository|本地 Git 储存库|附属于工作区的一个本地 "储存库", 储存了当前项目的不同版本, 分支等信息|
|(Remote) Repository|远程储存库|相当于本地 Git Repo 的镜像, local repo 改了需要 push 到 remote repo, remote 改了要 pull 到 local|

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

## 3. (Local) Git Repository
### 3.1. Initialize (Local) Git Repository

将终端路径设置为工作区路径, 输入以下指令可以将当前工作区创建为一个本地 Git 储存库 (Local Git Repository).  

```
git init
```

**本地 Repo 可以记录开发过程中不同版本 (version), 分支 (branch) 等信息.**

### 3.2. Commit Your Modifications to (Local) Git Repository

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
git commit -m "Write Some Message Here to Explain What has Been Modified"
```

**commit** 完成后, 当前的工作区内的所有内容将成为一个 **版本**, 之后如果开发出现问题, 可以进行 **版本回退**, 这里不多赘述.

- **注意**: 只有将更改 **commit** 到本地 repo 后, 才能进一步 **push** 到 remote repo (如 GitHub Repo)


## 4. Remote Repository
### 4.1. Create a Remote GitHub Repository
请创建一个**属于你的** GitHub Repo, 该 Repo 将作为 Remote Repo.  

**注意**: 目前 GitHub 上创建的 repo 默认分支名为 `main` (而非 `master`). 这是为了回应 Black Lives Matter 运动.

### 4.2. Clone GitHub Repository to Local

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

Clone 完成后, "D:/MyProjects" 内将出现一个新的文件夹, 该文件夹名与 GitHub repo 的名称相同;  
文件夹内部存在一个隐藏的 .git 文件夹, 因此该文件夹是一个 Git repo, 并且该 Git repo 连接到了 remote GitHub repo.

将终端路径切换到 clone 下来的文件夹内部, 该文件夹是我们的工作区, 也就是真正的项目文件夹.

**注意**: Clone 下来的 GitHub repo 实际上已经是一个 Workspace + Git repo 的结构, 其中 Git repo 连接到了 remote GitHub repo.

### 4.3. Link Your Local Git Repository to Remote GitHub Repository


### 4.4. Push Modifications to Remote Repository

让我们做个练习吧,  

Clone 一个 GitHub repo 到本地 ([连接: 如何做]()), 或者将一个 local repo 连接到 GihtHub repo ([链接: 如何做]()).

总之你应该有一个 workspace + Git repo, 同时 Git repo 连接到了 GitHub repo 的结构.

请先在 workspace 创建一个 "SHUSHU.txt" 文件, 然后将终端路径切换到 workspace 内.

在 [3.2. Commit Your Modifications to Local Repository](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#32-commit-your-modifications-to-local-repository) 中, 我们已经讲述了如何将本地的 modifications **commit** 至 local Git repo.  
请参考该节内容, 将 "我创建了 SHUSHU.txt" 这个 modification **commit** 到 local Git repo 中.

如果你成功了, 当再次输入 `git status` 时, 应该会出现类似下面的提示:

```
On branch main
Your branch is up to date with 'origin/main'
```

接着只要输入以下指令, 就能将 "我创建了 SHUSHU.txt" 这个 modification **push** 到 remote GitHub repo 上了 (请将 `<branch name>` 替换为 GitHub repo 中对应的分支名, 默认应该是 `main`):

```
git push origin <branch name>
```

刷新 GitHub 上的 Repo 页面, 能够发现 "SHUSHU.txt" 已经被同步至 (remote) GitHub repo.


### 4.5. Pull Modifications to Local Repository

当本地工作区 (local repo) 的项目版本落后于 Remote Repo (或者说 Remote Repo 中有新更新),  
就需要将 Remote Repo 中的 modifications **pull** 至 local.

具体来说, 打开终端, 切换路径到工作区内;

你需要确保自己的 workspace 有 workspace + Git repo, 同时 Git repo 连接到了 GitHub repo 的结构;  
你可以通过 [Clone GitHub Repository to Local]() 或者 [Link Your Local Git Repository to Remote GitHub Repository]() 完成这个结构.

然后输入命令:
```
git pull
```
即可将 GitHub repo 中的 modifications **pull** 至 local.

### 4.4. Fork Other's Repository

如果你不是项目的直接合作者, 必须要 **fork** 他人的项目成为你自己的项目后才能通过 **pull request** 的方式进行贡献.

本节先讲如何 **fork** 他人的项目 (GitHub Repo).

打开 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) 主页, 如 Fig.2 所示:

<p align="center">
<img src=https://github.com/1051727403/SHU-CS-Source-Share/assets/88996356/6d116aab-59ca-4cd2-92f6-50a0670ae278 width=800><br>
Figure 2. 点击右上角 Fork
</p>

点击 Fork, 将本项目的 GitHub repo fork 至你的个人储存库中.

Fork 完成后, 你个人的储存库中会出现一个新的与 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) 同名的 Github Repo, 如 Fig.3 所示:

<p align="center">
<img src=https://github.com/1051727403/SHU-CS-Source-Share/assets/88996356/91bbf995-948d-4127-924c-e28a580e0ea0 width=800><br>
Figure 3. Fork 完之后会跳转到你的 GitHub repo.
</p>

我们需要关注三个部分:

1. 表示这个 repo 的所有者是你, 是你从 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) fork 过来的拷贝
2. 当你对你的 fork 来的拷贝 repo 进行了一些更改 ([链接: 如何对自己的 Remote Repo 提交 modification](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#43-push-modifications-to-remote-repository)), 可以通过 contribute 按钮打开一个 pull request; 这个 pull request 是对 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) 的 request, 简而言之是希望 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) 同意将你的 modification 从你的这份拷贝 repo 中同步到 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share).
3. 与 2 相反, 如果 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) 做了一些更新, 你需要通过 sync 按钮将这些 modifications 同步至你的 fork 来的拷贝 repo 中; 之后再 pull 至你的 local repo.
