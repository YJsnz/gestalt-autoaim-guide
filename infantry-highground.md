# 位置改变
按照刚才的步骤来讲，我们已经在对抗赛的地图中，有了一辆全向轮步兵，那么接下来就是要到一个对步兵来讲比较好打前哨站的地方，这里游戏里都也给了相应的接口，那接下来就是要改变其的位置，让他到中央高地。

*有的研究代码的同学可能会问，原系统好像给了键盘控制移动，确实有这个接口，但是我没研究明白移动的方法（尴尬😅）*

增加步兵高地前哨站测试

> **如果按照本教程克隆 `feature/infantry-highground-bridge` 分支，本章介绍的源码和配置改动已经包含在仓库中，不需要再次手工修改。以下内容主要用于解释实现原理，以及帮助从原作者仓库开始适配的读者。**

接下来我就一点点讲一下

## 1. 为什么需要这一步
原仓库已经能够生成射手、连接格式塔游戏并控制云台，但是原版 `gestalt.cpp` 使用的是固定移动位置：
```text
移动模式：5
目标位置：(-4.50, 3.00)m
```
原仓库虽然有前往 15 号高地的测试代码，但该测试控制的是蓝方哨兵，不是蓝方步兵。
因此，如果希望实现：
```text
蓝方步兵 → 自动走到 15 号高地 → 攻击红方旋转前哨站
```
就需要在原仓库的基础上增加一小段适配。

---
## 2. 我的代码增加了啥
主要增加两项内容：

1. 让 `gestalt.cpp` 可以从 YAML 中读取移动模式、标记点和目标坐标；
2. 新增步兵测试配置 `gestalt_infantry_outpost.yaml`。
新增的关键配置如下：

```yaml
bench_shooter_entity: "66000008"
bench_shooter_class: 1003
bench_shooter_team: 1

bench_shooter_move_mode: 60
bench_shooter_marker: 15
bench_shooter_goal_cm: [13, -306]
bench_shooter_goal_radius_cm: 60

bench_target: "outpost"
bench_allowance: 550
auto_fire: true
```
各参数的含义如下：

| 参数 | 含义 |
|---|---|
| `66000008` | 生成蓝方步兵 |
| `1003` | 步兵的游戏类别编号 |
| `60` | 使用指定标记点移动模式 |
| `15` | 前哨站附近的高地标记点 |
| `[13, -306]` | 高地的二维地图坐标，单位为厘米 |
| `60` | 距离目标点 60 厘米以内视为到达 |
| `550` | 本次测试提供的弹丸数量 |
| `auto_fire: true` | 满足瞄准条件后允许自动开火 |

---
## 3. `gestalt.cpp` 需要怎么修改
源码只需要修改三个位置。
### 3.1 增加移动参数变量

打开：

```text
src\gestalt.cpp
```

找到 `bench_shooter_entity`、`bench_shooter_class` 等测试场景变量的定义位置，在它们附近加入：

```cpp
int bench_shooter_move_mode = 5;
int bench_shooter_marker = -1;
std::vector<double> bench_shooter_goal_cm{-450.0, 300.0};
double bench_shooter_goal_radius_cm = 70.0;
```

这里使用原版的移动模式和目标坐标作为默认值，因此其他没有配置高地移动的 YAML 仍然可以保持原来的行为。
### 3.2 从 YAML 读取移动参数

找到程序读取 `yroot` 配置的代码，在读取其他 `bench_` 参数的位置加入：

```cpp
if (yroot["bench_shooter_move_mode"].IsDefined()) {
  bench_shooter_move_mode =
    yroot["bench_shooter_move_mode"].as<int>();
}

if (yroot["bench_shooter_marker"].IsDefined()) {
  bench_shooter_marker =
    yroot["bench_shooter_marker"].as<int>();
}

if (yroot["bench_shooter_goal_cm"].IsDefined()) {
  bench_shooter_goal_cm =
    yroot["bench_shooter_goal_cm"].as<std::vector<double>>();
}

if (yroot["bench_shooter_goal_radius_cm"].IsDefined()) {
  bench_shooter_goal_radius_cm =
    yroot["bench_shooter_goal_radius_cm"].as<double>();
}
```
### 3.3 替换原来的固定移动代码

找到原版中写死的代码：

