# 双系统安装指南：Windows + Ubuntu 20.04 + ROS1 Noetic + ZED

> 写给零基础的读者：每一步都写了“点哪里、输什么命令、看到什么算成功”。
> 目标机器：你的笔记本（Windows 11 家庭版，Intel i7-14650HX，内存 16GB，NVMe 固态硬盘 953.9GB，NVIDIA GeForce RTX 5060 Laptop GPU + Intel 核显，C 盘剩余约 374GB）。
> 任务来源：实验室师哥要求装双系统 Ubuntu 20.04，之后装 ROS1（Noetic）、MoveIt、Serial、Arduino IDE、GCC、G++、CMake、ZED SDK、ZED ROS Wrapper、CUDA，至少留 200GB 空间。
> 编写时间：2026-11-07；复核时间：2026-11-07（逐条对照官方文档复核并修正过，改动见文末未核实清单）。资料来源见文末“官方资料链接”，只用官方或可信来源，没有盗版链接。

## 写在前面：先读这三条红线

1. **先备份，再动手。** 分区和装系统有小概率出意外，重要资料（作业、照片、代码）先拷到移动硬盘或网盘。没备份就不要开始。
2. **安装类型千万别选“清除整个磁盘并安装 Ubuntu”。** 那会把 Windows 和所有资料全删掉。只选“与 Windows Boot Manager 共存安装 Ubuntu”。
3. **ZED SDK 必须装 v4.1 版，不能装最新版。** 因为 ROS1 版的 ZED ROS Wrapper 已经停止维护，它的最后一个版本只认 ZED SDK v4.1。装了新版 SDK，Wrapper 编译会失败。这是最容易踩的坑。

## ⚠️ 2026-11-07 复核发现：先停在第 13 步，别直接装 ZED

**你的 RTX 5060 和师哥清单里的 ZED SDK v4.1 存在官方确认的冲突，今天（2026-11-07）复核时查到的：**

- RTX 5060 是 Blackwell 架构，算力 12.0（sm_120），按 NVIDIA 官方矩阵，Blackwell 从 CUDA 12.8 起才支持。
- ZED SDK v4.1 是 2024 年 9 月 10 日发布的（v4.1.4），下载页上只有 CUDA 11（11.1 及更新）和 CUDA 12 两个版本，没有 CUDA 12.8 的安装包。
- Stereolabs 官方论坛工作人员明确回复：**ZED SDK 4.2 不支持 Blackwell GPU**，支持要等新版（需要 TensorRT 10 和 CUDA 12.8），而 RTX 50 系列的支持是加在 **ZED SDK 5.0** 里的；4.x 不会再回头补支持。v4.1 比 v4.2 还早，同样不支持。
- 所以按原计划在你这台电脑上装 ZED SDK v4.1，第 14 步很可能装得上、跑不起来（深度/神经网络模型优化失败，或报 GPU 不兼容），不是你操作错了，是版本本身不支持这块卡。

**怎么办（按这个顺序）：**

1. **第 0–13 步可以照常做**：双系统、Ubuntu、ROS1、MoveIt、串口、Arduino 都不受这个冲突影响。
2. **到第 14 步先停下，问师哥一句再动手**（下周去实验室时问，或发消息问）：“实验室的 ZED 是在实验室电脑上跑，还是要在我这台 RTX 5060 笔记本上跑？ZED SDK v4.1 官方说不支持 Blackwell（RTX 50 系），在我这台电脑上是不是要换方案——比如用实验室的旧显卡电脑跑 ZED，或者等 SDK 5.0？”
3. **不要为迁就 v4.1 去装 CUDA 12.8**：CUDA 12.8 对你的显卡是对的，但对 ZED SDK v4.1 是错的——v4.1 没有 CUDA 12.8 的安装包，两头不能同时满足，硬装只会多出一个冲突。第 10 步里原来写“以 12.8 为例”已经改成以 11.8 为例，见下文。
4. 如果师哥确认 ZED 就在实验室电脑上跑，那这份指南里第 14–15 步只在那台电脑上做，你的笔记本装到第 13 步就够了。

## 总流程和时间

| 阶段 | 做什么 | 大概要多久 |
|---|---|---|
| 准备 | 备份、关快速启动、查电脑设置 | 30 分钟 |
| 分区 | 从 C 盘分出 200GB | 10–20 分钟 |
| U 盘 | 下载镜像、做启动 U 盘 | 20–40 分钟（看网速） |
| 装 Ubuntu | 从 U 盘启动安装 | 20–30 分钟 |
| 装软件 | 驱动、CUDA、ROS、MoveIt、ZED | 1.5–3 小时（看网速） |

建议找一个不赶时间的下午做，全程插着电源。装不完也没关系，按章节一步一步来，每一步都有验证方法，卡住就停下来问师哥，不要硬闯。

---

## 第 0 步：装之前，先查清楚你电脑的现状

> 目的：确认 Windows 版本、启动方式、安全启动、BitLocker、磁盘类型。这一步不改任何东西，只看。

### 0.1 查 Windows 是 10 还是 11

- 按 `Win + R`，输入 `winver`，按回车。
- 弹出的窗口会写“Windows 10”或“Windows 11”以及版本号。记下来。
- **成功标志：** 看到了 Windows 版本号。

### 0.2 查启动方式（UEFI 还是传统 BIOS）和安全启动

- 按 `Win + R`，输入 `msinfo32`，按回车。
- 在“系统摘要”里找两行：
  - “BIOS 模式”：应该是 **UEFI**（新电脑基本都是 UEFI）。
  - “安全启动状态”：可能是“启用”或“未启用”，记下来。
- **成功标志：** 看到了这两行的值。后面第 9 步装显卡驱动时，安全启动如果是“启用”，需要多做一步 MOK 注册（第 9 步里会讲）。

### 0.3 查 BitLocker 有没有开（重要）

- 右键点“开始”按钮 → 选 **Windows PowerShell（管理员）**，点“是”允许。
- 输入下面这行，按回车：
  ```powershell
  manage-bde -status
  ```
- 看 C: 盘那一行：
  - 如果写“保护状态：保护已关闭”或“未加密”，没事，继续。
  - 如果写“保护状态：保护已启用”，**必须先暂停 BitLocker**：打开“控制面板 → 系统和安全 → BitLocker 驱动器加密”，点 C: 盘旁边的“暂停保护”。再把恢复密钥记下来（点“备份恢复密钥”存到 U 盘或打印出来）。不暂停就去改分区，开机时 Windows 可能要你输 48 位恢复密钥，输不出来就进不去系统。
- **成功标志：** 确认了 C: 盘没有开着 BitLocker，或者已经暂停保护并记下了恢复密钥。

### 0.4 查硬盘是基本磁盘还是动态磁盘

