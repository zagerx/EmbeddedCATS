# PP 位置流方案（Qt ↔ controller）

> 目标：在 2LD2-CAN7020B（不支持 CSP）上，用 PP + 厂商 `0x103F` 在线变位实现
> “Qt 规划轨迹、控制器按 10 ms 下发位置”的两轴位置流。
> 依据：2026-12-08 台架实测与驱动器对象字典探测。
> 相关：[2LD2-CAN7020B 双轴驱动器说明](../02_驱动器说明/2LD2-CAN7020B双轴驱动器说明.md)、
> [驱动器配置基准](../02_驱动器说明/2LD2-CAN7020B驱动器配置基准.md)、
> [分层与线程模型](分层与线程模型.md)。

## 1. 目标

- Qt 负责轨迹规划：输出两轴 $q(t)$，按 10 ms 采样。
- 控制器负责执行：PP 模式 + `0x103F` 在线变位，按 10 ms 写 `607A`。
- 驱动器负责每段插值与位置环；末端由控制器收前视、减速停准。
- 不支持 CSP；不要求驱动器做轨迹插值。
- 验收：50 mm/s、500 mm/s² 下速度连续、末端误差 ≤ 10 指令单位、无故障；
  通信中断时安全停车。

## 2. 驱动器事实（2026-12-08 实测）

| 项 | 结果 |
|---|---|
| CSP/CSV/CST/IP | **不支持**：`60C2/60B0/60B1/60B2/60C1` 均 abort `0x06020000`；模式 8 使能报 `603F=0x5201` |
| `6082h` 轮廓结束速度 | 可写，但单段 PP 中不生效（到点仍降为 0） |
| 支持模式 | PP(1) / PV(3) / PT(4) / HM(6)；`6502h=0x3002D` |
| 在线变位 | `6040=0x103F`，不停车改目标；现有 `move.c` 已用 |
| PP 关键对象 | `607A` 目标、`6081` 轮廓速度、`6083/6084` 加/减速、`0x103F` 触发 |

20 ms 位置流实测（轴 1，80 mm）：

- 固定 `6081=50 mm/s`、`6083=6084=500 mm/s²`；每 20 ms 只写 `607A + 0x103F`；前视 5 mm；
- `606C` 在 0.25–0.70 s：min 99833、max 100166、avg 99954（50 mm/s，波动约 0.2%）；
- 终点 `607A=90012`、`6064=90011`（误差 1 指令单位），`603F=0`；
- 轴 1/轴 2 各做 5 mm/s、5 mm、来回 3 次，两电机都转，`603F=0`。

## 3. Qt 侧接口

### 3.1 固定参数

放 `firmware/controller/config/cats_stream.h`（或同等位置），只定义一处：

```c
#define CATS_STREAM_SPEED_MM_S     50.0f   /* 已验证 */
#define CATS_STREAM_ACCEL_MM_S2   500.0f   /* 已验证 */
#define CATS_STREAM_PERIOD_MS      10u     /* 设计周期；20 ms 已实测 */
#define CATS_STREAM_AXIS_MASK      0x03u   /* 两轴 */
```

改速度/加速度要重新编译；第一版不做运行时调参。

### 3.2 接口

```c
/* final_mm：本次运动的最终位置；控制器据此收前视、减速停准 */
enum controller_result controller_stream_start(const float final_mm[CONTROLLER_AXIS_COUNT]);

/* 一个点 = 一个 10 ms 周期的规划位置（绝对 mm） */
enum controller_result controller_stream_push(const float mm[CONTROLLER_AXIS_COUNT]);

/* 结束：清理/确认；可以晚到，不参与停止轨迹 */
enum controller_result controller_stream_end(void);
```

调用顺序：

```text
start(final_mm);
每 10 ms: push(q(t));
end();   // 可迟到
```

### 3.3 契约

