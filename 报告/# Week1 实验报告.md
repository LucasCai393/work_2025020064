# Week1 实验报告

## 1. 实验任务

本次实验采用虚拟机方式完成 Linux 开发环境搭建，主要任务包括：

1. 在 VMware Workstation 或 VirtualBox 中创建虚拟机，并安装 Ubuntu 20.04 / Tutunis 系统。
2. 启动虚拟机中的 Tutunis / Ubuntu 系统，完成基础配置。
3. 在系统中安装 Visual Studio Code，并安装 C/C++ 插件。
4. 使用 VSCode 编写、编译并运行 C++ 程序，展示运行结果。
5. 使用 Markdown 编写本次实验报告，并按规范命名提交。

## 2. 实现过程（含主要步骤与截图）

### 2.1 准备工作

准备虚拟机软件和系统镜像：

- 虚拟机软件：VMware Workstation Player 或 VirtualBox。
- 系统镜像：课程提供的 Tutunis 系统 ISO 镜像；若没有 Tutunis 镜像，则使用 Ubuntu 20.04 LTS ISO 镜像。
- 宿主机要求：建议内存 8 GB 以上，磁盘预留 40 GB 以上空间。

【截图 1：Tutunis / Ubuntu 系统 ISO 镜像文件截图】

### 2.2 创建虚拟机

以 VMware Workstation 为例：

1. 打开 VMware Workstation，点击“文件” → “新建虚拟机”。
2. 选择“典型（推荐）”配置。
3. 选择“安装程序光盘映像文件（ISO）”，浏览并选择 Tutunis / Ubuntu 20.04 的 ISO 文件。
4. 设置虚拟机名称，例如 `Tutunis-Dev` 或 `Ubuntu20.04-Dev`。
5. 设置磁盘容量，建议不少于 40 GB。
6. 设置内存为 4 GB 以上，处理器为 2 核以上。
7. 网络类型保持默认 NAT 或桥接模式。
8. 点击“完成”，启动虚拟机并从 ISO 镜像引导。

【截图 2：VMware 新建虚拟机选择 ISO 镜像界面】

【截图 3：虚拟机内存、CPU、磁盘配置界面】

### 2.3 安装并启动 Tutunis / Ubuntu 系统

1. 虚拟机从 ISO 镜像启动后，进入安装界面。
2. 选择语言，点击“Install Ubuntu”或 Tutunis 安装入口。
3. 键盘布局保持默认，点击继续。
4. 安装类型选择“清除整个磁盘并安装”，该操作只作用于虚拟机的虚拟磁盘，不会影响宿主机数据。
5. 设置时区为 Shanghai。
6. 设置用户名、计算机名和登录密码。
7. 等待安装完成后，点击“现在重启”。
8. 重启后输入密码登录系统，进入 Linux 桌面，说明 Tutunis / Ubuntu 系统启动成功。

【截图 4：系统安装完成界面】

![重启后进入 Ubuntu 登录界面](image_3.png)

![重启后进入 Ubuntu 桌面截图](image_6.png)

### 2.4 系统基础配置

打开终端，执行系统更新并安装常用开发工具：

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y build-essential gdb curl git