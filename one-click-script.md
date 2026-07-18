# 启动脚本

**每次启动都要在powershell里复制很多东西，很麻烦哈，这里就推荐写一个一键脚本**

**这个不复杂，我就直接用gpt给大家生成了相应的步骤，大家看一下就好，当然我上传的代码也有相应的部分，只是需要大家再改一改相应的路径吧**

### 1. 脚本的作用
一键启动脚本会自动完成：

```text
检查运行文件
    ↓
关闭旧游戏进程
    ↓
使用桥接参数启动游戏
    ↓
等待游戏进程并探测 WebSocket 端口
    ↓
配置 OpenCV 和 OpenVINO DLL 路径
    ↓
启动步兵高地前哨站自瞄
```
本文沿用教程中的路径约定：

```text
项目目录：D:\GestaltVision\sp_vision_25_gestalt_system_bridge
游戏程序：XXX\Gestalt_System.exe
vcpkg 目录：D:\GestaltVision\vcpkg
```
---
### 2. 准备端口探测脚本
确认项目中存在：
```text
tools\ws_port_probe.py
```
如果不存在，就新建该文件并写入：
```python
import sys

from websockets.sync.client import connect


def main() -> int:
    try:
        ws = connect(
            f"ws://127.0.0.1:{int(sys.argv[1])}/",
            open_timeout=2,
        )
        ws.close()
        return 0
    except Exception:
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
```
在项目虚拟环境中安装 `websockets`：
```powershell
Set-Location 'D:\GestaltVision\sp_vision_25_gestalt_system_bridge'
.\.venv\Scripts\python.exe -m pip install websockets==16.1
```
---
### 3. 创建 PowerShell 启动脚本
在项目根目录新建：

```text
run-infantry-outpost.ps1
```
写入：

```powershell
param(
    [string]$GameExe = 'XXX\Gestalt_System.exe',
    [string]$VcpkgRoot = 'D:\GestaltVision\vcpkg',
    [int]$MapId = 4,
    [int]$TimeoutSeconds = 300,
    [int]$DumpEvery = 10
)

$ErrorActionPreference = 'Stop'
$RepoRoot = $PSScriptRoot
$GestaltExe = Join-Path $RepoRoot 'build\Release\gestalt.exe'
$Config = Join-Path $RepoRoot 'configs\gestalt_infantry_outpost.yaml'
$PythonExe = Join-Path $RepoRoot '.venv\Scripts\python.exe'
$WsProbe = Join-Path $RepoRoot 'tools\ws_port_probe.py'
$VcpkgBin = Join-Path $VcpkgRoot 'installed\x64-windows\bin'
$OpenVinoBin = Join-Path $RepoRoot '.venv\Lib\site-packages\openvino\libs'

foreach ($required in @(
    $GameExe,
    $GestaltExe,
    $Config,
    $PythonExe,
    $WsProbe,
    $VcpkgBin,
    $OpenVinoBin
)) {
    if (-not (Test-Path -LiteralPath $required)) {
        throw "Required path not found: $required"
    }
}

function Get-GameProcess {
    Get-Process -Name 'RobotBridgeDemo-Win64-Shipping' `
        -ErrorAction SilentlyContinue |
        Sort-Object StartTime -Descending |
        Select-Object -First 1
}

function Get-ListenerPorts([int]$ProcessId) {
    $ports = foreach ($line in (netstat -ano -p tcp)) {
        if ($line -match '^\s*TCP\s+127\.0\.0\.1:(\d+)\s+\S+\s+LISTENING\s+(\d+)\s*$') {
            if ([int]$Matches[2] -eq $ProcessId) {
                [int]$Matches[1]
            }
        }
    }
    $ports | Sort-Object -Unique
}

function Find-WebSocketPort([int]$ProcessId) {
    foreach ($port in (Get-ListenerPorts $ProcessId)) {
        & $PythonExe $WsProbe $port 2>$null
        if ($LASTEXITCODE -eq 0) {
            return $port
        }
    }
    return 0
}