- 右键点“开始”按钮 → 选**磁盘管理**（或者按 `Win + R`，输入 `diskmgmt.msc`，按回车）。
- 在下半部分的磁盘列表里，右键点左边的“磁盘 0”→ 点“属性”→ 点“卷”选项卡。
- 看“分区形式”一行：应该是 **GPT**（UEFI 电脑）或 MBR。
- 再看磁盘 0 左边的字：如果写的是“基本”，没事；如果写的是“动态”，**先停下来问师哥**——Ubuntu 安装器不能直接给动态磁盘分区，改回基本磁盘会丢数据，不要自己动手。
- **成功标志：** 确认磁盘是“基本”，分区形式是 GPT（大概率是）。

### 0.5 准备一个 8GB 以上的空 U 盘

- U 盘里不要留重要东西，做启动盘会把 U 盘全部清空。
- Ubuntu 20.04 的镜像约 4.1GB，8GB 的 U 盘足够。

---

## 第 1 步：备份重要资料

- 把桌面、文档、下载、代码、照片里重要的东西，拷到移动硬盘或网盘。
- 特别要备份：还没交的作业、实验数据、你的 Python 代码、浏览器收藏夹（可以导出）。
- **成功标志：** 拔掉移动硬盘前，在另一台电脑或手机上确认备份文件能打开。

---

## 第 2 步：关 Windows 快速启动、关休眠

> 为什么要关：快速启动会让 Windows 关机时不是真的关机，而是半休眠，Ubuntu 安装器会认不出来 Windows 分区，甚至“与 Windows 共存安装”这个选项直接消失。

### 2.1 关快速启动

- 打开“控制面板”→“硬件和声音”→“电源选项”→ 左边点“选择电源按钮的功能”。
- 点“更改当前不可用的设置”。
- 把“启用快速启动（推荐）”前面的勾**取消**。
- 点“保存修改”。
- **成功标志：** 那个勾已经没了。

### 2.2 关休眠（顺便腾出空间）

- 右键点“开始”按钮 → 选 **Windows PowerShell（管理员）**。
- 输入下面这行，按回车：
  ```powershell
  powercfg /hibernate off
  ```
- 这行命令没有输出就是正常的。它会删掉休眠文件，能腾出十几 GB 空间，也方便下一步压缩 C 盘。
- **成功标志：** 命令执行完没有报错。

### 2.3 彻底关机一次

- 点开始菜单 → 电源 → 关机（不要点“重启”，要彻底关机）。
- 等电脑完全关掉，再按电源键开机，确认 Windows 能正常进。
- **成功标志：** 正常关机、正常开机。

---

## 第 3 步：给 Ubuntu 分区——从 C 盘分出约 200GB

> 目标：C 盘现在剩余约 374GB，分 200GB 给 Ubuntu，Windows 还剩约 174GB，够用。师哥要求至少 200GB，就按 200GB 分。

### 3.1 压缩 C 盘

- 右键点“开始”按钮 → 选**磁盘管理**。
- 在下半部分找到 C: 盘，右键点它 → 选**压缩卷**。
- 等一会儿，会弹出一个窗口，里面有个“输入压缩空间量（MB）”的框。输入：
  ```
  204800
  ```
  （200 × 1024 = 204800 MB，也就是 200GB。）
- 点“压缩”，等它跑完（可能要几分钟）。
- **成功标志：** 磁盘管理下半部分出现一块黑色的、写着“200.00 GB 未分配”的区域。不要动它，不要给它新建分区，Ubuntu 安装时会自己用这块空地。

### 3.2 如果压缩不出 200GB，怎么办

先别慌，按顺序试：

1. **清理磁盘。** 在开始菜单搜“磁盘清理”，选 C: 盘，勾上能删的项；再点“清理系统文件”，把 Windows 更新留下的旧文件也清掉。
2. **确认休眠已经关了。** 回到第 2.2 步，重新跑一遍 `powercfg /hibernate off`。
3. **整理磁盘碎片。** 在开始菜单搜“碎片整理和优化驱动器”，选 C: 盘，点“优化”，等它跑完再试一次压缩。
4. **把大文件挪走。** 比如游戏、大视频，暂时拷到移动硬盘，压缩完再拷回来。
5. **如果还是不够：** 先压缩出能压的最大值（比如 150GB），然后去问师哥能不能接受；不要自己把目标改小了就装——师哥要求 200GB 是有原因的（ROS + CUDA + ZED + 数据集很占地方）。

> 注意：不要用网上来路不明的分区工具，也不要动 C: 盘之外的恢复分区、EFI 分区。只动 C: 盘。

---

## 第 4 步：下载 Ubuntu 20.04.6 的镜像（ISO 文件）

> 只从官方地址下载，不要从网盘、论坛、贴吧下别人转发的 ISO。

### 4.1 下载

- 打开浏览器，去 Ubuntu 官方发布页：
  ```
  https://releases.ubuntu.com/20.04/
  ```
- 在文件列表里找到这一行，点它下载：
  ```
  ubuntu-20.04.6-desktop-amd64.iso
  ```
  （约 4.1GB。2023 年 3 月发布的 20.04.6 是 20.04 的最后一个修正版，装它就行，不用下更早的 20.04.0。）
- 如果官方站下载很慢，可以去清华大学开源软件镜像站找同一个文件（搜“清华镜像 ubuntu-releases 20.04”），但文件名必须一模一样：`ubuntu-20.04.6-desktop-amd64.iso`。
- **成功标志：** 下载完的文件大小约 4.1GB，名字是 `ubuntu-20.04.6-desktop-amd64.iso`。

### 4.2 校验文件有没有下坏（推荐做，花 1 分钟）

- 右键点“开始”按钮 → 选 **Windows PowerShell**。
- 先进入下载文件夹（假设文件在“下载”里）：
  ```powershell
  cd $env:USERPROFILE\Downloads
  ```
- 再跑校验命令：
  ```powershell
  CertUtil -hashfile ubuntu-20.04.6-desktop-amd64.iso SHA256
  ```
- 等它算完，会输出一串 64 位的字符。去 `https://releases.ubuntu.com/20.04/SHA256SUMS` 这个页面，找到 `ubuntu-20.04.6-desktop-amd64.iso` 后面那串字符，对一下。
- **成功标志：** 两串字符完全一样。一样就说明文件没下坏；不一样就重新下载，不要用坏文件做启动盘。

---

## 第 5 步：用 Rufus 把镜像写进 U 盘，做成启动 U 盘

> 提醒：这一步会清空 U 盘。确认 U 盘里没有重要东西再开始。

### 5.1 下载 Rufus

- 打开浏览器，去 Rufus 官网：
  ```
  https://rufus.ie
  ```
- 点最新版下载（一个几 MB 的 `.exe` 文件，不用安装，双击就能用）。注意不要点页面上的广告下载按钮，认准 rufus.ie 这个域名。
- **成功标志：** 下载到一个 `rufus-4.x.exe` 这样的文件（x 是版本号，以官网为准）。

### 5.2 写启动盘

