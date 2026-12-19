# dsh-observer — 工作观察与监督

Observer 负责观察彼岸主体的工作过程，并对工作推进情况、执行反馈和监督要求进行管理。

主要职责：

- 主体工作过程观察
- 任务推进与停滞识别
- 执行反馈和纠偏
- 孵化前的方案确认门
- 监督事件及历史记录
- 相关经验的提炼触发与监督回执

Observer 负责监督与判断支持，不代替执行主体，也不因观察身份自动获得实际操作权限。

## 安装

四个包都发布在 `@corvus-dsh/*` 作用域下，当前通道是 **beta**。npm 上的裸名 `dsh-memory` / `dsh-observer` 已被第三方注册，请始终使用带作用域的名字。

```bash
# 路线 A：npm registry（已发布产物，可复现具体版本）
dsh plugin add @corvus-dsh/dsh-observer@beta

# 同一生态的另外三个包
dsh plugin add @corvus-dsh/dsh-paradise@beta
dsh plugin add @corvus-dsh/dsh-memory@beta
dsh plugin add @corvus-dsh/dsh-graft-slice@beta
```

也可以直接从 GitHub 安装仓库当前状态：

```bash
dsh plugin add github:corvus-dsh/dsh-observer
```

`dsh-paradise` 是内核，其余三个依赖它提供的协议：先装内核，再装业务插件。

装完确认：

```bash
dsh plugin list
```

四行都应为 `active`。某个插件为 `null` 或显示异常时，先看宿主日志里该包的启动错误，最常见的原因是 Node 版本过低。

卸载：

```bash
dsh plugin remove dsh-observer
dsh plugin remove dsh-graft-slice
dsh plugin remove dsh-memory
dsh plugin remove dsh-paradise
```

要求：

| 项 | 版本 |
|---|---|
| Node | ≥ 22.5.0（`node:sqlite` 需要） |
| DSH | ≥ 0.2.1-rc.5 |
| 外部依赖 | 零。全部只用 Node 内置模块 |

## 工具

| 工具 | 作用 |
|---|---|
| `observer_spawn_main` | 孵化入口：把已确认的方案以冷 tape 注入新主脑，本会话成为副脑 |
| `observer_create` | 反向：主脑召唤一个跟随它的副脑（live 路径 + 关闭骨架） |
| `observer_bind` | 为已存在的会话补写跟随指针（手工 / 历史场景） |
| `observer_status` | 只读绑定表与监理状态；`ackFocus: true` 消费一次性焦点请求 |
| `observer_consult` | 开一个不绑定任何会话的「前置需求磋商」副脑 |
| `observer-spawn`（命令） | 由宿主创建副脑：`/observer-spawn <mainSessionId>` |

## 工作方式

- **观察**：只读监听主脑事件流。连续 3 次同一工具失败，或连续 5 轮 TODO 清单没有移动，才会触发一次判断。
- **纠偏**：通过宿主自己的通道 `sessionController.prompt(..., { mode: 'steer' })` 投递，不直接写主脑日志；被拒绝时退化为下一回合开头的队列消息。
- **限流**：冷却时间、日志距离和每个主脑的次数上限同时生效，避免把监督变成噪音。
- **提炼**：清单完成、长时间空闲或主脑被切片时，在后台触发 `memory_harvest`，并在回执里说明实际扫描了哪些已退休会话。
- **确认门**：调用 `observer_spawn_main` 前必须先通过 `ask_user_question` 展示计划并取得明确同意，工具要求 `userConfirmed: true`；门读的是本会话日志里的真实答复，工具结果里出现的「确认」不算答复。

## 配置

```yaml
- id: dsh-observer
  name: dsh-observer
  config:
    bindingsPath: "<profile-data>/dsh-observer/observer-bindings.json"
```

`bindingsPath` 建议显式给出：桌面宿主不把 `DSH_PROFILE_DIR` 传给 Electron 主进程时会回落到默认路径。绑定表的读写只有一处实现，所有文件系统访问都收窄在可注入的 IO 边界内。

## 技术文档索引

- [ARCHITECTURE-INVARIANTS.md](ARCHITECTURE-INVARIANTS.md)：不可退让的架构不变量。
- [MODULE-REGISTRY.md](MODULE-REGISTRY.md)：模块登记表。
- [docs/observer-baseline-report.md](docs/observer-baseline-report.md)：观察者基线报告。
- [docs/observer-inversion-plan.md](docs/observer-inversion-plan.md)：依赖倒置计划。
- [docs/CI-JOB-判据.md](docs/CI-JOB-判据.md)：CI 作业判据。
- [docs/gate-wiring.md](docs/gate-wiring.md)：门禁接线。
- [docs/history/](docs/history/)：已归档的阶段性研发报告（不再维护，仅作历史参考）。

## 项目状态与限制

- 默认分支版本以 `package.json` / `manifest.json` 为准。
- 写路径依赖 `dsh-paradise`：孵化、点火、回滚都走彼岸层的会话适配器。缺层时拒绝孵化并给出具名原因，不会退化为直接写 live 会话。
- 本插件没有插件自有 Remote，也拿不到 UI 按钮：入口是模型工具与宿主命令，而不是客户端界面。
- 观察者不执行任务，也不代替主脑做决定；它只读、判断、投递一条有界提示。
- 绑定表以文件为持久化，配对关系跨重启恢复；一个会话只属于一个配对。
- 沙箱和权限声明不是安全边界，真正的能力来自注入的宿主服务。

## 开发

```bash
node scripts/build.mjs
node scripts/preflight.mjs
node --test test/*.test.mjs
```

`index.js` 是构建产物；改动能力时请同步更新本文档与相关技术文档。

## 许可

MIT
