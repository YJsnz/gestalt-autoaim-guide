# 格式塔自瞄部署与桥接指南

这是一套面向 RoboMaster 视觉开发者的格式塔仿真部署教程，目标是帮助读者从一台没有开发环境的 Windows 电脑开始，完成 `sp_vision` 的编译、格式塔桥接、步兵高地移动以及前哨站自瞄调试。

本教程基于以下代码分支：

{% embed url="https://github.com/YJsnz/sp_vision_25_gestalt_system_bridge/tree/feature/infantry-highground-bridge" %}

## 教程涵盖的内容

- 格式塔共享内存与 WebSocket 桥的工作原理；
- Visual Studio、Python、OpenVINO、vcpkg 和 CMake 环境部署；
- 游戏外部视觉参数、动态端口探测和首次联调；
- 蓝方步兵前往 15 号高地并攻击红方前哨站；
- 一键启动脚本的配置与使用；
- 将其他视觉项目接入格式塔桥的基本方法；
- 常见问题与开发经验。

## 推荐阅读顺序

第一次部署时，请按照左侧目录从上到下阅读。已经能够运行本项目、只想理解桥接原理的读者，可以直接查看“格式塔基础知识”和“对接其他视觉项目”。

> **安全提示：** 第一次联调其他视觉项目时，应先保持 `fire=0`，确认图像、车辆身份、坐标系、角度方向和云台响应均正确后，再开放自动开火。

## 快速获取配套代码

```powershell
git clone -b feature/infantry-highground-bridge --single-branch https://github.com/YJsnz/sp_vision_25_gestalt_system_bridge.git
```

教程中的路径统一使用：

```text
项目工作目录：D:\GestaltVision
游戏安装目录：XXX
游戏可执行文件：XXX\Gestalt_System.exe
```

实际操作时，请将 `XXX` 替换为格式塔游戏的真实安装目录。