- 把 U 盘插到电脑上。
- 双击打开 Rufus，如果弹出“是否允许在线检查更新”，点“是”或“否”都可以。
- 按下面这样设置：
  - **设备**：选你的 U 盘（一定要看清盘符和容量，别选成移动硬盘）。
  - **引导类型选择**：点旁边的“选择”按钮，找到第 4 步下载的 `ubuntu-20.04.6-desktop-amd64.iso`，点“打开”。
  - **分区方案**：选 **GPT**；**目标系统**：选 **UEFI（非 CSM）**。（如果你的电脑是老式的 Legacy BIOS，这里才选 MBR；但你的电脑几乎一定是 UEFI。）
  - 其他选项保持默认，不用动。
- 点**开始**。
- Rufus 会弹出提示说这个镜像是 ISOHybrid，问你用哪种模式：选 **“以 ISO 镜像模式写入（推荐）”**，点“确定”。
- 再弹出警告说 U 盘上的数据会被销毁：确认设备选对了，点“确定”。
- 等进度条走完（一般 5–10 分钟）。
- **成功标志：** Rufus 底部状态栏显示 **READY**（绿色）。到这一步，启动 U 盘就做好了。先不要拔 U 盘。

---

## 第 6 步：从 U 盘启动，安装 Ubuntu（和 Windows 共存）

### 6.1 从 U 盘启动电脑

- 电脑保持开机状态，U 盘插着，点开始菜单 → 电源 → **重启**。
- 电脑刚黑屏、出现品牌 logo 的时候，马上反复按进入启动菜单的键。不同品牌不一样：
  - 联想：F12；戴尔：F12；惠普：Esc 再按 F9；华硕：Esc 或 F8；小米/华为：F12。
  - **以开机画面下方的提示为准**，上面一般会写 “Press F12 for Boot Menu” 之类的话。如果按错了进了 Windows，就重新再试一次。
- 在启动菜单里，选带 **UEFI:** 字样的 U 盘那一项（比如 `UEFI: SanDisk` 或 `UEFI: KingstonDataTraveler`），按回车。
  - 注意：不要选不带 UEFI 字样的同一 U 盘，否则会以传统模式启动，后面容易出问题。
- **成功标志：** 屏幕出现 Ubuntu 的紫色启动界面，上面有 “Try Ubuntu” 和 “Install Ubuntu” 两个选项。
  - 如果 U 盘启动后黑屏、一直没画面：这是 RTX 5060 的常见情况——Ubuntu 20.04 自带的内核（5.15）里的开源 nouveau 驱动还不认 Blackwell 显卡。别慌，重启一次，在启动菜单选中 U 盘那一项后按 `e` 键，找到 `quiet splash` 那一行，在后面加上 `nomodeset`，再按 `F10`（或 `Ctrl + X`）启动；装完系统、装好 570-open 驱动之后就不需要这个参数了。实在进不去就停下来问师哥。

### 6.2 开始安装

- 在紫色界面选 **Install Ubuntu**，按回车。
- 语言：选“中文（简体）”，点“继续”。
- 键盘布局：保持默认的“汉语”，点“继续”。
- 无线网络：如果能连上 Wi-Fi 就连上（装的时候可以顺便下载更新）；连不上也没关系，选“我现在不想连接 Wi-Fi 网络”，点“继续”。
- 更新和其他软件：选**正常安装**，并勾上下面两项：
  - ☑ 安装 Ubuntu 时下载更新
  - ☑ 为图形或无线硬件，以及其他媒体格式安装第三方软件（这一项会帮你装上显卡驱动相关的东西，建议勾上）
  - 点“继续”。
- **安装类型——最关键的一步：**
  - 选 **“与 Windows Boot Manager 共存安装 Ubuntu”**（英文是 Install Ubuntu alongside Windows Boot Manager）。
  - ⚠️ 千万不要选“清除整个磁盘并安装 Ubuntu”，那会删掉 Windows。
  - 选好后点“继续”。安装器会显示一个分配空间的界面（一个可以拖的滑块）：确认分给 Ubuntu 的是约 200GB（也就是你第 3 步分出来的未分配空间）。如果数字不对，先停下来，不要点继续。
- 选择时区：在地图上点“上海”，或在框里输入 Shanghai，点“继续”。
- 设置用户名和密码：
  - “您的姓名”：填你的名字拼音，比如 `zhangsan`。
  - “计算机名”：默认就行。
  - “用户名”：填一个短的英文名，比如 `zhangsan`（以后进系统、输命令都用它，记好）。
  - 密码：设一个你记得住的，**一定要记下来**，以后每次 `sudo` 都要输它。
  - 选“登录时需要密码”。
  - 点“继续”。
- 然后就是等安装完成（一般 15–25 分钟），可以看着幻灯片介绍。
- 装完会提示“安装完成”，点**现在重启**。
- 重启时屏幕会提示 “Please remove the installation medium, then press ENTER”（请拔掉安装介质，按回车）：**拔掉 U 盘**，按回车。
- **成功标志：** 重启后出现一个黑底白字的启动菜单（GRUB 菜单），上面有 `Ubuntu` 和 `Windows Boot Manager` 两个选项，默认 10 秒后进 Ubuntu。

### 6.3 第一次进 Ubuntu 和 Windows，各验证一次

- 在 GRUB 菜单里，先让它默认进 Ubuntu（或者按上下键选 Ubuntu，按回车）。输入你设的密码，能进桌面就是成功。
- 再重启一次，在 GRUB 菜单里选 **Windows Boot Manager**，按回车，确认 Windows 还能正常进，文件都在。
- **成功标志：** 两个系统都能进，Windows 里东西没少。双系统到这里就算装好了。

---

## 第 7 步：进 Ubuntu 后先做基础设置——换国内源、更新系统

> 为什么要换源：Ubuntu 默认的软件源服务器在国外，在学校网下经常很慢甚至连不上。换成清华镜像站，下载速度会快很多。

### 7.1 打开终端

- 在 Ubuntu 桌面按 `Ctrl + Alt + T`，会弹出一个黑窗口，这就是终端（Terminal）。以后所有命令都在这里输。
- 先确认一下系统版本，输入：
  ```bash
  lsb_release -a
  ```
- **成功标志：** 输出里有 `Description: Ubuntu 20.04.6 LTS` 和 `Codename: focal`。

### 7.2 换成清华源

- 先备份原来的源文件：
  ```bash
  sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
  ```
  （输完会提示你输密码，输密码的时候屏幕上什么都不显示，这是正常的，输完按回车就行。）
- 打开源文件：
  ```bash
  sudo nano /etc/apt/sources.list
  ```
- 在打开的编辑器里，把原来的内容全部删掉，换成下面这几行（清华大学开源软件镜像站 Ubuntu 20.04 的源）：
  ```
  deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal main restricted universe multiverse
  deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates main restricted universe multiverse
  deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
  deb http://security.ubuntu.com/ubuntu/ focal-security main restricted universe multiverse
  ```
  （注：上面第四行安全更新源，按清华镜像站当前帮助页的建议写的是官方源 `security.ubuntu.com`，不是镜像站——清华帮助页明确说“不建议替换 security 源”。）
  - nano 的用法：`Ctrl + Shift + V` 可以粘贴；改完按 `Ctrl + O` 保存（再按回车确认），按 `Ctrl + X` 退出。
