# 对接视觉项目

**到这里应该才是我们的重点，但是目前我自己的实测觉得效果并不好，原因在于原项目的桥和济瞄高度适配，改一个项目会影响相当多的东西，这里确实不好做，我日前在调试的武科在这上面的表现就不好，我接下来还是会一点点修改，之后的计划是改一改这个桥，适配是一方面，还要做到的是让自瞄跑出来。之后我也会一点点地把做到的问题汇总，做一个Q&A希望大家不会步我的后尘踩坑吧！**

这个地方我也在不断尝试和优化吧，只能说给大家一些普通的建议和做法的安排，这些是基于我完成武科的部署的基础上完成的一些东西，大家可以尝试一下。
---

**这个东西我觉得我放在这里也就是抛砖引玉了，这里的步骤是基于我对武科的进行适配所做的，大体上是符合武科的方案，能用能打，但效果不好，我认为还是我桥的相关适配做的很差，大家肯定要根据自己要跑的哪个方案去改，这个地方需要大家灵活一些。**

*之后我也是计划做一版比较规范的桥，能够带大量的自适应方法去搞这个适配，希望能试试吧！也希望有余力的同学也能做一做。*

### 1. 复制格式塔桥文件

把下面这些文件复制到新的视觉项目中：

```text
io\gestalt\game_link.hpp
io\gestalt\game_link.cpp
io\gestalt\shared_frame_capture.hpp
io\gestalt\shared_frame_capture.cpp
io\gestalt\win_capture.hpp
```

再把 `easywsclient` 放入：

```text
third_party\easywsclient
```

最终目录可以是：

```text
your_vision_project
├─ io
│  └─ gestalt
│     ├─ game_link.hpp
│     ├─ game_link.cpp
│     ├─ shared_frame_capture.hpp
│     ├─ shared_frame_capture.cpp
│     └─ win_capture.hpp
└─ third_party
   └─ easywsclient
      ├─ easywsclient.hpp
      └─ easywsclient.cpp
```

---

### 2. 修改 CMake

在新视觉项目的可执行程序中加入：

```cmake
target_sources(your_vision PRIVATE
  io/gestalt/game_link.cpp
  io/gestalt/shared_frame_capture.cpp
  third_party/easywsclient/easywsclient.cpp
)

target_include_directories(your_vision PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}
  ${CMAKE_CURRENT_SOURCE_DIR}/third_party/easywsclient
)

target_link_libraries(your_vision PRIVATE
  ${OpenCV_LIBS}
  Eigen3::Eigen
  nlohmann_json::nlohmann_json
  fmt::fmt
  ws2_32
  iphlpapi
)
```

将 `your_vision` 替换成新视觉项目实际的 CMake target 名称。

需要准备的依赖包括：

```text
OpenCV
Eigen3
nlohmann-json
fmt
easywsclient
```

---

### 3. 整理视觉算法接口

把新视觉项目的算法整理成下面这种形式：

```cpp
struct AimResult
{
  bool control = false;
  double yaw_deg = 0.0;
  double pitch_deg = 0.0;
  bool fire = false;
};

AimResult process_image(
  const cv::Mat & image,
  double timestamp_s,
  const Eigen::Matrix3d & R_camera2world);
```

其中：

- `image` 是游戏画面；
- `timestamp_s` 是该画面的呈现时间；
- `R_camera2world` 是该画面对应的相机姿态；
- `yaw_deg` 和 `pitch_deg` 必须是角度制；
- `fire` 表示是否开火。

将 `process_image()` 内部替换成新视觉项目原来的检测、跟踪和瞄准代码。

---

### 4. 连接格式塔

程序从命令行接收 WebSocket 端口：

```cpp
const int ws_port = std::stoi(argv[1]);

io::gestalt::GameLink link(ws_port);

while (!link.connected()) {
  std::this_thread::sleep_for(
    std::chrono::milliseconds(100));
}

const uint64_t generation =
  link.connection_generation();
```

申请玩家 `0` 的外部瞄准控制权：

```cpp
link.exec("ExtAimClaim 0 1");
link.exec("UEExec RBTakeOver 0");
link.exec("UEExec r.VisionBridge.Enable 1");
```

等待玩家 `0` 对应的机器人属性表出现：

```cpp
std::optional<int> robot_map;

for (int i = 0; i < 100 && !robot_map; ++i) {
  robot_map = link.find_player(0);
  std::this_thread::sleep_for(
    std::chrono::milliseconds(100));
}

if (!robot_map) {
  throw std::runtime_error("player 0 robot not found");
}

double hold_yaw_deg =
  link.attr(*robot_map, io::gestalt::attr::kTurretYaw)
    .value_or(0.0);

double hold_pitch_deg =
  link.attr(*robot_map, io::gestalt::attr::kTurretPitch)
    .value_or(0.0);
```

设置相机：

