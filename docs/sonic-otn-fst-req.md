# OTN FST设备部署SONiC-OTN软件框架需求规格

| 项目 | 内容 |
|------|------|
| 文档版本 | v0.3（草案） |
| 日期 | 2026-09-24 |
| 用途 | 内部研发实现依据 |
| 硬件假设 | 机架式FST平台 + ELSFP介质转换器（mini可插拔转发器 / media converter） |
| 编号规则 | R-<域>-<序号>；域：BU=基础启动 / HW=硬件平台 / OTAI=抽象接口 / FST=全光谱线路 / MGMT=配置管理 / PM=性能监测 / ALM=告警 / NBI=北向接口 / NFR=非功能 |

**修订记录**

| 版本 | 日期 | 修订说明 |
|------|------|----------|
| v0.1 | 2026-09-24 | 初稿：15项功能需求 + 4项非功能需求 |
| v0.2 | 2026-09-24 | 新增阶段路线图（P0–P3）；新增P0基础启动需求R-BU-01~05；全部需求标注实施阶段 |
| v0.3 | 2026-10-01 | 新增第10章：R-NBI-01 OpenConfig北向接口工作量评估（基于~/sonic-otn代码实况，自底向上估算） |

## 0. 需求清单

| 编号 | 标题 | 阶段 | 章节 |
|------|------|------|------|
| R-BU-01 | 容器编排与自愈 | P0 | 2 |
| R-BU-02 | 虚拟OTAI运行模式 | P0 | 2 |
| R-BU-03 | 机框级平台监控 | P0 | 2 |
| R-BU-04 | 最小管理通道 | P0 | 2 |
| R-BU-05 | 日志与可观测性 | P0 | 2 |
| R-HW-01 | 平台规格与多线卡（多ASIC）架构 | P0 | 2 |
| R-HW-02 | 线卡与ELSFP介质转换器热插拔 | P1 | 2 |
| R-OTAI-01 | OTAI对象模型与CRUD API | P2 | 3 |
| R-OTAI-02 | 通知与能力查询API | P2 | 3 |
| R-MGMT-01 | 预配置 | P1 | 5 |
| R-MGMT-02 | 同步配置操作 | P1 | 5 |
| R-MGMT-03 | 重启恢复 | P1 | 5 |
| R-PM-01 | 性能监测 | P3 | 6 |
| R-ALM-01 | 告警管理 | P3 | 6 |
| R-NBI-01 | OpenConfig北向接口 | P3 | 7 |
| R-NFR-01 | 可靠性 | 跨阶段 | 8 |
| R-NFR-02 | 性能与规模 | 跨阶段 | 8 |
| R-NFR-03 | 安全 | 跨阶段 | 8 |
| R-NFR-04 | 可扩展性 | 跨阶段 | 8 |

## 1. 总体描述

### 1.1 FST背景

FST（Full-Spectrum Transponder，全光谱转发器）是面向AI基础设施快速开通的新一代集成架构：客户侧采用灰光接口连接路由器/交换机，线路侧以单一相干线路接口"整纤点亮"（light the entire fiber at once），将传统逐波长的运维操作收敛为单一受管实体，最大限度降低对DWDM专业能力的依赖，支撑数十乃至数百根光纤的同时部署。由于摆脱了可插拔模块的紧功耗/热约束，FST可采用更高性能的相干设计。业界预期将出现多种FST形态并存，本规格假设的平台形态为：机架式机框 + 全光谱线卡 + ELSFP mini可插拔转发器（介质转换器）。

### 1.2 SONiC-OTN架构映射

SONiC-OTN是SONiC社区的光传输扩展（GitHub: `sonic-otn/SONiC-OTN`），在FST设备上的组件映射如下：