- 更新软件列表：
  ```bash
  sudo apt update
  ```
- **成功标志：** `sudo apt update` 跑完没有报错（没有红色的 Err 或 Failed 字样），最后显示 `Reading package lists... Done`。

### 7.3 更新系统

- 输入：
  ```bash
  sudo apt upgrade -y
  ```
- 这一步会下载并安装系统更新，可能要十几分钟，等它跑完。
- **成功标志：** 最后没有报错，回到命令提示符。

---

## 第 8 步：装编译工具 GCC、G++、CMake、git、curl

- 在终端输入：
  ```bash
  sudo apt install -y build-essential gcc g++ cmake git curl
  ```
  - `build-essential` 是一套编译工具，里面已经包含了 gcc、g++、make。
  - `cmake` 是 ROS 编译用的构建工具，`git` 是下载代码用的，`curl` 是下载文件用的。
- 等它装完，逐个验证：
  ```bash
  gcc --version
  g++ --version
  cmake --version
  git --version
  ```
- **成功标志：** 四条命令都有输出。
  - `gcc --version` 应显示 `9.4.0`（Ubuntu 20.04 自带的版本）。
  - `cmake --version` 应显示 `3.16.x`（以实际输出为准）。
  - 如果某条命令显示 `command not found`，说明没装上，重新跑一遍安装命令。

---

## 第 9 步：装英伟达显卡驱动

> 先说明顺序：先装显卡驱动，再装 CUDA。ZED SDK 也要靠驱动才能工作。

### 9.1 确认电脑认到了英伟达显卡

- 在终端输入：
  ```bash
  lspci | grep -i nvidia
  ```
- **成功标志：** 输出一行类似 `NVIDIA Corporation ... [GeForce RTX 5060]` 的内容（具体型号以你的卡为准，你的卡是 GB206 核心的 Blackwell 架构，不是老卡的 TU 开头）。如果什么都没输出，先停下来——可能是驱动问题或硬件问题，问师哥。

### 9.2 看列表里有没有 570-open（不要只看 recommended）

- 输入：
  ```bash
  sudo ubuntu-drivers devices
  ```
- 输出里会列出几个驱动版本，其中一行会写着 `recommended`（推荐）——**不要照着装它**：推荐的通常是不带 `-open` 的闭源版，你的卡不能用。要确认列表里有 `nvidia-driver-570-open`（或更新的 `-open` 版）。如果没有，先回第 7 步把系统更新一遍（570 在 focal-updates 源里），再跑一次这条命令。

> ⚠️ 特别注意（你的卡是 RTX 5060）：RTX 50 系列是比较新的卡，需要 R570 或更新版本的驱动。Ubuntu 20.04 的官方软件源里有 `nvidia-driver-570`（570.133.07，已核实），但要注意下面这点——**Blackwell 架构要用带 `-open` 的开源内核模块版驱动，不要用不带 `-open` 的闭源版**：论坛上有多个 RTX 5060/5060 Ti 的案例，装闭源版驱动后 `nvidia-smi` 报 “NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver”，换成 `-open` 版才正常。所以下面不要用 `ubuntu-drivers autoinstall`（它默认会装闭源版），直接指定装 `-open` 版。

### 9.3 安装驱动（装 `-open` 版）

- 输入：
  ```bash
  sudo apt install -y nvidia-driver-570-open
  ```
  等它跑完。装的时候如果提示要设置 MOK 密码，设一个记得住的（后面 9.3 的 MOK 步骤要用）。
- 然后重启电脑：
  ```bash
  sudo reboot
  ```
- **如果你的电脑安全启动（Secure Boot）是开着的**，重启时会出现一个蓝色屏幕，上面写着 “Perform MOK Management”：
  - 用上下键选 **Enroll MOK**，按回车。
  - 选 **Continue**，按回车。
  - 选 **Yes**，按回车。
  - 输入安装驱动时让你设置的 MOK 密码（如果安装时没让你设密码，这一步就不会出现，直接跳过）。
  - 选 **Reboot**，按回车。
  - 这一步是给显卡驱动“上户口”，不做的话驱动会被安全启动拦住，装不上。

### 9.4 验证驱动装好了

- 重启进 Ubuntu 后，打开终端，输入：
  ```bash
  nvidia-smi
  ```
- **成功标志：** 输出一张表格，左上角写着你的显卡型号（GeForce RTX 5060 Laptop GPU），右上角写着 Driver Version（驱动版本号，应为 570 或更新），下面还有显存、温度等信息。
- 如果提示 `command not found` 或者 `NVIDIA-SMI has failed`，说明驱动没装好：先确认是不是安全启动拦住了（回到 9.3 的 MOK 步骤），再不行就问师哥。

---

## 第 10 步：装 CUDA

> 先说结论：**最省事的办法是第 14 步装 ZED SDK 时，让 ZED SDK 的安装器自动帮你装 CUDA。** 如果你想先单独装好 CUDA，也可以按下面手动装。两种办法只选一种，不要重复装。

### 10.1 驱动和 CUDA 版本的对应关系

- CUDA 是英伟达的并行计算工具包，ZED SDK 靠它在显卡上跑深度计算和 AI。
- 规则只有一条：**CUDA 版本要和 ZED SDK 的版本配对。**
  - ZED SDK 的安装包文件名里就写着它要的 CUDA 版本，比如 `ZED_SDK_Ubuntu20_cuda11.8_v4.1.4.zstd.run` 里的 `cuda11.8` 就是它要的版本。
  - 以 **Stereolabs 官方下载页**上的配对为准，不要自己乱配。
- 驱动版本也有最低要求（英伟达官方规定），**注意：最低驱动版本随 CUDA 小版本变化，不是所有 12.x 都一样**：
  - CUDA 11.8 需要驱动版本 ≥ 450.80.02；
  - CUDA 12.0–12.3 需要驱动版本 ≥ 525.60.13；
  - CUDA 12.8 需要驱动版本 ≥ 570.26。
  - 第 9 步装的 `nvidia-driver-570-open`（570.133.07）上面三种都满足。装完 CUDA 后用 `nvidia-smi` 看到的 Driver Version 对一下就行。
  - 另外：你的 RTX 5060（Blackwell）必须用 CUDA 12.8 或更新，低于 12.8 的 CUDA 认不出这张卡。这和 ZED SDK v4.1 是冲突的（v4.1 只有 CUDA 11 和 CUDA 12.1 两个版本），见文首说明——第 10 步手动装 CUDA 之前，先问师哥确认 ZED 的方案。

### 10.2 手动安装 CUDA（可选，如果你想先装好）