Write-Host 'Closing old Gestalt game processes...'
Get-Process -Name 'RobotBridgeDemo-Win64-Shipping','Gestalt_System' `
    -ErrorAction SilentlyContinue |
    Stop-Process -Force
Start-Sleep -Seconds 2

$gameArgs = @(
    '-externalvisioncontrol',
    '-automationcontrol',
    '-visionbridge',
    '-wsbind=127.0.0.1',
    '-AutoStart',
    "-MapId=$MapId",
    '-SkipMatchStart',
    '-windowed',
    '-ResX=1280',
    '-ResY=720'
)

Write-Host "Starting Gestalt game: $GameExe"
Start-Process -FilePath $GameExe -ArgumentList $gameArgs

$deadline = (Get-Date).AddSeconds(60)
do {
    Start-Sleep -Milliseconds 500
    $game = Get-GameProcess
} until ($game -or (Get-Date) -gt $deadline)

if (-not $game) {
    throw 'The Gestalt game process did not start within 60 seconds.'
}

Write-Host "Game PID: $($game.Id)"
Write-Host 'Waiting for the WebSocket bridge...'

$deadline = (Get-Date).AddSeconds(45)
$wsPort = 0
do {
    $wsPort = Find-WebSocketPort $game.Id
    if (-not $wsPort) {
        Start-Sleep -Milliseconds 500
    }
} until ($wsPort -or (Get-Date) -gt $deadline)

if (-not $wsPort) {
    throw 'Could not find the Gestalt WebSocket bridge port.'
}

$env:PATH = "$VcpkgBin;$OpenVinoBin;$env:PATH"

Write-Host "WebSocket port: $wsPort"
Write-Host 'Starting the infantry high-ground outpost test...'
Write-Host "Debug images: $(Join-Path $RepoRoot 'ui_dump')"
Write-Host 'Select the reprojection window and press q to stop safely.'

Push-Location $RepoRoot
try {
    & $GestaltExe `
        $wsPort `
        $Config `
        '--setup=1' `
        '--fire=1' `
        '--keyboard=0' `
        "--timeout=$TimeoutSeconds" `
        "--dumpui=$DumpEvery"
    exit $LASTEXITCODE
}
finally {
    Pop-Location
}
```
---
### 4. 修改路径

打开 `run-infantry-outpost.ps1`，把：

```powershell
[string]$GameExe = 'XXX\Gestalt_System.exe'
```

改成实际游戏路径。例如：

```powershell
[string]$GameExe = 'D:\SteamLibrary\steamapps\common\GestaltSystem\Gestalt_System.exe'
```

如果 vcpkg 不在默认位置，也要修改：

```powershell
[string]$VcpkgRoot = 'D:\GestaltVision\vcpkg'
```
这两个路径通常只需要设置一次。

---
### 5. 创建双击启动文件
在项目根目录新建：
```text
start-infantry-outpost.bat
```
写入：

```bat
@echo off
cd /d "%~dp0"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0run-infantry-outpost.ps1"
pause
```
`pause` 会在执行结束或发生错误时保留窗口，便于查看日志。

---
### 6. 检查文件结构
最终应当包含：

```text
D:\GestaltVision\sp_vision_25_gestalt_system_bridge
├─ run-infantry-outpost.ps1
├─ start-infantry-outpost.bat
├─ build
│  └─ Release
│     └─ gestalt.exe
├─ configs
│  └─ gestalt_infantry_outpost.yaml
├─ tools
│  └─ ws_port_probe.py
└─ .venv
   └─ Scripts
      └─ python.exe
```
---
### 7. 一键启动

双击：

```text
start-infantry-outpost.bat
```
成功时会看到类似输出：

```text
Game PID: 13568
WebSocket port: 27857
Starting the infantry high-ground outpost test...
```

随后蓝方步兵会前往 15 号高地，并开始攻击红方旋转前哨站。

需要结束时，选中 `reprojection` 窗口并按 `q`，让程序停止开火并正常释放控制权。

> 脚本启动时会强制关闭已有的格式塔游戏进程，不要在需要保留当前游戏状态时运行。