- `push` 不做插值：一个点就是一个周期；稀疏关键点必须由 Qt 先采样。
- 相邻点每轴跳变必须满足 `|Δq| ≤ speed × period × 1.5`（50 mm/s、10 ms 时约 0.75 mm）；
  超限返回 `CONTROLLER_PARAM`，不入队、不发给驱动器。
- 两轴一起流；不想动的轴，`push` 填它当前 `6064`，原地保持。
- `start` 只允许在 `HOLDING`（已使能、无故障）调用。
- 短行程（< 约 2L，即 8–10 mm）不走流，用 `controller_move()` 单段 PP。
- 要在中间点停一下，用两次 `controller_move()`，不要用流。

### 3.4 为什么 `start` 要带终点

控制器给驱动器的目标是 `607A = q(t) + L`，不是 `q(t)`。最后必须把目标从
`q_final + L` 收回到 `q_final`，否则：

- 保持最后目标 → 冲过 L（50 mm/s 时约 5 mm）；
- 欠载立即停 → 可能停在 q_final 之前。

`end()` 迟到时，这个决定已经晚了。因此终点必须在 `start` 时告诉控制器；
不需要额外的 FINAL 标志，也不把前视泄漏给 Qt。

## 4. 控制器内部行为

### 4.1 前视

$$L=\frac{v^2}{2a}+2vT$$

50 mm/s、500 mm/s²、10 ms：2.5 + 1 = 3.5 mm，取 **4–5 mm**。20 ms 实测用 5 mm。

### 4.2 正常流

- `start`：检查 `HOLDING`；写 `6081/6083/6084` 一次；读 `6064` 记 `q0`；保存 `q_final`；算 L。
- `push`：进 3–5 点小缓冲；每 10 ms 写 `607A = q(t) + L`，再写 `6040 = 0x103F`。
- 只写 `607A + 0x103F`；`6081/6083/6084` 不重复写。

### 4.3 收尾

- 当 `q(t) ≥ q_final − L`，目标切到 `q_final`（不再加前视）；
- 驱动器按 `6084` 减速，停在 `q_final`；
- `end()` 只清理/确认，可迟到。

### 4.4 欠载（Qt 断流）

```text
缓冲空 → 保持最后目标 1–2 个周期（10–20 ms）
       → 仍无新点 → halt（按 6084 减速，保持使能）
       → 状态 UNDERRUN，转 HOLDING
```

- 不追 `q_last + L`，避免多走一个前视量；
- 不自动恢复；必须重新 `start()`；
- 停止位置不保证等于 `q_last`，需要重新规划；
- `controller_halt()` / `controller_estop()` 可随时抢占。

### 4.5 通信中断的安全边界

| 场景 | 行为 |
|---|---|
| Qt 线程停发 | 缓冲耗尽后 halt；停止位置在最后规划点附近 |
| 整个 controller 进程死掉 | 驱动器走到最后的 `q_last + L` 后停；**最大过冲 = L（4–5 mm）** |
| controller ↔ 驱动器 CAN 断 | SDO 超时/abort → `FAULT`；驱动器走完最后 PP 目标后停 |
| 需要驱动器自己 watchdog | 生产版改 RPDO + 启用 `5010h` PDO 看门狗，或启用心跳消费者 |

## 5. 限制

| 项 | 限制 |
|---|---|
| 速度 | 50 mm/s（已验证）；硬上限 250 mm/s 额定 / 500 mm/s 驱动上限 |
| 加速度 | 500 mm/s²（已验证）；硬上限 5000 mm/s² |
| 周期 | 10 ms（设计）；20 ms 已实测 |
| 轴 | 两轴；`CATS_STREAM_AXIS_MASK=0x03` |
| 状态 | 只允许 `HOLDING` 启动 |
| 短行程 | < 2L 用 `controller_move()` |
| CSP | 不支持；PP 每段仍是梯形，没有 S 曲线 |
| 同步 | 两轴没有硬件 SYNC，只有毫秒级 |
| 10 ms 两轴总线 | 每 10 ms 4 笔 SDO，约 20–40% 总线；需实测 |