- 先去英伟达 CUDA 下载页选对版本：操作系统选 Linux → x86_64 → Ubuntu → **20.04** → deb（network）。
- 按 Stereolabs 官方文档的办法，先加 CUDA 的软件源（以文档为准，这里是当前文档里的写法）：
  ```bash
  source /etc/lsb-release
  UBUNTU_VERSION=ubuntu${DISTRIB_RELEASE/./}
  wget https://developer.download.nvidia.com/compute/cuda/repos/${UBUNTU_VERSION}/x86_64/cuda-keyring_1.1-1_all.deb
  sudo dpkg -i cuda-keyring_1.1-1_all.deb
  sudo apt-get update
  ```
- 再装指定版本的 CUDA（2026-11-20 师哥已定新方案：装 CUDA 12.8 + ZED SDK 新版 5.x，v4.1 路线作废；下面改装 12.8）：
  ```bash
  sudo apt-get -y install cuda-12-8
  ```
- 装完重启一次。
- 把 CUDA 加到环境变量里（这样终端才能找到 `nvcc`）：
  ```bash
  echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc
  echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
  source ~/.bashrc
  ```
  （如果你的 CUDA 装在 `/usr/local/cuda-12.8` 这样的带版本号的文件夹里，把上面两行里的 `/usr/local/cuda` 改成对应的实际路径。）

### 10.3 验证 CUDA

- 在终端输入：
  ```bash
  nvcc --version
  ```
- **成功标志：** 输出里有 `Cuda compilation tools, release 12.8`（或你装的版本），以及 `Build cuda_12.8.xxxx` 这样的字样。
- 再跑一次 `nvidia-smi`，确认驱动还在正常工作。
- 如果 `nvcc` 提示 `command not found`，先检查上面环境变量那两行有没有写进 `~/.bashrc`，再重新 `source ~/.bashrc` 一次。

---

## 第 11 步：装 ROS1 Noetic

> ROS Noetic 是最后一个 ROS1 版本，官方已在 2025 年 5 月 31 日停止支持，但 Ubuntu 20.04 上的安装包还在，可以正常装。实验室用的就是它。

### 11.1 添加 ROS 软件源

- 在终端输入（这是一行命令，整行复制）：
  ```bash
  sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
  ```
- 添加 ROS 的签名密钥：
  ```bash
  sudo apt install -y curl
  curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
  ```
  - **成功标志：** 第二条命令跑完输出 `OK`。
  - 注意：`apt-key` 在新版 Ubuntu 上已经过时，但在 Ubuntu 20.04 上还能用。如果出现“Warning: apt-key is deprecated”这样的警告，不用管，继续。
  - 如果 `curl` 那一步卡住或报错，很可能是校园网打不开 GitHub。先重试一次；如果一直不行，改用清华镜像站的 ROS 源：去 `https://mirrors.tuna.tsinghua.edu.cn/help/ros/` 这个帮助页，按上面的步骤换源（具体命令以该帮助页为准）。

### 11.2 安装 ROS

- 更新软件列表，再安装完整桌面版（包含 RViz、Gazebo 仿真器）：
  ```bash
  sudo apt update
  sudo apt install -y ros-noetic-desktop-full
  ```
  - 这一步下载量比较大，耐心等（十几分钟到半小时，看网速）。
- **成功标志：** 最后没有报错，回到命令提示符。

### 11.3 设置环境变量

- 每次打开终端都要先“加载” ROS 的环境，不然 `roscore` 这些命令找不到。先手动加载一次：
  ```bash
  source /opt/ros/noetic/setup.bash
  ```
- 再把它写进启动文件，以后每个终端打开自动加载：
  ```bash
  echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
  source ~/.bashrc
  ```

### 11.4 安装依赖工具和 rosdep

- 输入：
  ```bash
  sudo apt install -y python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential python3-catkin-tools
  sudo rosdep init
  rosdep update
  ```
- **成功标志：**
  - `sudo rosdep init` 跑完没有报错（如果提示已经初始化过，那是正常的，说明之前已经做过）。
  - `rosdep update` 最后显示 `updated cache in ...` 之类的完成信息。
  - 如果 `rosdep init` 或 `rosdep update` 因为网络问题失败，先重试一两次；还不行就换个时间或换个网络再试，不要跳过这一步。

### 11.5 验证 ROS 装好了

- 输入：
  ```bash
  rosversion -d
  ```
- **成功标志：** 输出 `noetic`。
- 再验证核心能不能跑起来：
  ```bash
  roscore
  ```
- **成功标志：** 屏幕打印出一堆日志，最后出现 `started core service [/rosout]`，并且停在那里不动（不要关这个窗口）。按 `Ctrl + C` 可以停掉它。
- 另外开一个新终端（`Ctrl + Alt + T`），输入 `rviz`，能打开 RViz 的图形界面也说明装好了。

---

## 第 12 步：装 MoveIt

> MoveIt 是 ROS 里做机械臂运动规划的标准工具：你给它一个目标位置，它算出机械臂每根关节该怎么动，还能避开障碍物。

- 在终端输入：
  ```bash
  sudo apt install -y ros-noetic-moveit ros-noetic-moveit-setup-assistant ros-noetic-moveit-visual-tools ros-noetic-ros-control ros-noetic-ros-controllers
  ```
- 等它装完，验证：
  ```bash
  rospack find moveit_ros_planning
  ```
- **成功标志：** 输出一个路径，比如 `/opt/ros/noetic/share/moveit_ros_planning`。
- 再验证配置助手能不能打开：
  ```bash
  roslaunch moveit_setup_assistant setup_assistant.launch
  ```
- **成功标志：** 弹出 MoveIt Setup Assistant 的图形窗口（第一次打开可能要等一会儿）。关掉窗口即可。

---

## 第 13 步：装 Serial / rosserial 和 Arduino IDE，配好串口权限

> 先说明一个不确定的地方：师哥说的“Serial”可能指两个东西——ROS 自带的 C++ 串口库（`ros-noetic-serial`），或者 ROS 和 Arduino 通信用的 rosserial（`ros-noetic-rosserial`）。下面两个都装上，装完问师哥确认到底用哪个。

### 13.1 装串口相关的 ROS 包

- 在终端输入：
  ```bash
  sudo apt install -y ros-noetic-serial ros-noetic-rosserial ros-noetic-rosserial-arduino ros-noetic-rosserial-python
  ```
- **成功标志：** 装完没有报错。
- 验证：
  ```bash
  rospack find rosserial_arduino
  ```
  输出一个路径（比如 `/opt/ros/noetic/share/rosserial_arduino`）就是成功。

### 13.2 装 Arduino IDE

最简单的办法是用 Ubuntu 自带的软件源装 1.8.x 版（老版本，但 rosserial 的教程基本都用它，够用）：

```bash
sudo apt install -y arduino
```

- 验证：在应用程序里搜 “Arduino”，能打开 IDE 就是成功。或者在终端输入：
  ```bash
  apt show arduino | grep -i version
  ```
