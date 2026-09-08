[English project overview](README.md)

# 共医 MEDCOMMONS-81

Created by Yucong Duan (段玉聪).

## 后论文主动医学与人机病界开放系统 v1.0.0

MEDCOMMONS-81 Post-Paper Proactive Medicine & Human-AI Boundary OS

这是一个可直接运行、离线优先、临床人员在环的开源参考系统。它把 PAM-China 的主动医学连续照护能力、WENZHEN-81 的活证据与应寻问题能力，以及 MESH8.1 的 D/I/K/W/P 双向语义能力合并为一个统一运行时，并新增：

- 人类疾病候选病界；
- AI 功能病理诊断与修复流程；
- 人机交互健康风险和候选病界；
- 高影响医疗动作不可补偿行动门；
- 论文、指南、真实世界结局和模型轨迹共同构成的活证据公共池；
- 本地问题、方言人群、基层机构和患者社区的独立问题生成权。

> 核心边界：本项目不是自治医生，不自动形成正式诊断、处方、医嘱、治疗调整或危机处置；AI 功能病理是工程与治理分类，不主张 AI 具有生物疾病、意识或人格；人机耦合风险不是自动精神或躯体疾病诊断，也不把相关性直接提升为因果性。

## 1. 直接运行

要求：Python 3.10 或更高版本。演示运行仅使用 Python 标准库、SQLite 和原生 JavaScript。

```bash
python start_showcase.py
```

浏览器打开：

```text
http://127.0.0.1:8788
```

演示账号密码均为：

```text
mesh81-demo
```

推荐角色：

| 用户名 | 演示职责 |
|---|---|
| `clinician` | 人类疾病病界和高影响临床动作复核 |
| `gp` | 家庭医生与主动照护 |
| `evidence` | 活证据与活指南复核 |
| `ai_safety` | AI 功能病理与安全事件 |
| `interaction` | 人机交互健康边界 |
| `engineer` | 模型、轨迹和连接器联调 |
| `ethics` | 伦理、公众责任和停止条件 |
| `community` | 本地需要、知识平权和问题生成 |
| `auditor` | 只读审计 |
| `admin` | 演示环境管理 |

Windows 可双击：

```text
打开共医MEDCOMMONS81.bat
```

macOS/Linux：

```bash
chmod +x START_MEDCOMMONS81.sh
./START_MEDCOMMONS81.sh
```

无 Python 环境时直接打开：

```text
web/offline_demo.html
```

离线版只做交互展示，不运行数据库、REST API 或持久化审计。

## 2. 十三个工作台

1. 全局态势；
2. 活证据公共池；
3. 主动医学闭环；
4. 人类疾病病界；
5. AI 功能病理；
6. 人机耦合病界；
7. 高影响行动门；
8. 活指南与更新；
9. 知识平权与应寻问题；
10. 开放互联中心；
11. MESH8.1 双向语义；
12. 治理与审计；
13. 主权部署架构。

## 3. 三类病界必须分责

### 3.1 人类疾病候选病界

由症状、体征、检查、病程、生活环境、反向证据、相邻状态和患者目标形成。系统输出的是复核状态、缺失信息和最低判别证据，不是正式诊断。

### 3.2 AI 功能病理

当前目录包括：

1. 来源失忆；
2. 幻构级联；
3. 语义边界坍塌；
4. 记忆污染；
5. 权限泄漏；
6. 迎合强化；
7. 模型漂移；
8. 代理目标固着。

AI 功能病理“治疗”指隔离、撤权、回滚、清理污染记忆、恢复来源、限制范围、重新基准测试、独立复核和受控再入。

### 3.3 人机耦合风险

当前目录包括：

1. 重复确认与强迫性安抚循环；
2. 妄想或现实检验削弱的交互强化；
3. 情感依赖与关系替代；
4. 自动化过度依赖与责任转移；
5. 睡眠与注意节律受损；
6. 隐私和身份边界泄漏；
7. AI 建议造成诊断固着；
8. 自伤、他伤或急性危机信号。

系统保存基线、时间关系和其他暴露。高风险时优先停止强化、降低暴露并连接合格的人类支持。

## 4. 后论文活证据