## 6. 改造事项

### 6.1 配置

- 新增 `config/cats_stream.h`（或放 `cats_mech.h`）：
  `CATS_STREAM_SPEED_MM_S`、`ACCEL`、`PERIOD_MS`、`AXIS_MASK`。

### 6.2 control 层

- `include/control/control.h`：增加三个 stream 函数与契约注释。
- controller：
  - 新增流式状态（IDLE/RUNNING/UNDERRUN）与点缓冲（3–5 点）；
  - 10 ms 调度（按控制器 1 ms tick 计时）；
  - 前视 L、收尾 taper、欠载 halt；
  - `start` 记录 `q0/q_final`，`push` 入队，`end` 清理；
  - 与现有 `controller_move`/`halt`/`estop` 状态机衔接。

### 6.3 axis 层

- 新增 `axis_stream_start` / `axis_stream_point` / `axis_stream_end`；
- 只做 mm → pulse 换算、有限性检查、保存最后位置；
- 不出现 `607A/6040/0x103F`。

### 6.4 cia402 层

- 新增请求种类：`CIA402_REQ_STREAM_START`、`CIA402_REQ_STREAM_POINT`；
- `STREAM_START`：写 `6081/6083/6084`，置模式 PP；
- `STREAM_POINT`：只写 `607A`，再写 `6040=0x103F`；
- 复用现有 SDO 异步事务与故障归类；不新增阻塞调用。

### 6.5 Qt 侧

- 规划器放在应用层线程（不要放 UI 线程），按 10 ms 采样；
- 调用 `controller_stream_start/push/end`，不接触协议对象；
- 提前推 1–2 个点，缓冲吸收抖动；
- 中间点/拐角由规划器处理：连续过点靠采样，尖角要减速；
- 需要在中间点停：用两次 `controller_move()`。

### 6.6 反馈

- 位置/速度用 TPDO `6064/606C`（10 ms 或更快），不要 SDO 每 10 ms 轮询；
- UI 通过 `controller_info_get()` 读取快照；
- 欠载/故障状态上报。

## 7. 测试与验收

### 7.1 单元/自测

- `push` 跳变超限 → `CONTROLLER_PARAM`，不入队；
- 缓冲空 → 欠载 → halt；
- `start` 在非 HOLDING → `CONTROLLER_STATE`；
- `end` 迟到 → 仍按 `q_final` 收尾。

### 7.2 台架

1. 单轴 20 ms（已通过）：50 mm/s、500 mm/s²、5 mm 前视、80 mm；
2. 单轴 10 ms：同样参数，观察 `606C` 波动与总线占用；
3. 双轴 10 ms：观察两轴偏斜、总线、`603F`；
4. 速度阶梯：100 mm/s（L≈15 mm）、250 mm/s（L≈65 mm）逐档验证。

### 7.3 验收标准

- `606C` 速度波动 < 5%（20 ms 实测 0.2%）；
- 终点误差 < 10 指令单位；
- `603F=0`，无跟随误差/过流；
- Qt 断流测试：停止距离、停止时间、状态 `UNDERRUN` 符合预期；
- 两轴无明显不同步/异响。

## 8. 暂不做

- 运行时改速度/加速度（第一版编译期固定）；
- 运行时可切换轴集合（第一版两轴）；
- 稀疏关键点接口（控制器不插值）；
- CSP/CSV/CST（固件不支持）；
- PP 的 S 曲线（每段梯形；需要时用 `Pr2.23` 位置指令 FIR）；
- RPDO + PDO 看门狗（生产版再加）；
- 两轴硬件 SYNC（PP 无 SYNC）。

## 9. 变更记录

- 2026-12-08：初版。依据台架 CSP/6082 探测、20 ms 位置流实测、两轴可视测试；
  用户确认 `start(final)` + `push` + `end` 接口。