```cpp
constexpr double kOutpostLobXcm = -450.0;
constexpr double kOutpostLobYcm = 300.0;
link.exec(fmt::format("SetAttribute 0 {} 5", ga::kMoveMode));
```

将固定坐标、移动命令和后面的到达等待循环替换成下面这段：

```cpp
if (bench_shooter_goal_cm.size() < 2) {
  tools::logger()->error(
    "[gestalt] shooter drive requires "
    "bench_shooter_goal_cm [x,y]");
  return 2;
}

const double shooter_goal_x_cm = bench_shooter_goal_cm[0];
const double shooter_goal_y_cm = bench_shooter_goal_cm[1];

if (bench_shooter_marker >= 0) {
  link.exec(fmt::format(
    "SetAttribute 0 {} {}",
    ga::kMoveMarker,
    bench_shooter_marker));
}

link.exec(fmt::format(
  "SetAttribute 0 {} {}",
  ga::kMoveMode,
  bench_shooter_move_mode));

auto t_drive_end =
  std::chrono::steady_clock::now() +
  std::chrono::duration<double>(120);

int tick = 0;
while (std::chrono::steady_clock::now() < t_drive_end) {
  auto x = link.attr(sentry, ga::kPosX);
  auto y = link.attr(sentry, ga::kPosY);

  if (tick % 2 == 0 && x && y) {
    tools::logger()->info(
      "[gestalt] shooter drive mode={} marker={} "
      "pos=({:.2f},{:.2f})m goal=({:.2f},{:.2f})m "
      "error={:.2f}m",
      bench_shooter_move_mode,
      bench_shooter_marker,
      *x / 100.0,
      *y / 100.0,
      shooter_goal_x_cm / 100.0,
      shooter_goal_y_cm / 100.0,
      std::hypot(
        *x - shooter_goal_x_cm,
        *y - shooter_goal_y_cm) / 100.0);
  }

  if (
    x && y &&
    std::hypot(
      *x - shooter_goal_x_cm,
      *y - shooter_goal_y_cm) <
      bench_shooter_goal_radius_cm) {
    arrived = true;
    break;
  }

  ++tick;
  std::this_thread::sleep_for(500ms);
}
```

原代码中位于等待循环之后的到达检查和停止移动代码需要保留：

```cpp
tools::logger()->info(
  "[gestalt] pos={} drive arrived={}",
  pos,
  arrived);

if (!arrived) {
  tools::logger()->error(
    "[gestalt] invalid bench: "
    "shooter did not reach requested marker");
  return 2;
}

link.exec(fmt::format(
  "SetAttribute 0 {} 2",
  ga::kMoveMode));
```

最终移动过程就是：先设置标记点 `15`，再设置移动模式 `60`，等待步兵进入目标点 60 厘米范围，最后使用模式 `2` 保持位置。

---
## 4. 新增完整的步兵配置

在 `configs` 目录中新建：

```text
configs\gestalt_infantry_outpost.yaml
```

完整内容如下：

<details>
<summary>展开查看完整的 gestalt_infantry_outpost.yaml</summary>

```yaml
enemy_color: "red"

#####----- bench scenario -----#####
bench_shooter_entity: "66000008"
bench_shooter_class: 1003
bench_shooter_team: 1
bench_allowance: 550
bench_shooter_move_mode: 60
bench_shooter_marker: 15
bench_shooter_goal_cm: [13, -306]
bench_shooter_goal_radius_cm: 60
bench_target: "outpost"
bench_damage_per_hit: 20
bench_boot_pitch: 10

#####----- detector / yolo -----#####
yolo_name: yolo11
yolo11_model_path: assets/yolo11.xml
classify_model: assets/tiny_resnet.onnx
device: CPU
min_confidence: 0.4
roi: { x: 320, y: 26, width: 640, height: 640 }
use_roi: true

threshold: 150
max_angle_error: 45
min_lightbar_ratio: 1.5
max_lightbar_ratio: 20
min_lightbar_length: 8
min_armor_ratio: 1
max_armor_ratio: 5
max_side_ratio: 1.5
max_rectangular_error: 25

#####----- tracker -----#####
min_detect_count: 3
max_temp_lost_count: 15
outpost_max_temp_lost_count: 75
max_frame_gap: 0.20

#####----- aimer -----#####
yaw_offset: 0
pitch_offset: 0
comming_angle: 60
leaving_angle: 20
decision_speed: 8
high_speed_delay_time: 0.20
low_speed_delay_time: 0.20

#####----- shooter -----#####
first_tolerance: 5
second_tolerance: 5
judge_distance: 2
auto_fire: true

#####----- geometry -----#####
R_gimbal2imubody: [1, 0, 0, 0, 1, 0, 0, 0, 1]
R_camera2gimbal: [0, 0, 1, -1, 0, 0, 0, -1, 0]
t_camera2gimbal: [0, 0, 0]

#####----- camera -----#####
camera_matrix: [2886.9, 0, 640.0, 0, 2886.9, 360.0, 0, 0, 1]
distort_coeffs: [0, 0, 0, 0, 0]
sim_quad_scale: 1.192
z_adapter: false
camera_json: '{"enabled":1,"fovDegrees":25,"armLength":0,"shutterSpeed":120,"iso":600}'
```

