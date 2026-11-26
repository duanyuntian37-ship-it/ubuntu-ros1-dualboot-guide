# 双系统安装指南：Windows + Ubuntu 20.04 + ROS1 Noetic + ZED

这份指南记录了我在一台笔记本上装 Windows + Ubuntu 20.04 双系统、再装 ROS1（Noetic）、MoveIt、串口、Arduino、CUDA、ZED SDK 全过程的步骤和踩坑记录。写给零基础的自己：每一步都写了“点哪里、输什么命令、看到什么算成功”。

## 适用机器

- 笔记本：Windows 11 家庭版，Intel i7-14650HX，内存 16GB，NVMe 固态硬盘 953.9GB
- 显卡：NVIDIA GeForce RTX 5060 Laptop GPU + Intel 核显
- 目标：分约 200GB 给 Ubuntu，装 ROS1 Noetic、MoveIt、Serial、Arduino IDE、GCC、G++、CMake、ZED SDK、ZED ROS Wrapper、CUDA

换一台机器也可以照着做，但驱动和 CUDA 的版本要按自己显卡的实际情况选（指南里写了怎么查）。

## 内容

主文件是《双系统安装指南-Ubuntu20.04-ROS1.md》，共 17 步：

| 步骤 | 内容 |
|---|---|
| 第 0 步 | 装之前先查电脑现状（Windows 版本、UEFI、安全启动、BitLocker、磁盘类型） |
| 第 1–2 步 | 备份资料、关快速启动和休眠 |
| 第 3 步 | 从 C 盘分出约 200GB |
| 第 4–6 步 | 下载 Ubuntu 20.04.6 镜像、做启动 U 盘、安装 Ubuntu（与 Windows 共存） |
| 第 7–8 步 | 换国内源、更新系统、装 GCC、G++、CMake、git、curl |
| 第 9–10 步 | 装英伟达显卡驱动（570-open）、装 CUDA 12.8 |
| 第 11–12 步 | 装 ROS1 Noetic、装 MoveIt |
| 第 13 步 | 装 Serial / rosserial 和 Arduino IDE、配串口权限 |
| 第 14 步 | 装 ZED SDK 5.0.7（Ubuntu 20.04 + CUDA 12.8） |
| 第 15 步 | 编译安装 ZED ROS Wrapper |
| 第 16 步 | 装完总检查清单 |

文末还有“常见坑和救命办法”和“未核实清单”（写指南时没能确认的都列在那里，不猜）。

## 注意

- 这份指南是按 2026 年 11 月的实际安装过程写的。ZED SDK 的版本后来按实验室师哥的要求从 v4.1 改成了 5.0.7（RTX 5060 是 Blackwell 架构，需要 CUDA 12.8 和 SDK 5.x），指南里第 10 步、第 14 步已按新方案改过。
- 分区和装系统有小概率出意外，动手前一定先备份重要资料。不要选“清除整个磁盘并安装 Ubuntu”，那会删掉 Windows。
- 这份指南只记录我自己的安装过程，不含实验室的代码和数据。
