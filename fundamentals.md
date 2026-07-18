# 你需要知道

---

### 01 格式塔系统是什么

格式塔系统是针对于RM做的仿真游戏，有AI对战也有玩家操控在。目前游戏是发布在steam上(这个大家应该都有账号吧)

![格式塔游戏](./1.png)

![格式塔游戏界面](./格式.png)



大家下载安装好游戏后要了解游戏安装的根目录，基本上经常玩steam的同学应该很了解。例如我的就是在 `D:\steam\steamapps\common\GestaltSystem` 这个目录下。

**需要注意，普通方式双击游戏只能进行正常游玩。要让外部视觉程序接管云台和开火，还必须使用指定的启动参数启动游戏。**

*ps：这里既可以用powershell，也可以在steam对应游戏的属性-启动选项里进行修改*

---
### 02 格式塔给视觉程序提供了什么

我就拿这套济瞄举例 

```text
格式塔游戏
├─ 共享内存：发送游戏画面和同一帧的相机信息
└─ WebSocket：发送车辆状态，接收云台和开火命令
          ↕
      sp_vision
检测 → PnP → 跟踪 → 预测 → 瞄准 → 开火
```

格式塔主要提供了以下几类能力：

- 通过共享内存向视觉程序发送游戏画面；
- 同时发送该帧对应的时间戳、相机位置、相机姿态和 FOV；
- 通过 WebSocket 推送车辆血量、云台角度、弹量和比赛状态；
- 允许视觉程序接管指定车辆的云台；
- 接收视觉程序计算出的 yaw、pitch 和开火指令；
- 在视觉程序退出或断开连接后自动释放控制。

> **重要：** 格式塔和视觉程序必须运行在同一台电脑上。虚拟机我觉得肯定是不行的，图像不是通过普通网络传输，而是通过 Windows 本机共享内存传输；WebSocket 也只监听 `127.0.0.1`。

### 03 游戏需要怎样启动

为了打开外部视觉接口，启动格式塔时需要附加以下参数：

```text
-externalvisioncontrol
-automationcontrol
-visionbridge
-wsbind=127.0.0.1
```

---

这些参数都会在 PowerShell 中设置：

| 参数 | 用途 |
|---|---|
| `-externalvisioncontrol` | 开放外部瞄准控制接口 |
| `-automationcontrol` | 开放靶场测试和自动化接口 |
| `-visionbridge` | 启用共享内存画面桥 |
| `-wsbind=127.0.0.1` | WebSocket 只允许本机连接 |

其中我的经验中有一点，参数 `-externalvisioncontrol` 必须写成一个独立参数，不能写成 `-externalvisioncontrol=1`。

我的代码里使用 PowerShell 脚本自动添加这些参数，所以实际使用时不需要每次手工输入。后续章节我也设计这一点了。

### 04 游戏是怎么跟自喵程序沟通的

这里的内容我其实也没有看太明白，只是摸着石头过河，大体上游戏和视觉程序是通过桥来沟通的，这里的“桥”并不是某一个单独的软件，而是由游戏端接口和 sp_vision 端适配代码共同组成的一条闭环链路。

整个桥接可以分为两条通道：
这里还是用官方的这个举例
```text
数据通道：格式塔 → 共享内存 → sp_vision
控制通道：格式塔 ↔ WebSocket ↔ sp_vision
```
**这里我向GPT询问，得到的结果是这样的：**

**共享内存负责传输高频数据：当前帧图像、帧编号、时间戳、相机位置和姿态、水平 FOV、相机吊臂长度，以及当前视角和接管对象的身份信息。**

**WebSocket 负责低带宽的状态与控制：订阅车辆血量、队伍、兵种、云台角度、弹量和比赛状态；申请或释放外部瞄准；切换车辆视角；设置视觉相机；发送 yaw、pitch 和开火请求。**

**图像没有通过 WebSocket 发送，是因为共享内存不需要图像编码和解码，延迟更低，而且能把像素与相机姿态放在同一个原子帧包中。**

那么对于 WebSocket 接口，还是比较好搞的

游戏会在本机打开一个动态端口：
```text
ws://127.0.0.1:<动态端口>/
```
桥主要使用三个 JSON-RPC 方法：
| 方法 | 用途 |
|---|---|
| `attribute.watchAttributeMaps` | 订阅车辆和比赛属性 |
| `console.exec` | 发送接管、瞄准、导航等游戏命令 |
| `rgbCamera.applySettings` | 设置 FOV、曝光和相机吊臂 |

以源代码里的济瞄为例，sp_vision 对 WebSocket 的封装位于：

```text
io/gestalt/game_link.cpp
io/gestalt/game_link.hpp
```
**AttributeMap 可以理解为游戏对外提供的实时属性表。桥会从中读取 Health、PlayerId、TeamId、TurretYaw、TurretPitch、BulletFiredTotal、DamageAppliedTotal、AITargetMode 和 MatchStatus 等信息。程序不仅发送瞄准命令，还会根据这些遥测确认游戏是否真正产生了响应。**

对于视觉程序来说，和这个游戏互动起来的流程呢就是这样的：
```text
确认车辆身份
    ↓
ExtAimClaim：申请外部瞄准控制
    ↓
RBTakeOver：切换到该车辆视角
    ↓
applySettings：设置 FOV 和相机位置
    ↓
验证连续新帧、相机参数和对象身份
    ↓
用小角度命令验证云台实际响应
    ↓
进入自瞄循环
```
#### 进入控制循环

进入控制循环后，sp_vision 发送：

```text
UEExec RBExtAim <player_id> <yaw> <pitch> <fire>
```
其中 `fire=1` 只是请求开火。游戏仍会检查弹药、热量、车辆是否存活以及是否仍持有有效控制权；真正的出膛数应读取 `BulletFiredTotal`，不能用发送了多少次 fire 命令代替。

#### 租约与失效保护

`ExtAimClaim` 是带租期的控制权，不是永久锁定。sp_vision 需要由独立线程约每秒续租一次；若游戏约 5 秒收不到续租，会自动释放外控并恢复原控制模式。

开火请求还有更短的 watchdog。外部程序停止持续发送后，游戏会自动松开扳机。因此，即使 sp_vision 崩溃或 WebSocket 断开，也不会永久占用云台或持续射击。

正常退出仍应按以下顺序主动释放：

```text
发送 fire=0
    ↓
停止 Claim 心跳
    ↓
ExtAimClaim <pid> 0
    ↓
RBTakeOver release
    ↓
确认 AITargetMode 已恢复
```

#### 算法闭环

桥接成功后，每一帧会经历：

```text
共享内存读取画面
    ↓
YOLO 检测装甲板
    ↓
PnP 解算三维位置
    ↓
Tracker / EKF 跟踪目标
    ↓
Aimer 预测未来命中位置
    ↓
Shooter 判断是否请求开火
    ↓
RBExtAim 将 yaw、pitch、fire 发回游戏
    ↓
AttributeMap 返回实际云台、出膛和伤害结果
```
所以说，判断连接成功不能只看“WebSocket 已连接”，而要同时确认：

```text
WebSocket 属于正确游戏 PID
+ 共享画面属于同一个 PID
+ 图像与相机姿态来自同一帧
+ 当前画面属于正在控制的车辆
+ 游戏实际执行了云台或射击命令
```
**上述条件全部成立，才算建立了完整的格式塔自瞄闭环。(其实能瞄准能打弹能打中就调得差不多了)**