</details>

---
## 5. 部署时需要做什么

从原始 GitHub 仓库开始部署时，需要完成以下操作：

1. 按照第 3 节修改 `src\gestalt.cpp`；
2. 按照第 4 节新建 `gestalt_infantry_outpost.yaml`；
3. 重新编译 `gestalt.exe`。

项目中对应的两个文件是：

```text
src\gestalt.cpp
configs\gestalt_infantry_outpost.yaml
```
> 不能只复制 YAML 配置。原版 `gestalt.cpp` 不会读取新增的移动参数，因此源码和配置必须配套使用。

替换完成后，在“Developer PowerShell for VS 2022”中重新编译：

```powershell
$repo = 'D:\GestaltVision\sp_vision_25_gestalt_system_bridge'
Set-Location $repo

cmake -S . -B build `
  -G "Visual Studio 17 2022" `
  -A x64 `
  -DCMAKE_TOOLCHAIN_FILE=D:\GestaltVision\vcpkg\scripts\buildsystems\vcpkg.cmake
cmake --build build --config Release --target gestalt
```
编译完成后检查：

```powershell
Test-Path .\build\Release\gestalt.exe
```
返回 `True` 表示编译成功。

---
## 6. 启动步兵高地测试

先按照前文步骤启动格式塔游戏，并取得当前游戏的 WebSocket 端口 `$wsPort`。

游戏仍然使用教程约定的路径：

```text
XXX\Gestalt_System.exe
```
其中，`XXX` 需要替换成实际游戏安装目录。游戏必须使用 `MapId=4`，因为 15 号标记点属于该地图。

然后进入项目目录并添加运行库路径：

```powershell
$repo = 'D:\GestaltVision\sp_vision_25_gestalt_system_bridge'

$env:PATH = "D:\GestaltVision\vcpkg\installed\x64-windows\bin;$repo\.venv\Lib\site-packages\openvino\libs;$env:PATH"

Set-Location $repo
```
启动步兵测试：

```powershell
.\build\Release\gestalt.exe `
  $wsPort `
  .\configs\gestalt_infantry_outpost.yaml `
  --setup=1 `
  --fire=1 `
  --keyboard=0 `
  --timeout=300 `
  --dumpui=10
```
程序会自动完成：

```text
生成蓝方步兵
    ↓
前往 15 号高地
    ↓
到达后停止底盘
    ↓
接管云台
    ↓
识别并攻击红方前哨站
```

---

## 7. 如何判断是否成功

移动过程中，终端应显示类似内容：

```text
shooter drive mode=60 marker=15
goal=(0.13,-3.06)m error=...m
```

成功到达高地后应显示：

```text
drive arrived=true
```
随后会打开 `reprojection` 调试窗口，并开始识别和瞄准红方前哨站。
如果日志显示：

```text
mode=5
goal=(-4.50,3.00)m
```

说明当前运行的仍然是原版或旧版 `gestalt.exe`。此时需要重新编译，并确认运行的是：

```text
build\Release\gestalt.exe
```
如果步兵在 120 秒内没有到达目标区域，程序会停止测试，而不会在错误位置继续开火。

因为这个游戏的导航比较傻瓜，车会有卡地图的情况，可以等一会或者是重新进就会有所改善。

成功的话就是这样
![步兵高地自瞄测试效果](./5.png)