| SONiC组件 | 职责 |
|-----------|------|
| OTSS容器（linecardmgrd / configsyncd / orchagent / cmd_tool） | 光层对象编排、配置同步、预配置、FlexCounter配置、运维命令工具（对应SWSS角色） |
| Syncd-OT容器（CRUD handler / FlexCounter+PM / 通知处理 / 重初始化） | 调用厂商OTAI库操作硬件、状态与PM同步、告警/OCM/OTDR/OLP事件处理、重启恢复 |
| OTAI（Optical Transport Abstraction Interface） | 光传输抽象接口，类比SAI之于交换芯片；由厂商库（sonic-ot-vendorX.bin）实现 |
| Redis数据库 | CONFIG_DB / APP_DB / ASIC_DB / STATE_DB / COUNTER_DB / FLEXCOUNTER_DB / HISTORY_DB |
| PMON容器 | 线卡/模块在位与上下电管理（写入state_db） |
| 北向容器 | CLI / NETCONF / RESTCONF / gNMI / SNMP / telemetry |

多线卡 = 多ASIC：每块线卡对应一组独立的OTSS与Syncd-OT容器实例，数据按线卡隔离。

### 1.3 术语与缩写

| 缩写 | 全称 / 说明 |
|------|-------------|
| FST | Full-Spectrum Transponder，全光谱转发器 |
| OTAI | Optical Transport Abstraction Interface，光传输抽象接口 |
| OTSS | Optical Transport State Service，光传输状态服务 |
| ELSFP | 线卡侧mini可插拔转发器封装形式（介质转换器） |
| OA / OSC / OLP / VOA | 光放大器 / 光监控信道 / 光线路保护 / 可调光衰减器 |
| OTDR / OCM | 光时域反射仪 / 光信道监测（频谱分析） |
| PM | Performance Monitoring，性能监测 |
| DDM | Digital Diagnostic Monitoring，光模块数字诊断 |
| RMON | 远端监测计数器（可清零的包/性能计数） |
| LOS | Loss of Signal，信号丢失 |
| warm reboot | 温重启（控制面不断电、快速恢复） |
| ONIE | Open Network Install Environment，开放网络安装环境 |


## 2. 硬件与平台适配

本节R-BU-01~05为P0基础启动需求，R-HW-01/02同属P0范围，R-HW-03为P1。

### R-BU-01 容器编排与自愈【P0】

**需求描述**：SONiC-OTN以容器为交付单元，"跑起来"的基本要求是容器按依赖关系正确拉起并在故障时自愈，无需人工干预即可维持稳态。

【输入】systemd服务单元与容器编排配置；容器间依赖关系（如syncd-ot依赖redis、otss依赖syncd-ot）

【处理】系统引导后按依赖顺序拉起基础容器（pmon、mgmt-framework、snmp、telemetry等）与每线卡OTSS/Syncd-OT实例；配置restart policy，异常退出自动重启并按需重新初始化（衔接R-MGMT-03的HardReinit）；提供容器状态与健康查询

【输出】全部容器running；单容器故障后自动恢复；容器状态可经CLI查询（show docker等）

### R-BU-02 虚拟OTAI运行模式【P0】

**需求描述**：真实OTAI硬件适配后置的前提下，以虚拟OTAI库（社区sonic-ot-vs或自研stub）使控制面全流程可运行：接口契约先行、硬件实现后补——这是"无厂商OTAI也能跑起来"的关键解耦点。

【输入】虚拟/stub OTAI库（实现OTAI规范最小集：初始化/CRUD/能力查询/通知回调）；虚拟线卡数量与类型配置

【处理】syncd-ot加载虚拟OTAI库，`otai_api_initialize`成功、能力查询返回模拟能力集；orchagent按FSM创建虚拟线卡与OTAI对象，走通配置下发/状态同步/模拟通知的完整链路

【输出】无厂商库条件下控制面全功能运行：虚拟线卡与对象可经CLI查询、配置流程可演练、CI可回归

### R-BU-03 机框级平台监控【P0】

**需求描述**：整机可运维的前提是机框级（非光层）监控：电源、风扇、温度传感器与系统LED。此部分属PMON平台适配，与OTAI光层适配解耦，须在P0完成——否则设备上线后无法判断自身健康状态。