- **成功标志：** 能打开 IDE，或上面命令输出版本号。注意：指南初版写 Ubuntu 20.04 源里是 1.8.13 版是错的，实测装上的是 **2:1.0.5+dfsg2-4.1**（IDE 1.0.5，`version.txt` 已核实，2026-11-20）。这个老版本对 rosserial 连 Uno/Mega 这类经典板子够用；如果实验室用的板子比较新、或者要求新版 IDE，再按下面从官网下 2.x。
- 如果实验室要求用新版 IDE 2.x，再去 Arduino 官网下载：
  ```
  https://www.arduino.cc/en/software
  ```
  选 Linux 64 位的 AppImage 下载，下载后右键 → 属性 → 权限 → 勾上“允许作为程序执行”，双击就能运行。

### 13.3 把串口库导进 Arduino（rosserial 用的那一步）

- rosserial 需要先把 ROS 的串口库生成到 Arduino 的库文件夹里。先建一个工作区文件夹（如果还没有）：
  ```bash
  mkdir -p ~/Arduino/libraries
  cd ~/Arduino/libraries
  rosrun rosserial_arduino make_libraries.py .
  ```
- **成功标志：** 命令跑完，`~/Arduino/libraries` 里多了一个 `ros_lib` 文件夹。
- （上面 `~/Arduino/libraries` 是默认的 Arduino 库路径；如果你在 Arduino IDE 里改过 sketchbook 路径，改成你自己的那个路径。路径不确定时，在 Arduino IDE 里点“文件 → 首选项”，看“项目文件夹位置”那一行。）

### 13.4 配串口权限（不做这一步，插上 Arduino 会提示没权限）

- 把你的用户加进 `dialout` 用户组：
  ```bash
  sudo usermod -a -G dialout $USER
  ```
- 然后**注销再重新登录**（或者重启电脑），权限才生效。
- 验证：把 Arduino 用 USB 线插到电脑上，再打开终端输入：
  ```bash
  ls -l /dev/ttyACM* /dev/ttyUSB*
  groups
  ```
- **成功标志：**
  - 第一条命令能看到类似 `/dev/ttyACM0` 或 `/dev/ttyUSB0` 的设备（Arduino Uno 一般是 `ttyACM0`，有的板子是 `ttyUSB0`，以实际显示为准）。
  - `groups` 的输出里有 `dialout`。
- 验证 ROS 能不能连上 Arduino（先在 Arduino IDE 里上传一个 rosserial 的例程，比如 `ros_lib` 里的 `HelloWorld`，再在终端跑）：
  ```bash
  rosrun rosserial_python serial_node.py /dev/ttyACM0
  ```
  （如果你的设备是 `ttyUSB0`，把上面命令里的 `ttyACM0` 换成 `ttyUSB0`。）
- **成功标志：** 终端显示连接到设备、没有报错；再开一个终端跑 `rostopic list`，能看到 `/chatter` 这样的话题。

---

## 第 14 步：装 ZED SDK（v5.0.7，Ubuntu 20.04 + CUDA 12.8）

> 2026-11-20 师哥定：先装 CUDA 12.8，再装 ZED 新版对应 CUDA 12.8 的包；v4.1 路线作废。注意：**5.6 没有 Ubuntu 20.04 的包**（2026-11-21 查下载服务器核实：5.1–5.6 的 Ubuntu 20.04 链接都跳回官网，只有 5.0.7 有 Ubuntu 20.04 + CUDA 12.8 的安装包）。所以装 **5.0.7**，它是 Ubuntu 20.04 上能用的最新 5.x。
>
> ROS1 通信那步（第 15 步）先别动：师哥说的“去掉”具体指什么还没问清，官方也没有 SDK 5.x 的 ROS1 Wrapper。先装 SDK、验 ZED Explorer 能出图，Wrapper 再定。

### 14.1 下载 5.0.7 的安装包

- 直接下这个文件（Ubuntu 20.04 + CUDA 12.8，2.4 GB，下载要花点时间）：
  ```bash
  cd ~/Downloads
  wget https://stereolabs.sfo2.cdn.digitaloceanspaces.com/zedsdk/5.0/ZED_SDK_Ubuntu20_cuda12.8_tensorrt10.9_v5.0.7.zstd.run
  ```
  （这个链接是官网下载服务器跳转后的真实地址，2026-11-21 核实过。也可以在官网下载页 https://www.stereolabs.com/developers/release/ 里找 5.0 系列、Ubuntu 20.04、CUDA 12.8 的包，结果是一样的。）
- **成功标志：** 下载到 `ZED_SDK_Ubuntu20_cuda12.8_tensorrt10.9_v5.0.7.zstd.run` 这个文件（约 2.4 GB）。

### 14.2 安装

- 先装解压工具（安装器需要它）：
  ```bash
  sudo apt install -y zstd
  ```
- 进入下载文件夹（假设文件在“下载”里）：
  ```bash
  cd ~/Downloads
  ```
- 给安装包加执行权限（把文件名换成你实际下载的那个）：
  ```bash
  chmod +x ZED_SDK_Ubuntu20_cuda12.8_tensorrt10.9_v5.0.7.zstd.run
  ```
  （小技巧：输入 `chmod +x ZED_SDK` 后按 `Tab` 键，会自动补全文件名，不用一个字母一个字母敲。）
- 运行安装器：
  ```bash
  ./ZED_SDK_Ubuntu20_cuda12.8_tensorrt10.9_v5.0.7.zstd.run
  ```
- 安装过程中：
  - 先出现软件许可，按 `q` 跳过阅读。
  - 会问你要不要装依赖、工具和示例：都选 `y`（是），按回车。
  - CUDA 12.8 第 10 步已经装好了，安装器检测到之后就不会再问你要不要装 CUDA；**如果它问了，选 `n`（不要让它再装一遍）。**
  - 装完重启一次电脑。
- **成功标志：** 安装器最后显示安装完成；重启后，`/usr/local/zed` 这个文件夹存在：
  ```bash
  ls /usr/local/zed
  ```
  能看到一堆文件和文件夹就是成功。

### 14.3 验证相机能用

- 把 ZED 相机用 USB 线插到电脑上（注意插到 USB 3.0 的口上，蓝色的那个；USB 2.0 的口带不动）。
- 打开终端，输入：
  ```bash
  /usr/local/zed/tools/ZED_Explorer
  ```
- **成功标志：** 弹出 ZED Explorer 窗口，能看到相机的实时画面。如果提示找不到相机，先换个 USB 口试试，再确认相机指示灯亮不亮。

---

## 第 15 步：编译安装 ZED ROS Wrapper

> ZED ROS Wrapper 是 Stereolabs 官方的 ROS1 功能包，让 ZED 相机的数据（图像、深度、点云、位置）能发到 ROS 的话题上。注意：这个包已经停止维护了，装的是它的最后一个 ROS1 版本，能用就行，不要指望它更新。

### 15.1 准备工作区，下载代码

