# 首次测试

我的经验是先确定桥和视觉程序都没问题了再进行，如果不这样哪怕是用AI帮忙也是白白浪费Token

## 01 启动游戏
在 PowerShell 执行（最好是管理员）

这里的XXX还是你游戏安装的路径！

```powershell
$gameExe = 'XXX\Gestalt_System.exe'

Start-Process -FilePath $gameExe -ArgumentList @(
  '-externalvisioncontrol',
  '-automationcontrol',
  '-visionbridge',
  '-wsbind=127.0.0.1',
  '-AutoStart',
  '-MapId=4',
  '-SkipMatchStart',
  '-windowed',
  '-ResX=1280',
  '-ResY=720'
)

```
启动后，任务管理器中通常会看到实际游戏进程：
```text
RobotBridgeDemo-Win64-Shipping.exe
```
![游戏进程示例](./2.png)

像这样就对了奥！

> **不要删除下面的参数，这是我的血泪经验啊！！！**

- `-externalvisioncontrol`：允许 Shipping 外部视觉最小白名单；必须是裸参数，不能写成 `=1`。
- `-visionbridge`：创建共享帧通道。
- `-wsbind=127.0.0.1`：把 WebSocket 限制在本机回环。
- `-automationcontrol`：允许靶场/bench 自动化命令。
- `-SkipMatchStart`：停在准备阶段，让视觉程序完成接管后再开始。
- `-ResX=1280 -ResY=720`：与仓库配置中的相机内参一致。

## 02 创建 WebSocket 端口探测脚本

这个脚本主要还是为了验证这个桥到底怎么样，能不能用了

原作者仓库没有附带这个辅助脚本；我的 `feature/infantry-highground-bridge` 分支已经准备好了该文件。

作用就是

> 找到游戏本次启动时开放的 WebSocket 控制接口端口，并确认它确实是格式塔连接桥，而不是其他程序的端口。
>
> 游戏启动时虽然指定了 `-wsbind=127.0.0.1`，但这里只规定监听地址是本机，并没有固定端口。游戏每次启动时，实际端口可能发生变化，因此不能把端口号写死。

如果使用我的功能分支，可以直接使用该文件，无需重复创建。如果从原作者仓库开始适配，则需要在 sp_vision 根目录创建：
```text
tools\ws_port_probe.py
```
内容：
```python
import sys
from websockets.sync.client import connect


def main() -> int:
    try:
        ws = connect(f"ws://127.0.0.1:{int(sys.argv[1])}/", open_timeout=2)
        ws.close()
        return 0
    except Exception:
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

## 03 找到游戏的动态 WebSocket 端口

在 sp_vision 根目录执行：

```powershell
$game = Get-Process -Name 'RobotBridgeDemo-Win64-Shipping' |
  Sort-Object StartTime -Descending |
  Select-Object -First 1

$ports = foreach ($line in (netstat -ano -p tcp)) {
  if ($line -match '^\s*TCP\s+127\.0\.0\.1:(\d+)\s+\S+\s+LISTENING\s+(\d+)\s*$') {
    if ([int]$Matches[2] -eq $game.Id) {
      [int]$Matches[1]
    }
  }
}

$wsPort = 0
foreach ($port in ($ports | Sort-Object -Unique)) {
  & .\.venv\Scripts\python.exe .\tools\ws_port_probe.py $port
  if ($LASTEXITCODE -eq 0) {
    $wsPort = $port
    break
  }
}

"Game PID: $($game.Id)"
"WebSocket port: $wsPort"
```

正常结果中 `$wsPort` 必须大于 0。

![1](./3.png)

像这样就说明是对的了！

说明啊端口探测已经成功：
Game PID: 13568
WebSocket port: 27857
说明游戏的格式塔 WebSocket 桥已经正常启动。保持游戏运行！

## 04 启动自瞄调试程序

先使用 GitHub 仓库已有的前哨站验收配置：

```powershell
$repo = 'D:\GestaltVision\sp_vision_25_gestalt_system_bridge'
$env:PATH = "D:\GestaltVision\vcpkg\installed\x64-windows\bin;$repo\.venv\Lib\site-packages\openvino\libs;$env:PATH"

