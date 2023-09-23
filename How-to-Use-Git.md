# How to Use Git
## 0. 基本概念和定义

下表中的词在本文都会以英文形式出现:

|名称|译名|意义|
|:---:|:---:|:---:|
|Git|/|分布式版本控制系统, 通俗地说是帮你在开发中管理不同版本的项目的软件|
|GitHub|/|基于 web 的版本控制 (version control) 和协作平台, 通俗的说是个程序员上传分享代码的网盘|
|Workspace|工作区|你在开发一个项目, 这个项目的所有内容一定统一存放在一个根目录中, 这个根目录就是当前项目的工作区|
|Staged Area|缓存区|用来缓存你接着要提交至 Git repo 的新一个 version (或者说你想要更新的 modifications)|
|Local Git Repository|本地 Git 储存库|附属于工作区的一个本地 "repo", 储存了当前项目的不同版本, 分支等信息|
|Remote Repository|远程储存库|相当于本地 Git Repo 的镜像 (类似于一个网盘), local repo 改了需要 push 到 remote repo, remote 改了要 pull 到 local|
|Modification|改动|添加/删除/移动工作区的文件, 或改动其中的内容|
|Add|不译|将 modifications 从 workspace push 至 Staged Area|
|Commit|不译|确认 Staged Area 中的内容, 即要更新的 modifications, 提交给 Git repo 后成为一个新的 version|
|Push|不译|将新 version 推送至 remote repo, 或者说将更改同步到 remote|
|Pull|不译|将 remote repo 中新的 version (modifications) 同步到 local|

请注意:
- 整个项目放在一个文件夹内, 那么项目的根目录 (root directory) 就是 workspace.
- Workspace 内部有项目的所有文件, 以及一个隐藏的名为 ".git" 的文件夹, 即 Git repo.
- Git repo 是本地的 (local), 即你可以在本地完成 version control (记录所有 modifications, 便于版本回退, 开发记录, 多设备部署同步等).
- Git repo 可以连接到 remote repo, 上传/下载新的 modifications, 类似于网盘的同步.
- GitHub 属于 remote repo, 但其实也有其他的 remote repo, 例如国内的 Gitee.

