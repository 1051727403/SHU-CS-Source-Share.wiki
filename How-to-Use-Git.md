# How to Use Git
## 0. 基础内容

下表中的词在本文都会以英文形式出现:

|名称|译名|意义|
|:---:|:---:|:---:|
|Git|/|分布式版本控制系统, 通俗地说是帮你在开发中管理不同版本的项目的软件|
|GitHub|/|基于 web 的版本控制 (version control) 和协作平台, 通俗的说是个程序员上传分享代码的网盘|
|Workspace|工作区|你在开发一个项目, 这个项目的所有内容一定统一存放在一个根目录 (root directory) 中, 这个根目录就是当前项目的工作区|
|Local Git Repository|本地 Git 储存库|附属于工作区的一个本地 "repo", 储存了当前项目的不同版本, 分支等信息|
|Modification|改动|添加/删除/移动 wrokspace 中的文件, 或改动其中的内容|
|Version|版本|当项目中出现改动|
|Remote (GitHub) Repository|远程储存库|相当于本地 Git 储存库的镜像 (类似于一个网盘); 如果本地储存库有改动, 则需要 push 到远程储存库, 反之 remote 有改动要 pull 到本地|
|Staged Area|缓存区|用来**缓存**你将要提交至本地 Git 储存库的改动(提交成功后, 会作为一个版本保存在本地 Git 储存库中)|
|Add|/|将改动从工作区 add 到缓存区|
|Commit|/|确认缓存区中的内容, 即: "新的版本中有哪些改动"; 确认后提交给本地 Git 储存库后成为一个新 version|
|Push|/|将新版本 push 至远程储存库, 或者说是 "将改动同步到远程储存库"|
|Pull|/|将远程储存库中的新版本(改动) 同步到本地 Git 储存库和工作区|

请注意:
- 整个项目放在一个文件夹内, 项目的根目录就是你的工作区.
- 工作区内部包含项目的所有文件, 以及一个隐藏的名为 ".git" 的文件夹, 该文件夹即项目的本地 Git 储存库.
- 本地 Git 储存库是**本地的储存库**, 即你可以在本地完成版本控制 (记录所有改动, 便于: 版本回退, 开发过程记录, 多设备部署同步等).
- 本地 Git 储存库可以连接到远程储存库 (例如 GitHub 储存库), 上传/下载新的版本 (改动), 类似于网盘的同步操作.
- GitHub 属于远程储存库 的一种, 但其实也有其他的远程储存库, 例如国内的 Gitee.

## 1. 下载 & 安装 Git

Linux 用户可以直接通过 `sudo apt install git` 安装 git.