Set-Location $repo
.\build\Release\gestalt.exe $wsPort .\configs\gestalt_sentry_outpost.yaml --timeout=300 --dumpui=10
```
如果对了的话会出现

![1](./4.png)

这段话的意思是（个人想法）：先准备程序运行所需的路径和动态库，再启动 gestalt.exe，让蓝方哨兵用视觉算法射击红方旋转前哨站。

该配置会使用蓝方哨兵测试红方旋转前哨站，CPU 推理，100 发验收预算。不要在第一次联调时随意修改模型、分辨率、FOV 或相机内参。

然后是我的一些当时在操作的时候的一些想法这里觉得可能有同学会有疑问，先写一下

#### 运行参数

##### `--timeout=300`

`--timeout` 用于设置视觉程序的最长运行时间，单位为秒。

```text
300 秒 = 5 分钟
```

程序运行满 5 分钟后会自动退出，并释放对游戏瞄准系统的控制权。

#### 1.2 `--dumpui=10`

`--dumpui` 用于设置调试画面的保存间隔。

```text
每隔 10 帧保存一张识别结果图
```

调试图片通常保存在项目根目录下的：

```text
ui_dump
```

调试图片中一般会包含目标检测框、目标类别、预测点和瞄准点等信息。

> `dumpui` 的数值越小，保存图片越频繁，但会产生更多文件，并增加磁盘读写开销。

---
####  “蓝方哨兵测试红方旋转前哨站”是什么意思

测试场景由 `gestalt_sentry_outpost.yaml` 配置文件决定，其中包含以下关键参数：

```yaml
enemy_color: "red"
bench_shooter_entity: "66000012"
bench_shooter_class: 1004

bench_target: "outpost"
bench_allowance: 100
```
各参数的含义如下：

| 配置项 | 配置值 | 含义 |
|---|---:|---|
| `enemy_color` | `"red"` | 将红色装甲板识别为敌方目标 |
| `bench_shooter_entity` | `"66000012"` | 使用指定的蓝方哨兵实体进行测试 |
| `bench_shooter_class` | `1004` | 蓝方哨兵在游戏中的类别编号 |
| `bench_target` | `"outpost"` | 将旋转前哨站设置为测试目标 |
| `bench_allowance` | `100` | 本次测试最多提供 100 发弹丸 |
这里的“100 发验收预算”并不表示程序必须发射完全部 100 发弹丸，而是表示本次测试最多允许使用 100 发。
可以根据实际发射数量、命中数量和造成的伤害评估自瞄效果。

---
####  为什么不要随意修改模型和相机参数

视觉模型、游戏画面分辨率、相机视场角和相机内参之间存在对应关系。

当前测试配置使用的主要画面参数为：

```text
游戏分辨率：1280 × 720
水平视场角：25°
```
程序需要根据这些参数完成以下计算：
1. 将目标的像素坐标转换为相机坐标；
2. 估计装甲板相对于相机的位置和距离；
3. 计算云台需要旋转的角度；
4. 计算弹道补偿和射击提前量；
5. 预测旋转前哨站下一时刻的位置。
它们之间的关系可以简单理解为：
```text
画面分辨率和 FOV
        ↓
     相机内参
        ↓
目标位置与距离估计
        ↓
云台角度和弹道计算
        ↓
最终瞄准位置
```
如果游戏以 `1280 × 720` 运行，但配置文件使用了另一套分辨率或 FOV 对应的相机内参，可能出现以下问题：
- 目标检测框位置正确，但最终瞄准点发生偏移；
- 装甲板距离估计不准确；
- 云台运动方向正确，但始终无法命中；
- 弹道补偿量出现误差；
- 旋转前哨站的位置预测不准确。

> 因此，在首次运行和验收测试时，建议保持模型、游戏分辨率、FOV 和相机参数不变。确认整套流程能够正常运行后，再逐项修改并重新标定。


**在我的测试中也发现，有的时候哨兵会疯掉，不知道大家会不会遇见这样的情况，所以我还是会推荐用步兵吧。**

```text
configs\gestalt_infantry_outpost.yaml
```
####  步兵测试配置

配置文件中的主要场景参数如下：

```yaml
enemy_color: "red"