- 先确认 `git` 装好了（第 8 步已装），再输入：
  ```bash
  mkdir -p ~/catkin_ws/src
  cd ~/catkin_ws/src
  git clone --recursive https://github.com/stereolabs/zed-ros-wrapper.git
  ```
- **成功标志：** `~/catkin_ws/src` 里多了一个 `zed-ros-wrapper` 文件夹。

### 15.2 安装依赖并编译

- 回到工作区根目录：
  ```bash
  cd ~/catkin_ws
  rosdep install --from-paths src --ignore-src -r -y
  catkin_make -DCMAKE_BUILD_TYPE=Release
  ```
  - 编译要花几分钟到十几分钟，耐心等。
  - 如果编译报错提到 `/usr/lib/x86_64-linux-gnu/libEGL.so`，按官方文档的办法先修一下这个链接，再重新编译：
    ```bash
    sudo rm /usr/lib/x86_64-linux-gnu/libEGL.so
    sudo ln /usr/lib/x86_64-linux-gnu/libEGL.so.1 /usr/lib/x86_64-linux-gnu/libEGL.so
    catkin_make -DCMAKE_BUILD_TYPE=Release
    ```
- **成功标志：** 编译最后显示类似 `Built target ...`，没有红色的 Error，并且 `~/catkin_ws/devel` 文件夹生成了。

### 15.3 加载工作区

- 输入：
  ```bash
  source ~/catkin_ws/devel/setup.bash
  echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
  source ~/.bashrc
  ```

### 15.4 验证 Wrapper 能跑起来

- 把 ZED 相机插好，先在一个终端启动 ROS 核心（如果还没启动）：
  ```bash
  roscore
  ```
- 再开一个新终端，根据你的相机型号启动对应的节点（型号要问师哥确认，不同型号命令不一样）：
  ```bash
  roslaunch zed_wrapper zed.launch       # ZED 一代
  roslaunch zed_wrapper zed2.launch      # ZED 2
  roslaunch zed_wrapper zed2i.launch     # ZED 2i
  ```
  （上面三行只跑其中一行，对应你的相机型号。）
- **成功标志：** 终端里出现 ZED 节点启动的日志，没有报错；再开一个新终端输入：
  ```bash
  rostopic list | grep zed
  ```
  能看到一堆 `/zed/zed_node/...` 开头的话题（比如 `/zed/zed_node/rgb/image_rect_color`、`/zed/zed_node/depth/depth_registered`、`/zed/zed_node/point_cloud/cloud_registered`），就是成功。
- 想看画面：再开一个终端输入 `rviz`，在 RViz 里添加 Image 或 PointCloud2 显示，选上面那些话题，就能看到图像和点云。

---

## 第 16 步：装完总检查清单

> 全部装完后，按顺序跑一遍下面这张表，全通过就说明环境齐了。

| 检查项 | 命令 | 通过的样子 |
|---|---|---|
| 系统 | `lsb_release -a` | Ubuntu 20.04.6 LTS，focal |
| 显卡驱动 | `nvidia-smi` | 显示 RTX 显卡型号和驱动版本 |
| CUDA | `nvcc --version` | 显示 CUDA 版本号（如 11.8） |
| 编译工具 | `gcc --version`、`cmake --version` | gcc 9.4.0，cmake 3.16.x |
| ROS | `rosversion -d` | `noetic` |
| ROS 核心 | `roscore` | 出现 `started core service [/rosout]` |
| MoveIt | `rospack find moveit_ros_planning` | 输出一个路径 |
| 串口包 | `rospack find rosserial_arduino` | 输出一个路径 |
| 串口权限 | `groups` | 输出里有 `dialout` |
| ZED SDK | `ls /usr/local/zed` | 能看到 tools、include 等文件夹 |
| ZED 相机 | `/usr/local/zed/tools/ZED_Explorer` | 能看到实时画面 |
| Wrapper | `rostopic list \| grep zed`（启动节点后） | 能看到 `/zed/zed_node/...` 话题 |

---

## 常见坑和救命办法

### 1. 装 Ubuntu 时没有“与 Windows 共存安装”这个选项

原因一般是：Windows 没彻底关机（快速启动没关）、C 盘分区有问题、磁盘是动态磁盘、或者未分配空间不够。
办法：回 Windows，确认第 2 步的快速启动已关，再彻底关机一次；去磁盘管理确认有 200GB 未分配空间；如果磁盘是“动态”，停下来问师哥。
还不行的话，在 Windows 里以管理员身份跑一次 `chkdsk C: /f`（会提示下次开机检查，重启让它跑完）。

### 2. 开机直接进 Windows，看不到 GRUB 菜单

原因：电脑的启动顺序里 Windows 排在 Ubuntu 前面。
办法：重启时进 BIOS/UEFI 设置（开机按 F2 或 Del，不同品牌不一样），在启动顺序里把 **Ubuntu** 移到 **Windows Boot Manager** 前面，保存退出。
如果 BIOS 里根本没有 Ubuntu 这一项，说明 GRUB 没装好：用 U 盘进“试用 Ubuntu”，联网后装 boot-repair 修复：
```bash
sudo add-apt-repository ppa:yannubuntu/boot-repair
sudo apt update
sudo apt install -y boot-repair
boot-repair
```
按提示点“推荐修复”，修完重启。

### 3. 装完 Ubuntu 进不去 Windows 了

先别慌，Windows 一般还在。在 GRUB 菜单里找找有没有 “Windows Boot Manager” 这一项；如果没有，进 Ubuntu 后跑：
```bash
sudo apt install -y os-prober
sudo update-grub
```
再重启，看 GRUB 菜单里有没有出现 Windows。还不行就用上面第 2 条的 boot-repair。

### 4. 安全启动（Secure Boot）导致显卡驱动装不上

现象：`nvidia-smi` 报错，或者装驱动后重启进不了图形界面。
办法：重启时留意有没有蓝色的 “Perform MOK Management” 界面，按第 9.3 步走一遍 Enroll MOK。如果已经错过了那个界面，可以重装一次驱动让它重新触发，或者进 BIOS 把 Secure Boot 关掉（关掉之后记得保存设置；关掉 Secure Boot 对日常使用没有影响，但如果你们实验室有要求，就按实验室的要求来）。

### 5. 插上 Arduino 提示没权限 / 找不到串口

- 先确认用户组：`groups` 里有没有 `dialout`；没有就跑 `sudo usermod -a -G dialout $USER`，然后**注销再登录**。
- 再确认设备名：`ls /dev/ttyACM* /dev/ttyUSB*`，看插上前后多出来的是哪个。
- 换一根 USB 线、换个 USB 口试试（有的线只能充电不能传数据）。

### 6. `sudo rosdep init` 或 `rosdep update` 失败

多半是网络问题（GitHub 在校园网下不稳定）。先重试一两次；换个时间或换个网络再试；还不行就按清华镜像站的 ROS 帮助页换源（`https://mirrors.tuna.tsinghua.edu.cn/help/ros/`）。

### 7. ZED SDK 版本装错了（装成了 5.x）