【输入】FST机框硬件描述（电源/风扇/传感器清单与位置）；平台驱动接口

【处理】PMON平台模块识别机框部件，周期采集在位与状态数据写入state_db；超阈值产生平台告警（温度/风扇/电源）；控制系统LED指示

【输出】机框部件状态北向可查询（show platform）；平台级告警上报；LED正确指示系统状态

### R-BU-04 最小管理通道【P0】

**需求描述**：P0验收的最小北向集合为SSH+CLI：能登录设备、执行基本查询命令。完整北向（R-NBI-01）后置P3，telemetry等容器随镜像拉起不阻断即可。

【输入】管理口网络配置（IP/DHCP）；本地用户与本地认证配置

【处理】mgmt-framework提供SSH服务与CLI框架；实现最小命令集：show version、show docker、show platform、show linecard（虚拟）、config save等

【输出】SSH可登录；最小命令集执行正确；配置可保存与恢复

### R-BU-05 日志与可观测性【P0】

**需求描述**：P0阶段的排障完全依赖日志与诊断信息。日志持久化、级别可调、一键收集是后续所有阶段问题定位的基础能力。

【输入】各容器日志配置（级别/落盘/轮转策略）；诊断收集请求

【处理】容器日志统一落盘并按策略轮转；loglevel运行时可调（含OTAI库`otai_log_set`）；techsupport一键打包（日志/DB dump/版本/容器状态）；coredump启用并留存

【输出】日志持久可查；loglevel在线可调；techsupport包可离线分析

### R-HW-01 平台规格与多线卡（多ASIC）架构【P0】

**需求描述**：FST设备为多槽位机架平台，不同槽位可插入不同类型的全光谱线卡。SONiC-OTN沿用SONiC的多ASIC架构思想，将每块线卡视作一个独立"ASIC"域，配套独立的OTSS/Syncd-OT容器实例与隔离的数据库命名空间，使单线卡故障不波及整机，并支持按线卡独立重启与升级。设备级资源（槽位、端口、模块）须统一编目，供上层编排系统自动发现与能力协商。

【输入】FST设备硬件清单（线卡槽位数、每线卡ELSFP槽数、相干线路口数与波段C/L、CPU/内存/存储规格）；设备描述文件（device descriptor）

【处理】按"一线卡=一ASIC"模型部署：每槽位运行独立的OTSS/Syncd-OT容器实例，Redis数据库按线卡实例隔离命名；PMON管理线卡上下电状态（state_db `power-admin-state`）；设备级资源统一编目并注册能力描述

【输出】按线卡隔离的容器实例与数据；可供北向查询的设备资源清单与能力描述

### R-HW-02 线卡与ELSFP介质转换器热插拔【P1】

**需求描述**：FST平台中线卡与ELSFP介质转换器均为可插拔部件，大规模部署与维护场景要求支持带电插拔。插入时系统须自动识别并按预配置完成初始化；拔出时须干净地清理该组件的状态与性能数据、停止采样，保证数据库无脏数据残留，且不影响其他在位组件的运行。

【输入】线卡/ELSFP模块在位状态变化事件（PMON检测并写入state_db）

【处理】插入：linecardmgrd待`POWER_ENABLED`后将config_db线卡配置同步至app_db，orchagent按FSM顺序创建线卡及内部OTAI对象并下发预配置；拔出：停用该组件及其子组件的FlexCounter采样，清空其状态与PM数据，仅保留通信失败类告警

【输出】插拔后各数据库无脏数据残留；热插拔事件与处理结果北向上报；插卡后预配置自动生效

## 3. OTAI抽象接口

### R-OTAI-01 OTAI对象模型与CRUD API【P2】

**需求描述**：OTAI是SONiC-OTN的核心抽象层，类比SAI之于交换芯片，将光传输硬件能力抽象为统一的对象模型与API。厂商通过实现OTAI库接入框架，Syncd-OT经OTAI操作硬件并将对象视图持久化到ASIC_DB，实现配置面与硬件解耦、支持多厂商互换。对象模型须覆盖FST设备全部光层组件，并预留厂商扩展属性空间。