```cpp
link.apply_camera(R"({
  "enabled": 1,
  "fovDegrees": 25,
  "armLength": 0,
  "shutterSpeed": 120,
  "iso": 600
})");
```

---

### 5. 启动控制权续约线程

控制权需要定时续约。加入：

```cpp
std::atomic<bool> running{true};

std::thread heartbeat([&] {
  while (running) {
    if (!link.exec_if_generation(
          "ExtAimClaim 0 1",
          generation)) {
      running = false;
      break;
    }

    std::this_thread::sleep_for(
      std::chrono::seconds(1));
  }
});
```

不要把续约代码放在模型推理循环中。

---

### 6. 打开游戏共享帧

```cpp
io::gestalt::SharedFrameCapture capture;

if (!capture.init(ws_port, 10000)) {
  running = false;
  heartbeat.join();
  throw std::runtime_error(
    "Gestalt shared frame unavailable");
}
```

随后通过：

```cpp
auto frame = capture.grab(100);
```

取得游戏图像和同帧相机数据。

---

### 7. 转换相机坐标系

新增一个转换函数：

```cpp
Eigen::Matrix3d camera_to_world(
  const io::gestalt::CapturedFrame & frame)
{
  const auto & q = frame.camera_quaternion_ue_xyzw;

  Eigen::Quaterniond q_camera_ue(
    q[3], q[0], q[1], q[2]);
  q_camera_ue.normalize();

  const Eigen::Matrix3d S_ueworld_to_rh{
    {1,  0, 0},
    {0, -1, 0},
    {0,  0, 1}
  };

  const Eigen::Matrix3d R_cvcam_to_uecamera{
    {0,  0, 1},
    {1,  0, 0},
    {0, -1, 0}
  };

  return
    S_ueworld_to_rh *
    q_camera_ue.toRotationMatrix() *
    R_cvcam_to_uecamera;
}
```

---

### 8. 编写视觉主循环

```cpp
while (running) {
  if (
    !link.connected() ||
    link.connection_generation() != generation) {
    break;
  }

  auto frame = capture.grab(100);

  if (!frame.ok || !frame.has_camera_pose) {
    continue;
  }

  if (
    frame.writer_process_id != capture.process_id() ||
    frame.takeover_player_id != 0) {
    continue;
  }

  Eigen::Matrix3d R_camera2world =
    camera_to_world(frame);

  AimResult result = process_image(
    frame.img,
    frame.t_present,
    R_camera2world);

  if (!result.control) {
    link.exec_if_generation(
      fmt::format(
        "UEExec RBExtAim 0 {:.2f} {:.2f} 0",
        hold_yaw_deg,
        hold_pitch_deg),
      generation);
    continue;
  }

  hold_yaw_deg = result.yaw_deg;
  hold_pitch_deg = result.pitch_deg;

  const std::string command = fmt::format(
    "UEExec RBExtAim 0 {:.2f} {:.2f} {}",
    result.yaw_deg,
    result.pitch_deg,
    result.fire ? 1 : 0);

  if (!link.exec_if_generation(
        command,
        generation)) {
    break;
  }
}
```

如果新视觉项目输出的是弧度，需要先转换：

```cpp
double yaw_deg = yaw_rad * 180.0 / CV_PI;
double pitch_deg = pitch_rad * 180.0 / CV_PI;
```

如果云台转动方向相反，就在桥接层调整 yaw 或 pitch 的符号，不要修改检测器。

---

### 9. 退出时释放控制权

主循环结束后执行：

```cpp
running = false;

if (heartbeat.joinable()) {
  heartbeat.join();
}

link.exec(fmt::format(
  "UEExec RBExtAim 0 {:.2f} {:.2f} 0",
  hold_yaw_deg,
  hold_pitch_deg));
link.exec("ExtAimClaim 0 0");
link.exec("UEExec RBTakeOver release");
```

程序异常、模型报错或用户按退出键时，也要执行相同的释放操作。

---

### 10. 启动游戏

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

把 `XXX` 替换成实际游戏路径。

游戏启动后，按照前文的端口探测步骤取得：

```powershell
$wsPort
```

---

### 11. 编译并运行新视觉项目

```powershell
cmake -S . -B build `
  -G "Visual Studio 17 2022" `
  -A x64 `
  -DCMAKE_BUILD_TYPE=Release

cmake --build build --config Release
```

运行：

```powershell
.\build\Release\your_vision.exe $wsPort
```

将 `your_vision.exe` 替换成新视觉项目实际生成的程序名。

---

### 12. 按顺序测试

第一次对接时按下面的顺序测试：

1. 确认 WebSocket 能连接；
2. 确认 `capture.grab()` 能取得图像；
3. 只运行目标检测，不发送云台命令；
4. 发送云台命令，但始终使用 `fire=0`；
5. 确认 yaw、pitch 的方向、单位和零点正确；
6. 最后再允许视觉项目输出 `fire=1`。

完成以上步骤后，如果说问题不大的话，这个视觉项目就已经通过桥接层接入格式塔。