Windows 用户可以在 [Git 官网](https://git-scm.com/downloads) 下载安装最新版本 Git.

- **注意**: 本文只解释如何使用 **Git Bash (终端)** 进行版本控制.

无论是 Windows 还是 Linux, 只要系统带图形界面, 都可以在工作区 文件夹的空白处右键;  
在弹出菜单中, Linux 用户请选择打开终端 (terminal), 而 **Windows 用户请选择打开 git bash**.

此时终端的打开路径将是工作区 文件夹的路径.

> 如果不带图形界面, 请打开终端 cd 到工作区 文件夹的路径去.

- **为了方便书写, 后文统一使用 "终端" 一词, Windows 用户需要明白这是指 git bash 而不是 cmd 或者 powershell.**  
- **为了方便书写, 后文统一使用 "终端" 一词, Windows 用户需要明白这是指 git bash 而不是 cmd 或者 powershell.**  
- **为了方便书写, 后文统一使用 "终端" 一词, Windows 用户需要明白这是指 git bash 而不是 cmd 或者 powershell.**

输入以下命令检查 git 版本:

```
git -v
```

## 2. Settings
### 2.1. User

当利用 Git 进行版本管理并希望 commit 一些改动时, 需要提供 user 的信息;  
具体来说, 你需要设置 (local to工作区 或 global 的) :

- `user.name`
- `user.email`

**你的所有 commit 记录中都会包含你设定的 user 信息.**  

如果设置了全局 user 信息, 那么当你在其他的工作区 (默认工作区 已创建相应 Git repo) 利用 Git 进行版本控制时,  
会始终使用已设置的全局信息 (除非取消了全局设定 或 设定了特定工作区 的 user 信息).  

设定全局 user 信息的方法如下.

在任意位置打开终端, 输入以下指令设置 `user.name`:

```
git config --global user.name "your_name"
```

接着输入以下指令设置 `user.email`:

```
git config --global user.email "your_email@example.com"
```

如果只想设置当前工作区的 user 信息, 请将终端的路径切换到工作区 的路径下, 例如:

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

### 2.2. (Deprecated) Proxy for HTTP and HTTPS

**你应该使用 SSH 连接远程储存库 ([4.3. Clone GitHub Repository to Local - SSH](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#43-clone-github-repository-to-local---ssh)) 而不是 HTTP/HTTPS.**

由于远程储存库 的服务器 (例如 GitHub) 可能位于国外, 因此有时需要设置代理才能稳定连接.  

本节提供 http/https 代理的设置方式.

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

请先根据 [4.3. Clone GitHub Repository to Local - SSH](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#43-clone-github-repository-to-local---ssh) 生成一份能连接至 GitHub 账户的 ssh key.

在 ~/.ssh/ 路径下打开名为 "config" 的文件,  
在 [4.3. Clone GitHub Repository to Local - SSH](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#43-clone-github-repository-to-local---ssh) 中, 我们已经写了一些内容去配置 ssh key.  

请做出如下更改以设置 ssh proxy (`<IP>` 和 `<PORT>` 请替换为对应代理 ip 和端口):

```
Host github.com
  Hostname github.com
  User git
  ProxyCommand connect -S <IP>:<PORT> %h %p   # Add here to set ssh proxy
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/your_key_name
```

## 3. 本地 Git 储存库
### 3.1. 在工作区内创建本地 Git 储存库

你可以为任意一个工作区创建一个本地 Git 储存库, 进而进行版本控制.

将终端路径设置为工作区路径, 输入以下指令可以将当前工作区创建为一个本地 Git 储存库:

```
git init
```

<p align="center">
<img src=imgs/003.png width=80%><br>
Figure 1. git init 做了什么
</p>

在 Fig.1 中, 由于我们刚刚创建了一个 Git 储存库, 但还没告诉储存库: "**你应该去跟踪工作区里的 main.cpp 的改动.**"  
因此 Git 储存库会告诉你: "**我没有跟踪 (Untracked) 你的工作区里叫 'main.cpp 的文件.**"

### 3.2. 将改动 commit 至本地 Git 储存库

当工作区内的某些文件出现改动, 在终端输入以下命令可以查看详细信息:

```
git status
```

对于 Fig. 1 的情况, 终端会输出类似于 "Untraked files: main.cpp" 的提示.

可以利用以下命令将工作区内的改动 **add** 到缓存区(add 后, 改动还没被正式记录下来, 只是被缓存了):

```
git add <File Path>
```

<p align="center">
<img src=imgs/004.png width=80%><br>
Figure 2. git add 做了什么
</p>


接着利用以下命令可以正式将改动 **commit** 到本地 Git 储存库:

```
git commit -m "<Message>"
```

<p align="center">
<img src=imgs/005.png width=80%><br>
Figure 3. git commit 做了什么
</p>

参考 Fig.3, **commit** 完成后, 当前的**工作区内的所有内容**将成为一个**版本**, 记录在本地 Git 储存库中.

接着我们修改 main.cpp 中的内容 (比如写两行代码),  
同时在工作区内又新建一个 tool.cpp;  
在终端输入 `git status` 命令,  
会提示 main.cpp 处于 **Modified** 的状态, 而 tool.cpp 处于 **Untracked** 的状态.

此时输入以下命令将**所有的更改** (包括 Modified 和 Untracked) 都 add 进缓存区:

```
git add .
```

然后输入以下命令 commit 缓存区的更改:

```
git commit -m "<Message>"
```

<p align="center">
<img src=imgs/006.png width=80%><br>
Figure 4. commit 第二个版本
</p>

如 Fig.4 所示, 我们 commit 了工作区中所有的更改,  
于是在本地 Git 储存库中创建了第二个版本;  
这个版本是当前项目的最新版本.

之后的开发过程中如果出现问题, 可以进行**版本回退**, 这里不多赘述.


## 4. 远程 (GitHub) 储存库
### 4.1. 创建一个远程 GitHub 储存库

<p align="center">
<img src=imgs/007.png width=100%><br>
Figure 5. 如何创建一个远程 GitHub 储存库
</p>

1. 输入 GitHub 的网址进入首页并登录.
2. 点击左侧的 `New` 按钮创建一个新储存库.
3. 给储存库取个名字.
4. 写一个对于当前储存库的简短介绍.
5. 选择是否公开储存库, 如果不公开, 除了你以外别人都无法看到你的储存库.
6. 选择是否添加一个 README 文件, 相当于对自己储存库的详细介绍文件. README 文件会展示在储存库的首页.
7. 选择是否添加 .gitignore 文件; 目的是强制地不跟踪项目中的某些文件; 这个有机会细说吧.
8. 选择一个 licence, 也就是告诉别人可以怎么使用你的代码: 能不能进行商业行为, 能不能直接复制你的代码不注明你是作者之类的.
9. GitHub 上目前把默认分支名从 master 改成 main 了, 这是为了回应 Black Lives Matter 运动; 由于本文不会详细谈关于分支的内容, 这个设置的影响不是特别大, 可以直接忽略.
10. 上面 9 步设置完后, 点右下角 `Create repository`, 你就能成功创建一个远程 GitHub 储存库, 并且跳到储存库的首页了 :) .

- **注意**: GitHub 上创建的 repo 默认分支名为 `main` (而非 `master`).

### 4.2. (Deprecated) Clone GitHub Repository to Local - HTTPS

**你应该使用 SSH 连接远程储存库 ([4.3. Clone GitHub Repository to Local - SSH](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#43-clone-github-repository-to-local---ssh)) 而不是 HTTP/HTTPS.**

如 Fig.1 所示, 在 repo 主页点击 `<> Code` 图标 (绿色), 在弹出窗口复制 https url.

<p align="center">
<img src=imgs/001.png width=400><br>
Figure 1. 点击绿色 Button 后点击红圈内的正方形 Button 复制 HTTPS URL.
</p>

打开终端, 将路径切换到本地的某个文件夹下, 例如: 

```
cd D:/MyProjects
```

输入以下指令将你刚刚创建的 GitHub Repo **clone** 至本地 (请将 `<Your Repo's URL>` 替换为上一步你复制的内容):

```
git clone <Your GitHub Repo's URL>
```

> 如果出现网络连接或者端口错误, 可以参考 [2.2. (Deprecated) Proxy for HTTP and HTTPS](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#22-deprecated-proxy-for-http-and-https) 设置代理.

Clone 完成后, "D:/MyProjects" 内将出现一个新的文件夹, 该文件夹名与 GitHub 上你创建的 GitHub repo 的名称相同;   

文件夹内部存在一个隐藏的 .git 文件夹, 因此该文件夹是一个 Git repo, 并且该 Git repo 连接到了 remote GitHub repo.

将终端路径切换到 clone 下来的文件夹内部, 该文件夹是我们的正式工作区, 也就是真正的项目文件夹.

**注意**: Clone 下来的 GitHub repo 实际上已经是一个工作区 + Git repo 的结构, 其中 Git repo 连接到了 remote GitHub repo, 也就是你在 GitHub 上创建的那个.

### 4.3. Clone GitHub Repository to Local - SSH

目前有两种主流的算法生成密钥, 一种是 rsa, 另一种是 ed25519.

> ed25519 是一种 ECC 算法, 比起传统的 rsa 更加现代化和高效.

本文使用 ed25519 算法生成密钥.

**Step 1**

在任意位置右键打开终端, 输入以下命令:

```
ssh-keygen -t ed25519 -C "write some comments here" -f ~/.ssh/your_key_name
```

命令解释:
- `ssh-keygen` 表示生成 ssh 密钥
- `-t ed25519` 表示使用 ed25519 算法; 如果使用 rsa 算法, 建议输入 `-t rsa -b 4096`, 即生成 4096 bits 的密钥
- `-C "write some comments here"` 是对该密钥的说明, 引号内可以填写任何文字;
- `-f ~/.ssh/your_key_name` 指出了密钥的生成路径以及密钥的文件名 (可以按需更改), 文件名可以依据自己的需求更改, 生成的密钥可在 ~/.ssh/ 路径下找到

**Step 2**

输入命令后终端提示设置密码, 建议设置一个密码;

- **注意**: 在你输入密码时, 终端的界面上不会显示出白色的输入内容字符 (看起来和没输入一样), 这是对周围环境的防范.

再次输入与刚刚相同的密码, 匹配成功后显示密钥成功生成, 并输出了密钥的指纹和随机图像. 可以忽略这些内容.

**Step 3**

进入 ~/.ssh/ 这个路径 (里面应该有你前面创建的密钥文件),  
新建一个文件, 取名为 "config" (不要保留任何后缀名),  
在文件内输入以下内容 (按需修改 `your_key_name`) 以设置你的 ssh 密钥:

```
Host github.com
  Hostname github.com
  User git
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/your_key_name
```

> 待确认? Linux 可能需要额外安装 "connect-proxy"

**Step 4**

复制 ~/.ssh/ 文件夹下 your_key_name.pub 的所有内容 (Linux 建议用 xclip 复制) (复制的内容就是公钥)

打开 Github 个人主页,  
在 Settings 页面左侧栏中找到 SSH and GPG keys,  
点击右侧按钮 New SSH key,  
随便取个 Title,  
在 Key 的输入框中粘贴刚刚复制的公钥.

回到电脑, 任意位置打开终端, 输入以下命令:

```
ssh -T git@github.com
```

终端提示输入密码, 输入刚才设置的密码.
  
之后会提示该密钥还没被授权, 提问是否授权; 输入 `yes` 后回车.

接着会有类似于: `Hi jamesnulliu! You've successfully authenticated, but GitHub does not provide shell access.` 的提示.

如果提示: `git@github.com: Permission denied (publickey)`,  
可能是网络连接失败, 可以再试几次,  
或者参考 [2.3. Proxy for SSH](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#23-proxy-for-ssh) 设置代理.

以上步骤完成后, [4.1. Create a Remote GitHub Repository](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#41-create-a-remote-github-repository) 中我们已经创建了一个人的 GitHub repo,  

参考 Fig.2 复制仓库地址: 

<p align="center">
<img src=imgs/002.png width=400><br>
Figure 2. 点击绿色 Button 后点击红圈内的正方形 Button 复制仓库地址.
</p>

打开终端, 将路径切换到本地的某个文件夹下, 例如: 

```
cd D:/MyProjects
```

输入以下指令将你刚刚创建的 GitHub Repo **clone** 至本地 (请将 `<Your Repo's Address>` 替换为上一步你复制的仓库地址):

```
git clone <Your GitHub Repo's Address>
```

> 如果出现网络连接或者端口错误, 可以参考 [2.3. Proxy for SSH](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#23-proxy-for-ssh) 设置代理.

Clone 完成后, "D:/MyProjects" 内将出现一个新的文件夹, 该文件夹名与 GitHub 上你创建的 GitHub repo 的名称相同;   

文件夹内部存在一个隐藏的 .git 文件夹, 因此该文件夹是一个 Git repo, 并且该 Git repo 连接到了 remote GitHub repo.

将终端路径切换到 clone 下来的文件夹内部, 该文件夹是我们的正式工作区, 也就是真正的项目文件夹.


### 4.4. Link Your Local Git Repository to Remote GitHub Repository

有时候我们希望把工作区 中已有的项目链接到一个新的远程储存库 中,  
推荐的做法是参考 [4.3. Clone GitHub Repository to Local - SSH](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#43-clone-github-repository-to-local---ssh) clone 一个空 repo 下来,  
接着把工作区 中的所有东西复制到 clone 下来的 repo 中,  
参考 [3.2. Commit Your改动to Local Git Repository (to Be a Version)](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#32-commit-your-改动-to-local-git-repository-to-be-a-version) commit 你的 改动,  
最后参考 [4.5. Push改动to远程储存库sitory](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#45-push-改动-to-remote-repository) 将本地 Git 储存库中记录的改动同步到远程储存库.

但是如果你的工作区 中通过 [3.1. Initialize Local Git Repository](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#31-initialize-local-git-repository) 已经建立了一个 local Git repo,  
还有一种做法可以直接将这个本地 Git 储存库链接到 remote Github repo;  
本节将探讨这个问题.

在 GitHub 上创建一个个人的空 repo 取名为 "remote_test_4_4",  
在本地创建一个空文件夹 "local_test_4_4" 作为项目文件夹.

参考 [3.1. Initialize Local Git Repository](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#31-initialize-local-git-repository) 将 "local_test_4_4" 初始化为一个 local Git repo.  

在 "local_test_4_4" 中创建一个文件, 参考 [3.2. Commit Your改动to Local Git Repository (to Be a Version)](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#32-commit-your-改动-to-local-git-repository-to-be-a-version) commit 该 modification 到 local Git repo.

复制你刚刚创建的 GitHub repo 的 ssh 地址.

将终端路径切换到 "local_test_4_4" 内, 通过以下命令将 origin 指向远程储存库 (将 `<your远程储存库 address>` 改为复制的地址):
```
git remote add origin <your远程储存库 address>
```

假设远程储存库 的默认分支名为 `main`, 先 pull远程储存库 中的内容:
```
git pull origin main
```

将本地储存库的分支切换到 `main` :
```
git checkout main
```

将 local 的 main 分支与 remote 的 main 分支连接:
```
git branch --set-upstream-to=origin/main main
```

### 4.5. Push改动to远程储存库sitory

请先参考 [4.3. Clone GitHub Repository to Local - SSH](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#43-clone-github-repository-to-local---ssh) clone 一个远程储存库 到本地,  
或者参考 [4.4. Link Your Local Git Repository to Remote GitHub Repository](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#44-link-your-local-git-repository-to-remote-github-repository) 建立一个本地 Git 储存库和远程储存库 的连接.

总之你应该有一个工作区 + local Git repo, 同时本地 Git 储存库连接到了 remote GitHub repo 的结构.

请先在工作区 创建一个 "SHU.txt" 文件, 然后将终端路径切换到工作区 内.

在 [3.2. Commit Your改动to Local Repository](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#32-commit-your-改动-to-local-git-repository-to-be-a-version) 中, 我们已经讲述了如何将本地的改动**commit** 至 local Git repo.  
请参考该节内容, 将 "我创建了 SHUSHU.txt" 这个 modification **commit** 到本地 Git 储存库中.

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


### 4.6. Pull改动to Local Repository

当本地工作区 (local repo) 的项目版本落后于远程储存库 (或者说远程储存库 中有新更新),  
就需要将远程储存库 中的改动**pull** 至 local.

具体来说, 打开终端, 切换路径到工作区内;

你需要确保自己的工作区 有工作区 + Git repo, 同时 Git repo 连接到了 GitHub repo 的结构;  
你可以通过参考 [4.3. Clone GitHub Repository to Local - SSH](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#43-clone-github-repository-to-local---ssh) clone 一个远程储存库 到本地, 或者参考 [4.4. Link Your Local Git Repository to Remote GitHub Repository](https://github.com/1051727403/SHU-CS-Source-Share/wiki/How-to-Use-Git#44-link-your-local-git-repository-to-remote-github-repository)来完成这个结构.

然后输入命令:
```
git pull
```
即可将 GitHub repo 中的改动**pull** 至 local.

### 4.7. Adding Sub-Modules