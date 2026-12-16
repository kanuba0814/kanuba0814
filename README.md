### kanuba0814

2027 届本科，机械电子工程。现在主攻 AI Agent 的 harness：怎么给 Agent 定规则、拆任务、隔离权限，以及由 harness 自己核对结果，而不是相信 Agent 的自述。

代码大多由 AI Agent 来写。我负责定义问题、定验收标准，并对结果负责。下面的机器人项目就是用这套方法做出来的：仓库保留了按日期排列的里程碑提交和失败记录，能脱离硬件跑的测试都由 CI 运行。仿真、纯逻辑自检和实物验证分开写，没验证过的就写没验证过。

#### Agent harness 与开发者工具

| 时间 | 项目 | 做了什么 |
|---|---|---|
| 2026.08– | [agent-workflow](https://github.com/kanuba0814/agent-workflow) | 审计 Agent 交接：30 次实现里 27 次正常退出，但 19 份独立复查中有 18 份含 blocker / reject / 高风险结论。据此改了执行合同，并加了回归检查 |
| 2026.09– | [pi-loadouts](https://github.com/kanuba0814/pi-loadouts) | Claude Code 的子代理 harness。子代理配置存成 git 分支；每次运行隔离凭据，只放白名单里的工具和模型；`--verify` 由 harness 自己跑，子代理说“通过”不算数；结果合同不完整也不算成功。23 个测试 |
| 2026.11– | [nqd](https://github.com/kanuba0814/nqd) | 一张 GPU 上的本地模型协商：要换模型先申请租约，冲突时返回谁在用、切换要丢多少 KV cache，以及可选做法，不悄悄切换。给 Claude Code 提供 MCP 工具。21 个测试跑在模拟机器上，真实 GPU 上的切换还没验证 |

#### 用这套方法做的工程

| 时间 | 项目 | 学到 / 做到了什么 |
|---|---|---|
| 2026.02–05 | [cam-imu-sync](https://github.com/kanuba0814/cam-imu-sync) | 相机-IMU 时间同步。Kalibr 估出的时间偏移每次重启都会跳变；把两路时间戳统一映射到同一个 steady clock，并改了 IMU 驱动之后，跨启动 timeshift 极差从 **972 ms 降到 2.48 ms**（CI 用仓库里的 Kalibr 输出复算） |
| 2026.03–05 | [ORB_SLAM3_ROS2](https://github.com/kanuba0814/ORB_SLAM3_ROS2) | ORB-SLAM3 回放频繁 reset。在封装层调参、加门控绕了很久都没解决；目前的主要嫌疑是数据开头视差太低，单目初始化反复失败，还没有逐行核实到 reset 路径。弯路和证据都保留了 |
| 2026.04–07 | [NanoSoul](https://github.com/kanuba0814/NanoSoul) | ESP32-P4 端侧感知与决策（团队作品，固件由我提交）。人脸检测 **8 fps**、表情 **30 fps**，语音全链路 120 s 压测无 reset。运动部分只过了纯逻辑自检 |
| 2026.08 | [puzzle-arm](https://github.com/kanuba0814/puzzle-arm) | 电赛 E 题，三人队。OpenCV + 五轴 IK 拼图。实机四片拼装，按关节回读反推的末端偏差为 **1.0–3.6 mm**；CI 跑 206 个测试，另有一个已知的求解失败样例 |
| 2026.08 | [raicom-2026-sim](https://github.com/kanuba0814/raicom-2026-sim) | 睿抗工业组，队伍获全国三等奖，15 个包由我完成。规则没确认的数值不写死；速度闸门、健康看门狗和安全状态机在仿真和单测中验证，没有上过实车；230 个测试 |
| 2026.08– | [soarm-car](https://github.com/kanuba0814/soarm-car) | 毕设：家庭服务机器人。FAST-LIO + ICP 定位、Nav2、房间搜索、语义记忆。**仿真**中定位估计的终点误差 0.14–0.17 m，实车尚未跑通；VLM 增益未证实 |

另有 [homelab-infra](https://github.com/kanuba0814/homelab-infra)：家里的软路由、监控和备份配置。动手迁移前先做一次只读盘点，把风险分级后再动。

#### 技能

Claude Code / Codex / pi coding agent · MCP · Node.js · Python · pytest / node:test / GitHub Actions · C / C++ · ESP-IDF / FreeRTOS · ROS 2 · Nav2 · FAST-LIO · ORB-SLAM3 · Kalibr · OpenCV · Linux / systemd · Docker / Podman
