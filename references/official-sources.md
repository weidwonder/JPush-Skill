# JPush 官方文档索引（唯一事实来源）

本技能所有结论都应以极光官方文档为准。以下链接用于架构设计、编码实现、性能治理与故障排查。

## 1. 文档入口

- 文档中心：https://docs.jiguang.cn/
- JPush 总入口：https://docs.jiguang.cn/jpush

## 2. 架构与概念

| 主题 | 官方链接 | 用途 |
| --- | --- | --- |
| 产品架构 | https://docs.jiguang.cn/jpush/intro/product_archit | 理解端到端链路、服务组成与数据流 |
| 名词概念 | https://docs.jiguang.cn/jpush/intro/concept | 统一术语（Registration ID、Alias、Tag、Audience 等） |

## 3. 服务端推送 API

| 主题 | 官方链接 | 用途 |
| --- | --- | --- |
| REST API 概述 | https://docs.jiguang.cn/jpush/server/push/server_overview | 鉴权、频控、黑名单规则、请求头说明 |
| 创建推送 | https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push | 发送请求结构与参数（platform/audience/options 等） |
| 高级 API | https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push_advanced | cid 获取、推送校验、撤销、厂商配额、文件推送 |
| HTTP 状态码 | https://docs.jiguang.cn/jpush/server/push/http_status_code | 200/4xx/5xx 语义与处理方向 |
| 统计报表 | https://docs.jiguang.cn/jpush/server/push/rest_api_v3_report | 发送效果与投递结果查询 |

## 4. 客户端接入与调试

| 主题 | 官方链接 | 用途 |
| --- | --- | --- |
| Android 接入 | https://docs.jiguang.cn/jpush/client/Android/android_guide | SDK 接入与初始化要求 |
| Android 调试 | https://docs.jiguang.cn/jpush/client/Android/android_debug_guide | 注册、日志、到达问题排查 |
| Android 厂商通道 | https://docs.jiguang.cn/jpush/client/Android/android_3rd_guide | 厂商通道配置与接入要求 |
| Android 厂商 QPS | https://docs.jiguang.cn/jpush/client/Android/android_3rd_qps | 厂商通道限额与 QPS 约束 |
| iOS 接入 | https://docs.jiguang.cn/jpush/client/iOS/ios_guide_new | APNs 集成与 SDK 初始化 |
| iOS 调试 | https://docs.jiguang.cn/jpush/client/iOS/ios_debug_guide | 证书、环境、送达问题排查 |

## 5. 实践与 FAQ

| 主题 | 官方链接 | 用途 |
| --- | --- | --- |
| 推送策略实践 | https://docs.jiguang.cn/jpush/practice/push_strategy | 发送策略与运营治理 |
| 标签与别名实践 | https://docs.jiguang.cn/jpush/practice/tag_and_alias | 精细化人群推送策略 |
| 技术 FAQ | https://docs.jiguang.cn/jpush/faq/tech_faq | 常见错误码与场景化排障 |

## 6. 使用规范

- 任何配额、限流、业务码都可能变更，输出方案前要先对照当前官方页面。
- 涉及“广播限制、厂商额度、QPS、文件推送频率”等规则时，必须写明“以官方当前文档为准”。
- 若用户要求“最新规则”，优先回到上述官方链接重新核验后再给结论。