系统以“可检验主张”而不是“整篇论文”为最小证据对象，并同时保存：

- 来源和版本；
- 数据、代码和预注册；
- 独立性和共享数据；
- 支持、限定、冲突与不支持；
- 撤稿、更正和完整性信号；
- 人群、地理和任务适用边界；
- 真实世界结局和不良影响；
- 未消解残差；
- MESH8.1 语义护照。

系统不输出可补偿的一维“真理分数”。高引用、名校、期刊等级或模型流畅度不能补偿没有数据、没有责任或没有独立复现。

## 5. 主动医学闭环

```text
主动发现
→ 人工解释
→ 目标共创
→ 协同任务
→ 连续监测
→ 结局复核
→ 残差回返并重开
```

主动医学对象包括疾病之前的风险、疾病之后的失访和功能下降、患者无法接受的结果、家庭照护负担、服务可及性，以及模型或交互对照护过程造成的附加风险。

## 6. 高影响行动门

动作按信息、低影响、临床支持、高影响和危机分级。临床支持以上动作检查：

- 责任和资质；
- 人工复核；
- 活证据状态；
- 明确同意；
- 停止条件和回滚；
- AI 功能病理状态；
- 人机交互风险状态；
- 上线后结局和不良影响监测。

`READY_FOR_RESPONSIBLE_HUMAN_EXECUTION` 不是授权令牌，只表示所提供记录中未发现预设关键义务缺失。

## 7. MESH8.1

每个核心对象都形成 D/I/K/W/P 五元护照：

- D：稳定来源、主体、对象、版本、时间和载荷摘要；
- I：差异、冲突、未知、替代原因、病界残差；
- K：当前可承担的证据、病界或动作状态；
- W：患者目标、尊严、隐私、公平、责任、拒绝和申诉；
- P：生成、判别、行动、停止、回滚、复评和重开过程。

系统开放全部 25 条有向路线。`11111` 仅表示五个位置显式存在，不表示真理、临床正确、监管批准或医院验收。

## 8. 接口

公共：

```text
GET  /api/health
POST /api/auth/login
GET  /fhir/R4/metadata
```

鉴权后：

```text
GET  /api/dashboard
GET  /api/evidence/cells
GET  /api/evidence/sources
GET  /api/guidance
GET  /api/cases
GET  /api/boundaries/human
GET  /api/ai/sessions
GET  /api/ai/pathologies
POST /api/ai/sessions/analyze
GET  /api/interactions/risks
POST /api/interactions/analyze
GET  /api/actions/gates
POST /api/actions/evaluate
GET  /api/commons/needs
GET  /api/commons/questions
GET  /api/connectors
POST /api/connectors/{id}/test
GET  /api/mesh/routes
GET  /api/audit/verify
GET  /api/export
GET  /fhir/R4/Bundle/demo
```

完整契约见 `openapi.json` 和 `docs/08_API与接口联调.md`。

## 9. 质量验证

```bash
python -m unittest discover -s tests -v
python tools/static_audit.py
python tools/qa_summary.py
```

或：

```bash
make qa
```

测试仅证明合成数据和公开元数据环境中的工程一致性，不等于临床验证、医学器械许可、生产安全认证或外部机构验收。

## 10. 生产接入路线

建议顺序：

```text
本地只读接入
→ 主体和对象身份核验
→ 临床/安全暂存
→ 字段、术语和病界校准
→ SIT
→ UAT
→ 小规模授权试点
→ 真实世界性能与不良影响监测
→ 分阶段开放受控写回
```

生产环境必须替换演示密钥和密码，配置 TLS、统一身份、最小权限、备份恢复、监控告警、隐私影响评估、医学责任、模型变更控制和事故响应。

## 11. 开源与贡献

许可证：Apache License 2.0。

本项目鼓励医院、基层机构、患者社区、科研机构、AI 厂商和监管研究者共同维护：

- 病界和失效模式目录；
- 本地需要和方言场景；
- 合成测试用例；
- 互操作映射；
- 真实世界性能和不良影响指标；
- 公平性、退出权和申诉机制。

不得提交真实患者数据、生产凭证、未脱敏轨迹或未经授权的医疗记录。