## 1. Download & Install
[Git 官网](https://git-scm.com/downloads) 给出了各系统下载安装 Git 的方式, 请选择最新版本安装.

- **注意**: 本文只解释如何使用 **Git Bash (终端)** 进行版本控制.
- **注意**: Linux 用户可以直接通过 `sudo apt install git` 安装 git.

无论是 Windows 还是 Linux, 如果系统带图形界面, 都可以在 workspace 文件夹的空白处右键;  
在弹出菜单中, Linux 用户请选择打开终端 (terminal), 而 **Windows 用户请选择打开 git bash**.

**为了方便书写, 后文统一使用 "终端" 一词, Windows 用户需要明白这是指 git bash 而不是 cmd 或者 powershell.**

打开后应该可以发现终端的路径已经切换至 workspace 路径, 无需额外调用 'cd' 命令.

输入以下命令检查 git 版本:
```
git -v
```

## 2. Settings
### 2.1. User

当利用 Git 进行版本管理并希望 commit 一些 modifications 时, 需要提供提交者 (user) 的信息;  
具体来说, 你需要设置 (工作区或全局的) :

- user.name
- user.email

**你的所有 commit 记录中都会包含你设定的 user 信息.**  

如果设置了全局 user 信息, 那么当你在其他的 workspace 利用 Git 进行 version control 时,  
会始终使用已设置的全局信息 (除非取消了全局设定 或 设定了特定 workspace 的 user 信息).  

设定全局 user 信息的方法如下.

任意位置打开终端, 输入以下指令设置 `user.name`:
```
git config --global user.name "your_name"
```
接着输入以下指令设置 `user.email`:
```
git config --global user.email "your_email@example.com"
```

如果只想设置当前工作区的 user 信息, 请将终端的路径切换到 workspace 的路径下, 例如:
```
cd D:/project/my_test_repo
```

然后输入:
```
git config user.name "your_local_name"
```

以及
```
git config user.email "your_local_email@example.com"
```

### 2.2. Proxy for HTTP and HTTPS
由于 remote repo 的服务器 (例如 GitHub) 可能位于国外, 因此有时需要设置代理才能稳定连接.  

这里只提供 http/https 代理的设置方式 (面向 Windows),  

Linux 用户建议使用 ssh 连接 remote repo, 可以暂时跳过本节, [后文]() 会与连接方式一起解释.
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

### 2.3. Proxy for SSH



## 3. (Local) Git Repository
### 3.1. Initialize (Local) Git Repository

将终端路径设置为 workspace 路径, 输入以下指令可以将当前 workspace 创建为一个 local Git repo.  

```
git init
```

**Git repo 可以记录开发过程中 version, branch 等信息.**

### 3.2. Commit Your Modifications to (Local) Git Repository to Be a Version

当 workspace 内发生 modifications, 在终端输入以下命令可以查看详细信息:

```
git status
```

可以利用以下命令将 workspace 内的 modifications **add** 到 Staged Area (add 后, modifications 还没被正式记录下来, 只是被缓存了):

```
git add <Your modified file's path>
```

接着利用以下命令可以正式将 modifications **commit** 到 Local Repository:

```
git commit -m "Write Some Message Here to Explain What has Been Modified"
```

**commit** 完成后, 当前的 workspace 内的所有内容将成为一个 **version**, 之后如果开发出现问题, 可以进行 **版本回退**, 这里不多赘述.

- **注意**: 只有将 modifications **commit** 到 local Git repo 后, 才能进一步 **push** 到 remote repo (如 GitHub Repo)


## 4. Remote Repository
### 4.1. Create a Remote GitHub Repository

**Linux 用户请跳转至 (4.3. Clone GitHub Repository to Local - SSH)[]**.

请创建一个**属于你的** GitHub Repo, 该 Repo 将作为 Remote Repo.  

**注意**: 目前 GitHub 上创建的 repo 默认分支名为 `main` (而非 `master`). 这是为了回应 Black Lives Matter 运动.

### 4.2. Clone GitHub Repository to Local - HTTPS

如 Fig.1 所示, 在 repo 主页点击 `<> Code` 图标 (绿色), 在弹出窗口复制 https url.

<p align="center">
<img src=https://github.com/1051727403/SHU-CS-Source-Share/assets/88996356/644730e0-74e3-4035-bcc1-f1fa01e093b3 width=400><br>
Figure 1. 点击绿色 Button 后点击红圈圈出的 Button 复制 URL.
</p>

打开终端, 将路径切换到本地的某个文件夹下, 例如: 

```
cd D:/MyProjects
```

输入以下指令将 GitHub Repo **clone** 至本地 (请将 `<Your Repo's URL>` 替换为上一步你复制的内容):

```
git clone <Your GitHub Repo's URL>
```

> 如果出现网络连接或者端口错误, 可以参考 [Settings-Proxy](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#22-proxy).

Clone 完成后, "D:/MyProjects" 内将出现一个新的文件夹, 该文件夹名与 GitHub repo 的名称相同;   

文件夹内部存在一个隐藏的 .git 文件夹, 因此该文件夹是一个 Git repo, 并且该 Git repo 连接到了 remote GitHub repo.

将终端路径切换到 clone 下来的文件夹内部, 该文件夹是我们的正式 workspace, 也就是真正的项目文件夹.

**注意**: Clone 下来的 GitHub repo 实际上已经是一个 Workspace + Git repo 的结构, 其中 Git repo 连接到了 remote GitHub repo.

### 4.3. Clone GitHub Repository to Local - SSH

### 4.4. Link Your Local Git Repository to Remote GitHub Repository


### 4.5. Push Modifications to Remote Repository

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


### 4.6. Pull Modifications to Local Repository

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

### 4.7. Fork Other's Repository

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

1. ① 表示这个 repo 的所有者是你, 是你从 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) fork 过来的拷贝
2. 当你对你的 fork 来的拷贝 repo 进行了一些更改 ([链接: 如何对自己的 Remote Repo 提交 modification](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#43-push-modifications-to-remote-repository)), 可以通过 ② contribute 按钮打开一个 pull request; 这个 pull request 是对 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) 的 request, 简而言之是希望 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) 同意将你的 modification 从你的这份拷贝 repo 中同步到 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share).
3. 与 2 相反, 如果 [SHU-Course-Sorce-Share](https://github.com/1051727403/SHU-CS-Source-Share) 做了一些更新, 你需要通过 ③ sync 按钮将这些 modifications 同步至你的 fork 来的拷贝 repo 中; 之后再 pull 至你的 local repo.