【输入】厂商OTAI库（实现OTAI规范头文件）；OTSS经otai_redis发起的CRUD请求（createOtaiObject / setOtaiObjectAttrs / getOtaiObjectAttrs / removeOtaiObject）

【处理】对象模型覆盖：Linecard、Transceiver/介质转换器、OA、OSC、OLP、VOA、OTDR、OCM及全光谱线路接口；Syncd-OT接收请求→调用厂商OTAI库操作硬件→对象与属性持久化至ASIC_DB→应答OTSS

【输出】硬件实际生效的配置；ASIC_DB中的OTAI对象视图；每笔请求的执行结果（成功/失败及原因）

### R-OTAI-02 通知与能力查询API【P2】

**需求描述**：光传输设备的事件类型（告警、频谱扫描、OTDR、保护倒换）与厂商能力差异较大。OTAI在CRUD之外定义通知回调与能力查询机制：通知机制保证硬件事件实时上报框架；能力查询（属性能力/枚举取值/对象可用性）使框架在启动阶段即可探测厂商库实际支持的对象、属性与取值范围，实现能力协商与差异化适配，避免硬编码假设。

【输入】厂商OTAI库回调注册：告警产生/清除、OCM频谱扫描结果、OTDR扫描结果、OLP倒换报告（aps_report_switch_info）、线卡状态变更；能力查询请求（属性能力/枚举取值/对象可用性）

【处理】Syncd-OT创建线卡对象时注册通知回调；告警产生写入state_db（CURALARM），清除后归档HISTORY_DB（HISALARM）；频谱/OTDR/倒换数据经redis通道上报；启动时经能力查询探测厂商库支持的对象与属性集

【输出】实时事件通知流；当前/历史告警记录；可编程能力清单（供编排层能力协商）

## 5. 配置与状态管理

### R-MGMT-01 预配置【P1】

**需求描述**：网络规划（Day-1）通常先于硬件到货与上架（Day-2）。预配置允许在线卡不在位时下发全部配置并持久保存、北向可查；硬件插入并就绪后，系统自动按序将预配置下发至硬件，实现"规划先行、即插即用"，这是FST大规模批量交付的关键能力。

【输入】Day-1阶段经北向下发的线卡与光层配置（硬件未在位）；sonic-cfggen生成的线卡默认配置

【处理】配置写入config_db后立即返回成功（不等待硬件）；configsyncd统计各OTAI对象类型数与实例数写入app_db；线卡插入并active后，orchagent设置`START_PRE_CONFIGURATION`→按序下发全部配置→确认全部对象创建配置完成后设置`STOP_PRE_CONFIGURATION`

【输出】无硬件时配置持久保存且北向可查询；插卡后配置自动生效，无需人工干预

### R-MGMT-02 同步配置操作【P1】

**需求描述**：北向配置需要硬件级的实时确认：上层应用据此持久化成功配置、回滚失败配置，避免"配置已保存但硬件未生效"的不一致状态。本需求通过operation-id（UUID）机制将配置请求与硬件执行结果关联，经redis通道实时回传执行结果，保证配置操作的可靠性与可审计性。

【输入】北向（CLI/RESTCONF/gNMI）配置请求及operation-id（UUID）；目标OTAI对象属性

【处理】配置写入config_db并携带operation-id；OTSS经OTAI下发硬件，通过redis通道以operation-id实时发布执行结果；上层据此持久化成功配置、回滚失败配置

【输出】每笔配置的硬件级实时确认（成功/失败/错误码）；失败时的回滚状态

### R-MGMT-03 重启恢复【P1】

**需求描述**：容器重启、线卡复位、整机温重启是传输设备的常见运维场景，任何一种重启都不应导致配置丢失或性能/告警历史断裂。系统须区分恢复路径：容器重启走HardReinit（从ASIC_DB重建对象），线卡重启走SoftReinit（经状态变更通知触发重建），整机warm reboot保持配置与历史数据连续，重启完成后状态与重启前一致。

