# JPush Skill

基于极光推送（JPush）官方文档构建的 Codex Skill，目标是帮助开发者在实际项目中稳定、可扩展、高性能地使用 JPush。

## 能力范围

- 需求分析与方案评审
- 服务端推送架构设计（分层、解耦、幂等）
- Android/iOS 接入要点与环境一致性
- 稳定性治理（限流、重试、降级、止损）
- 性能优化（分片、批量、通道容量治理）
- 故障排查与复盘

## 目录结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── official-sources.md
    ├── architecture-playbook.md
    ├── reliability-playbook.md
    ├── performance-playbook.md
    └── troubleshooting-runbook.md
```

## 使用方式

在对话中显式调用：

```text
请使用 $jpush-stable-architecture，基于官方文档评审并优化我的 JPush 方案。
```

适用场景：

- 新项目接入 JPush
- 推送链路重构
- 活动高峰前容量评审
- 到达率下降、重复推送、429 限流等问题排障

## 官方文档来源

完整清单见：`references/official-sources.md`

核心入口：

- https://docs.jiguang.cn/
- https://docs.jiguang.cn/jpush

## 设计原则

- 以官方文档作为唯一事实来源
- 业务幂等键 + `cid` 双重防重
- 广播任务受控，默认不采用广播策略
- 所有限流与厂商配额参数配置化，禁止硬编码

## 安装到本地 Codex

将仓库放到本地技能目录下：

```bash
~/.codex/skills/jpush-stable-architecture
```

然后重启 Codex/会话，使新 skill 被识别。
