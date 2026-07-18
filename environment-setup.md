# 环境的配置

首先因为我不清楚linux上可不可以用steam，所以这里我采用了windows进行配置（也是官方的视频里的配置）

我的个人PC是拯救者y7000p 2024 i7-14650hx 4060laptop 16g内存

其实对于游戏的环境来说很简单，主要的问题在于视觉程序的环境，这里我是在Codex的帮助下配置的环境，推荐大家留出10个G的空间，可能没这么夸张，主要防范于未然。

下面是在GPT5.6 sol的帮助下总结的环境安装，都是在代理环境下使用管理员权限的powershell完成！

本文统一假设：
```text
工作目录：D:\GestaltVision
游戏目录：XXX
游戏程序：XXX\Gestalt_System.exe
```
使用时，请把文中的 `XXX` 替换为格式塔游戏的实际安装目录。例如游戏位于 `D:\SteamLibrary\steamapps\common\GestaltSystem`，则实际游戏程序为：

```text
D:\SteamLibrary\steamapps\common\GestaltSystem\Gestalt_System.exe
```
## 1. 安装基础软件
需要准备：
```text
Windows 10/11 x64
Visual Studio 2022
Git
Python 3.12 x64
```
### 1.1 Visual Studio 2022
安装 Visual Studio 2022 Community 或 Build Tools，并在安装器中勾选：
- 使用 C++ 的桌面开发；
- MSVC v143 x64/x86 生成工具；
- Windows 10 或 Windows 11 SDK；
- C++ CMake tools for Windows。
安装完成后，从开始菜单打开
```text
Developer PowerShell for VS 2022
```
输入以下命令检查编译器：
```powershell
cl
```
能够显示 Microsoft C/C++ 编译器版本即表示安装成功。后续 C++ 编译命令都应在 Developer PowerShell 中执行。
### 1.2 Git
安装 [Git for Windows](https://git-scm.com/download/win)，然后检查：
```powershell
git --version
```
### 1.3 Python 3.12
从 [Python 官方网站](https://www.python.org/downloads/windows/) 安装 Python 3.12 x64，并在安装时勾选：
```text
Add python.exe to PATH
```
检查：
```powershell
python --version
```
应显示 `Python 3.12.x`。
## 2. 克隆 sp_vision
在 Developer PowerShell 中执行：
```powershell
New-Item -ItemType Directory -Force 'D:\GestaltVision'
Set-Location 'D:\GestaltVision'
git clone -b feature/infantry-highground-bridge --single-branch https://github.com/YJsnz/sp_vision_25_gestalt_system_bridge.git
Set-Location .\sp_vision_25_gestalt_system_bridge
```
*ps:这里你克隆我的代码也OK，之后会方便一点*

记录当前源码提交号：
```powershell
git rev-parse HEAD
```
检查桥接源码、配置和模型：
```powershell
Test-Path .\src\gestalt.cpp
Test-Path .\io\gestalt\game_link.cpp
Test-Path .\io\gestalt\shared_frame_capture.cpp
Test-Path .\configs\gestalt_sentry_outpost.yaml
Test-Path .\assets\yolo11.xml
Test-Path .\assets\yolo11.bin
Test-Path .\assets\tiny_resnet.onnx
```
所有结果都应为 `True`。
## 3. 创建 Python/OpenVINO 环境
在 sp_vision 根目录执行：
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install `
  cmake==4.4.0 `
  openvino==2026.2.1 `
  websockets==16.1
```
各依赖用途：
| 依赖 | 用途 |
|---|---|
| CMake | 配置和编译 C++ 工程 |
| OpenVINO | 运行 YOLO/OpenVINO 推理模型 |
| websockets | 探测游戏动态 WebSocket 端口 |
验证 OpenVINO：
```powershell
.\.venv\Scripts\python.exe -c "from openvino import Core; print(Core().available_devices)"
```
正常情况下至少应输出：
```text
['CPU']
```
查看 OpenVINO 的 CMake 路径：
```powershell
.\.venv\Scripts\python.exe -c "from openvino import get_cmake_path; print(get_cmake_path())"
```
## 4. 安装 vcpkg 和 C++ 依赖
### 4.1 安装 vcpkg
```powershell
Set-Location 'D:\GestaltVision'
git clone https://github.com/microsoft/vcpkg.git
Set-Location .\vcpkg
.\bootstrap-vcpkg.bat
```
### 4.2 安装依赖库
```powershell
.\vcpkg.exe install `
  opencv4:x64-windows `
  fmt:x64-windows `
  spdlog:x64-windows `
  yaml-cpp:x64-windows `
  eigen3:x64-windows `
  nlohmann-json:x64-windows
```
OpenCV 编译时间可能较长，属于正常现象。所有依赖必须使用 `x64-windows`，不要混入 x86 版本。
安装后检查：
```powershell
Test-Path 'D:\GestaltVision\vcpkg\installed\x64-windows\include\opencv2\opencv.hpp'
Test-Path 'D:\GestaltVision\vcpkg\installed\x64-windows\bin'
Test-Path 'D:\GestaltVision\vcpkg\scripts\buildsystems\vcpkg.cmake'
```
## 5. 获取 easywsclient
返回 sp_vision 根目录：
```powershell
Set-Location 'D:\GestaltVision\sp_vision_25_gestalt_system_bridge'
New-Item -ItemType Directory -Force .\third_party
git clone https://github.com/dhbaird/easywsclient.git `
  .\third_party\easywsclient
```
检查：
```powershell
Test-Path .\third_party\easywsclient\easywsclient.cpp
Test-Path .\third_party\easywsclient\easywsclient.hpp
```
两项都应为 `True`。
## 6. 配置并编译项目
确认当前终端为 Developer PowerShell for VS 2022，然后执行：
```powershell
Set-Location 'D:\GestaltVision\sp_vision_25_gestalt_system_bridge'

$repo = (Get-Location).Path
$cmake = Join-Path $repo '.venv\Scripts\cmake.exe'
$vcpkgRoot = 'D:\GestaltVision\vcpkg'
$openvinoCmake = Join-Path $repo '.venv\Lib\site-packages\openvino\cmake'

& $cmake `
  -S $repo `
  -B "$repo\build" `
  -G "Visual Studio 17 2022" `
  -A x64 `
  -DCMAKE_TOOLCHAIN_FILE="$vcpkgRoot\scripts\buildsystems\vcpkg.cmake" `
  -DOpenVINO_DIR="$openvinoCmake" `
  -DGESTALT_EASYWS_DIR="$repo\third_party\easywsclient" `
  -DGESTALT_EXTRA_INCLUDE="$vcpkgRoot\installed\x64-windows\include"

& $cmake --build "$repo\build" `
  --config Release `
  --target gestalt `
  --parallel
```
编译结果应位于：
```text
D:\GestaltVision\sp_vision_25_gestalt_system_bridge\build\Release\gestalt.exe
```
检查：
```powershell
Test-Path .\build\Release\gestalt.exe
```
结果为 `True` 即表示编译成功。
## 7. 设置运行时 DLL
运行 `gestalt.exe` 前，需要把 vcpkg 和 OpenVINO 的 DLL 目录加入当前 PowerShell 的 `PATH`：
```powershell
$repo = 'D:\GestaltVision\sp_vision_25_gestalt_system_bridge'
$vcpkgBin = 'D:\GestaltVision\vcpkg\installed\x64-windows\bin'
$openvinoBin = "$repo\.venv\Lib\site-packages\openvino\libs"

$env:PATH = "$vcpkgBin;$openvinoBin;$env:PATH"
```
测试程序能否启动：
```powershell
Set-Location $repo
.\build\Release\gestalt.exe
```
由于没有传入 WebSocket 端口，程序此时应显示参数提示或参数错误，但不应提示缺少 OpenCV、OpenVINO 或 MSVC DLL。
如果提示缺少：
```text
VCRUNTIME140.dll
MSVCP140.dll
```
请安装 Microsoft Visual C++ 2015–2022 Redistributable x64：
[Microsoft Visual C++ Redistributable 官方说明](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist)
## 8. 检查游戏路径
本文假设游戏程序位于：

```text
XXX\Gestalt_System.exe
```
检查：
```powershell
$gameExe = 'XXX\Gestalt_System.exe'
Test-Path -LiteralPath $gameExe
```
结果必须为 `True`。
还应确认该游戏包支持：
```text
-externalvisioncontrol
-automationcontrol
-visionbridge
-wsbind=127.0.0.1
```
普通旧版游戏即使可以启动，也不一定包含外部视觉接口。
## 9. 最终目录
环境部署完成后，目录大致为：
```text
D:\GestaltVision\
├─ sp_vision_25_gestalt_system_bridge\
│  ├─ .venv\
│  ├─ assets\
│  ├─ configs\
│  ├─ build\
│  │  └─ Release\
│  │     └─ gestalt.exe
│  └─ third_party\
│     └─ easywsclient\
└─ vcpkg\
   └─ installed\
      └─ x64-windows\
XXX\
└─ Gestalt_System.exe
```
## 10. 环境部署完成标准
以下项目全部满足，即表示环境部署完成：
```text
[ ] cl、git、python 命令可用
[ ] sp_vision 源码已克隆
[ ] 模型和格式塔配置文件存在
[ ] OpenVINO available_devices 包含 CPU
[ ] vcpkg 的 x64-windows 依赖安装完成
[ ] easywsclient.cpp/.hpp 存在
[ ] build\Release\gestalt.exe 编译成功
[ ] 手工运行 gestalt.exe 不提示缺少 DLL
[ ] XXX\Gestalt_System.exe 存在
[ ] 游戏包支持外部视觉桥接参数
```
完成以上步骤后，即可进入下一阶段：使用外部视觉参数启动格式塔、发现动态 WebSocket 端口，并运行 `gestalt.exe` 进行自瞄调试。