【输入】重启事件：Syncd-OT/OTSS容器重启、线卡复位或重新上电、整机warm reboot

【处理】容器重启：HardReinit从ASIC_DB重建全部OTAI对象与FlexCounter；线卡重启：OTAI心跳检测+`LINECARD_STATE_CHANGE`通知，状态ready后SoftReinit重建并重配置；warm reboot期间保持配置与PM/告警历史数据不丢失

【输出】重启后配置与重启前一致（零丢失）；PM/告警历史连续；恢复过程产生的状态变更与告警如实上报

## 6. PM与告警

### R-PM-01 性能监测【P3】

**需求描述**：光传输运维高度依赖性能数据（光功率、误码率、FEC性能、温度等）。系统基于FlexCounter实现可配置采样（三组计数器：状态/模拟量/计数器，间隔可调），按15分钟与24小时两个标准窗口累积PM数据，区分当前值/当前PM/历史PM三级存储，并按ITU惯例标记数据有效性（complete/incomplete/invalid），供网管系统轮询与gNMI订阅。

【输入】FlexCounter配置（flexcounter.json：STAT_STATUS / STAT_GAUGE / STAT_COUNTER三组、采样间隔、各对象的OTAI统计属性ID）

【处理】Syncd-OT按配置周期采样对象状态/模拟量/计数器写入state_db；PM模块按15分钟与24小时窗口累积（均值类如光功率/衰减取平均，计数类累加）；窗口满时归档HISTORY_DB，并按采样情况标记validity（complete / incomplete / invalid）

【输出】三级数据：当前值（state_db）、当前PM（counter_db）、历史PM（history_db）；支持北向按对象/窗口查询及RMON清零

### R-ALM-01 告警管理【P3】

**需求描述**：光层故障往往引发大量衍生告警（一根纤中断→全部载波与客户端口同时告警），在AI规模部署下噪音会被成倍放大。系统除维护当前/历史告警外，还须按告警关联规则做根因收敛，向上呈现单一根因告警；告警须以标准格式（OpenConfig alarms模型）经gNMI/NETCONF notification与SNMP trap实时上报，支持自动运维消费。

【输入】OTAI告警通知（产生/清除，含告警ID、对象、时间戳、严重度）；厂商告警关联规则

【处理】产生：写入state_db CURALARM；清除：移出并归档HISALARM；按关联规则做根因收敛、抑制衍生告警（如线路LOS引发的多条客户端告警收敛为单一根因）；经gNMI/NETCONF notification、SNMP trap实时上报

【输出】当前告警列表、历史告警记录、根因分析结果；符合OpenConfig alarms模型的北向告警流

## 7. 北向接口

### R-NBI-01 OpenConfig北向接口【P3】

**需求描述**：FST设备面向云与AI运营商网络，须以OpenConfig标准模型对外暴露全部能力，支持gNMI/NETCONF/RESTCONF多种协议并自动生成与模型一致的CLI，便于纳入现有自动化运维体系、避免厂商私有接口锁定。模型须覆盖FST特有概念：整纤线路接口、载波、客户端口-载波映射、频谱资源。

【输入】北向协议请求：gNMI（Get/Set/Subscribe）、NETCONF/RESTCONF、CLI；YANG模型范围（openconfig-platform、openconfig-transport-common、openconfig-terminal-device、openconfig-alarms等）

【处理】北向请求转换为Redis/OTSS操作；YANG覆盖设备、线卡、光模块、端口、光层（放大器/衰减/频谱）、终端设备（客户端口-载波映射）与告警；CLI由YANG自动生成（openconfig-cli-autogen），与模型保持一致

【输出】标准化配置/状态/遥测数据模型；gNMI订阅的实时遥测流（PM、告警、频谱数据）

> 工作量评估（2026-10-01，详见第10章）：完整规格 15–16 人月（含 20% 风险余量 18–19 人月）；MVP 6.5–7 人月。

## 8. 非功能需求