现象：编译 zed-ros-wrapper 时报错，说找不到某些头文件或接口对不上。
办法：不用卸载，直接去 Stereolabs 下载页下 v4.1 的安装包再跑一遍安装器，它会把旧版替换掉（官方文档说降级也是这么操作的）。

### 8. CUDA 版本和 ZED SDK 对不上

现象：ZED Explorer 打不开，或者报 CUDA 相关错误。
办法：看你的 ZED SDK 安装包文件名里的 `cudaXX.Y`，装对应版本的 CUDA；或者卸载 CUDA 后重新跑 ZED SDK 安装器，让它自动装。

### 9. 空间不够了

- 先看是谁占的地方：`df -h` 看各分区剩余；`du -sh ~/catkin_ws` 看工作区大小。
- 编译产生的中间文件可以清掉：`cd ~/catkin_ws && catkin_make clean`（清掉之后要重新编译）。
- apt 的安装包缓存可以清：`sudo apt clean`。
- 如果 Ubuntu 分区真的满了，不要自己乱删系统文件，先问师哥。

### 10. Wi-Fi 在 Ubuntu 下连不上

先用手机 USB 共享网络顶一下（手机连上 Wi-Fi 后用数据线连电脑，打开“USB 网络共享”），或者插网线。连上网后打开“软件和更新 → 附加驱动”，看有没有可用的无线网卡驱动，装上再重启。

---

### 11. ZED SDK v4.1 与 RTX 5060 的冲突（2026-11-07 复核新增）

- 现象：ZED SDK 装完，ZED Explorer 打不开相机，或神经网络深度模型优化失败，报 GPU 不兼容 / `NO_GPU_COMPATIBLE`。
- 原因：不是操作错了，是 v4.1（2024 年 9 月发布）不支持 Blackwell（RTX 50 系），支持是从 SDK 5.0 起加的，4.x 不会回头补。见文首说明。
- 办法：停在第 13 步，问师哥确认 ZED 在哪台电脑上跑、用什么方案；不要自己把 SDK 换成 5.0（5.0 不认 ROS1 的 Wrapper），也不要硬装 CUDA 12.8 去配 v4.1。

### 12. U 盘启动黑屏（RTX 5060）

- 见第 6.1 步：启动时加 `nomodeset` 参数进安装界面，装好 570-open 驱动后就不需要了。

## 未核实清单（写指南时没能确认的，都列在这里，不猜）

1. **显卡具体型号：已核实**——NVIDIA GeForce RTX 5060 Laptop GPU（用户 2026-11-07 发的 NVIDIA 截图确认：Windows 11 家庭版，i7-14650HX，16GB 内存，SSD 953.9GB，C 盘剩余 374GB）。这张卡是 Blackwell 架构，带来驱动和 ZED 的两个硬性要求，指南里已按此改好。
2. **实验室 ZED 相机具体型号未核实**：是 ZED、ZED 2 还是 ZED 2i，要问师哥。第 15 步启动节点的命令按型号选，不要猜。
3. **师哥说的“Serial”具体指哪个包未核实**：指南里 `ros-noetic-serial` 和 rosserial 两个都装了，装完问师哥确认到底用哪个。
4. **ZED SDK 4.1 的具体小版本号：已核实**——4.1 系列最新是 4.1.4（2024-09-10，Stereolabs 下载页确认）。
5. **与之配套的 CUDA 小版本：已核实**——SDK 4.1 的 CUDA 12 安装包对应 CUDA 12.1，CUDA 11 安装包对应 11.8 左右；以实际下载的文件名为准。
6. **本机是 UEFI 还是 Legacy、Secure Boot 开还是关、BitLocker 开还是关，均未核实**：第 0 步里给了自查命令，安装前按步骤查。Windows 版本已核实是 Windows 11 家庭版（10.0.26200）。
7. **Ubuntu 20.04 软件源里 Arduino IDE 的具体版本号：已核实（2026-11-20）**——是 **2:1.0.5+dfsg2-4.1**（IDE 1.0.5，`version.txt` 核实）。指南初版写的 1.8.13 是错的，已更正；对 rosserial 连 Uno/Mega 这类经典板子够用。
8. **清华 ROS 镜像的具体换源命令未逐条验证**：只核实了帮助页存在（`https://mirrors.tuna.tsinghua.edu.cn/help/ros/`），操作时按该页实时内容为准。
9. **wiki.ros.org 在本次核查时打不开**（访问被拒）：ROS 安装步骤是按 ROS 官方文档的多份镜像交叉核对的（ros.fei.edu.br 的 Noetic 安装页原文、packages.ros.org 的 focal 软件源、MoveIt 官方教程），仍建议安装时以 `http://wiki.ros.org/noetic/Installation/Ubuntu` 页面为准。
10. **ZED SDK v4.1 在 RTX 5060 上到底能不能跑起来，未实测**：官方论坛只确认了 v4.2 不支持 Blackwell、支持从 5.0 起加，v4.1 同样发布于 Blackwell 之前；本指南按“不支持”来排（先停在第 13 步问师哥），不要在没问过师哥的情况下直接装第 14 步。
11. **Ubuntu 20.04 安装器“第三方软件”那一项会装哪个版本的显卡驱动，未核实**：如果它装的是不支持 Blackwell 的旧驱动，装完进系统可能黑屏；遇到这种情况用第 6.1 步的 `nomodeset` 进系统，再按第 9 步装 570-open。

---

## 官方资料链接（只用官方或可信来源）

- Ubuntu 20.04.6 镜像下载：https://releases.ubuntu.com/20.04/
- Ubuntu 制作启动 U 盘教程：https://ubuntu.com/desktop/docs/en/latest/how-to/create-a-bootable-usb-stick/
- Rufus 官网：https://rufus.ie
- ROS Noetic 安装（ROS Wiki）：http://wiki.ros.org/noetic/Installation/Ubuntu
- MoveIt 官方文档：https://moveit.ros.org/ 与 https://moveit.github.io/moveit_tutorials/doc/getting_started/getting_started.html
- ZED SDK Linux 安装（Stereolabs 官方文档）：https://www.stereolabs.com/docs/development/zed-sdk/linux
- ZED SDK 下载页：https://www.stereolabs.com/developers/release/
- ZED ROS Wrapper（Stereolabs 官方文档）：https://docs.stereolabs.com/docs/integrations/ros
- ZED ROS Wrapper 代码仓库：https://github.com/stereolabs/zed-ros-wrapper
- ZED SDK 4.x 不支持 Blackwell 的说明（Stereolabs 官方论坛，官方人员回复）：https://community.stereolabs.com/t/help-with-neural-network-optimization-issue/8243
- NVIDIA CUDA Linux 安装指南：https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html
- 清华大学开源软件镜像站 Ubuntu 帮助：https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/
- 清华大学开源软件镜像站 ROS 帮助：https://mirrors.tuna.tsinghua.edu.cn/help/ros/
- Arduino 官网软件下载：https://www.arduino.cc/en/software