bench_shooter_entity: "66000008"
bench_shooter_class: 1003
bench_shooter_team: 1
bench_allowance: 550
bench_target: "outpost"

auto_fire: true
device: CPU
```

各参数的含义如下：

| 配置项 | 配置值 | 含义 |
|---|---:|---|
| `enemy_color` | `"red"` | 将红色装甲板识别为敌方目标 |
| `bench_shooter_entity` | `"66000008"` | 使用指定的蓝方步兵实体进行测试 |
| `bench_shooter_class` | `1003` | 蓝方步兵在游戏中的类别编号 |
| `bench_shooter_team` | `1` | 将射手设置为蓝方单位 |
| `bench_allowance` | `550` | 本次测试最多提供 550 发弹丸 |
| `bench_target` | `"outpost"` | 将红方旋转前哨站设置为目标 |
| `auto_fire` | `true` | 瞄准条件满足时允许程序自动开火 |
| `device` | `CPU` | 使用 CPU 运行 OpenVINO 模型推理 |

该配置用于准备阶段的自瞄测试。游戏不会进入完整比赛流程，也不会生成敌方机器人、教练系统或其他战斗 AI，便于单独观察视觉识别、目标预测和射击效果。

####  启动游戏和步兵视觉程序

我的功能分支已经附带一键启动脚本。下面仍然保留手动启动流程，方便首次联调时逐步确认游戏、端口和视觉程序是否正常。

首先设置教程中使用的路径：

```powershell
$repo = 'D:\GestaltVision\sp_vision_25_gestalt_system_bridge'
$gameExe = 'XXX\Gestalt_System.exe'

Set-Location $repo
```

将 `XXX` 替换成实际游戏目录并确认路径正确：

```powershell
Test-Path -LiteralPath $gameExe
```

返回 `True` 后，使用桥接参数启动游戏：

```powershell
Start-Process -FilePath $gameExe -ArgumentList @(
  '-externalvisioncontrol',
  '-automationcontrol',
  '-visionbridge',
  '-wsbind=127.0.0.1',
  '-AutoStart',
  '-MapId=4',
  '-SkipMatchStart',
  '-windowed',
  '-ResX=1280',
  '-ResY=720'
)
```

游戏启动后，按照前文的端口探测步骤取得 WebSocket 端口，并将结果保存在 `$wsPort` 中：

```powershell
"WebSocket port: $wsPort"
```

确认 `$wsPort` 不是 `0` 后，添加程序所需的动态库目录：

```powershell
$env:PATH = "D:\GestaltVision\vcpkg\installed\x64-windows\bin;$repo\.venv\Lib\site-packages\openvino\libs;$env:PATH"
```

最后启动步兵视觉程序：

```powershell
Set-Location $repo

.\build\Release\gestalt.exe `
  $wsPort `
  .\configs\gestalt_infantry_outpost.yaml `
  --setup=1 `
  --fire=1 `
  --keyboard=0 `
  --timeout=300 `
  --dumpui=10
```

其中：

- `$wsPort` 是当前游戏进程的 WebSocket 桥端口；
- `--keyboard=0` 表示关闭视觉程序的键盘移动控制，交由测试场景自动布置步兵；
- `--timeout=300` 表示测试最长运行 5 分钟；
- `--dumpui=10` 表示每隔 10 帧保存一张调试图片。

> 游戏重启后，PID 和 WebSocket 端口通常会发生变化。每次重新启动游戏后，都需要重新执行端口探测步骤，不能继续使用上一次的端口号。