### R-NFR-01 可靠性【跨阶段】

**需求描述**：传输设备承载大量客户业务，任何重启或异常都不应导致配置丢失或管理面长时间不可用。须明确重启恢复时间目标、配置零丢失、warm reboot期间管理面不中断，以及断电后配置与历史数据的可恢复性。

| 指标项 | 目标值（可协商） | 验证方法 |
|--------|------------------|----------|
| 容器/线卡重启恢复时间 | ≤5分钟 | 重启注入测试 |
| 重启配置丢失数 | 0条 | 前后配置diff比对 |
| warm reboot管理面不中断 | 支持 | 温重启过程管理通道连续性测试 |
| 断电后配置与历史数据恢复 | 支持 | 掉电测试后数据校验 |

### R-NFR-02 性能与规模【跨阶段】

**需求描述**：面向AI基础设施的批量部署场景，配置时延与整纤开通时长直接决定交付速度；规模指标界定系统对线卡数、每纤载波数、ELSFP槽数的支撑上限。载波密度参考业界相干设计趋势（C波段300/400GHz间隔下12–16载波对可占满整波段）。

| 指标项 | 目标值（可协商） | 验证方法 |
|--------|------------------|----------|
| 单条同步配置（含硬件确认）时延 | ≤1s | 配置打点统计 |
| 整纤N载波一键开通时长 | ≤10min | 开通流程计时 |
| 线卡数 / 每纤载波数 / ELSFP槽数 | 按设备规格（载波参考12–16对/纤） | 规模压力测试 |
| 15min PM窗口边界误差 | ≤1s | PM时间戳比对 |

### R-NFR-03 安全【跨阶段】

**需求描述**：设备接入运营网络，须满足基本安全基线：管理通道加密、AAA认证、软件组件签名校验（防止被篡改的镜像或OTAI库加载）、最小化开放端口与服务，降低攻击面。

| 指标项 | 目标值 | 验证方法 |
|--------|--------|----------|
| 管理通道加密（SSH/TLS） | 支持 | 协议抓包验证 |
| AAA认证 | 支持 | 认证流程测试 |
| 镜像与OTAI库签名校验 | 支持 | 篡改镜像加载测试（应拒绝） |
| 最小化端口与服务 | 按基线清单 | 端口扫描比对 |

### R-NFR-04 可扩展性【跨阶段】

**需求描述**：SONiC-OTN的开放价值在于多厂商互换与快速接入新硬件。要求厂商OTAI库可替换加载、新增线卡类型仅需配置文件与OTAI库适配而框架代码零改动，并预留向包光一体（packet-optical，参考Cassini形态）设备的演进空间。

| 指标项 | 目标值 | 验证方法 |
|--------|--------|----------|
| 多厂商OTAI库替换（vendorA↔vendorB） | 支持，框架零改动 | 换库重启测试 |
| 新线卡类型接入 | 仅配置文件+OTAI库适配 | 新类型仿真接入测试 |
| 包光一体扩展预留 | 架构不阻断 | 设计评审 |

## 9. 参考资料

1. Ciena Insights Blog, *Beyond pluggables: The diverging paths of coherent optics*（2026-05），FST定义与驱动因素：https://www.ciena.com/insights/blog/2026/beyond-pluggables-the-diverging-paths-of-coherent-optics
2. `sonic-otn/SONiC-OTN` 仓库（Charter、OTAI规范、交付物）：https://github.com/sonic-otn/SONiC-OTN
3. OTSS HLD（documentation/otn_otss_hld.md）：linecardmgrd/configsyncd/orchagent设计、预配置、同步配置、FlexCounter配置
4. Syncd-OT HLD（documentation/otn_sycd_hld.md）：CRUD handler、PM累积与有效性、通知处理、HardReinit/SoftReinit
5. OTAI v0.0.1规范（documentation/OTAI-v0.0.1.md）与Redis schema（documentation/otn_redis_schema.md）
6. 告警关联设计（documentation/sonic_ot_alarm_correlation.pdf）
