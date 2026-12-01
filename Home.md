# 阿吉屋 · AgRoom

AgRoom 是一款原生 macOS AI 工作台，将对话与工具执行、邮件、笔记与会议转写、知识记忆，以及 AI 生成的原生小应用放在同一个应用中。生活与工作空间的数据物理隔离，可接入自己的模型服务，界面支持七种语言。

本页是 GitHub 文档导航入口。长期维护的功能说明与工程契约统一保存在仓库的 [docs/wiki](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/Home.md)，随代码一起更新。

## 开始使用

1. 按 [README](https://github.com/oceanix-pr/AgRoom/blob/main/README.md) 配置签名并从源码运行。
2. 在“设置 → 模型服务”添加自己的端点、模型和 API Key。
3. 为生活或工作空间选择工作区，在“仅可查看”权限下完成首次文件阅读任务。
4. 在“帮助 → 首次使用指导”中查看实际任务示例。

## 功能概览

| 功能 | 使用方式 |
| --- | --- |
| 对话与工具 | 在当前工作区阅读资料、检索知识，并按权限策略执行文件、脚本和外部操作 |
| 模型参数 | 已知能力下自动使用模型可用的最大上下文与输出额度；上限未知时明确显示兼容额度，手动设置继续保留 |
| 笔记与会议 | 文字与图片采集、音视频导入、会议录制、转写回听、总结和同页待办；支持 Memozia／Memonta 资料导入 |
| 原生小应用 | 使用内置模板或让 AI 生成定义，在应用内预览和安装；支持表单、表格、图表、文档和画布等控件 |
| 邮件与知识 | 统一收件箱、检索、归档、知识检索与空间内记忆 |
| 持续任务 | 工具确认、多智体协作、目标执行、定时任务和后台任务恢复 |

上下文、回复和任务预算共同约束实际请求。“最大额度”是可用上限，并不表示每次都会消耗全部额度。API Key 保存在 macOS 钥匙串；有副作用的操作沿用原有确认策略。

## 文档目录

| 文档 | 内容 |
| --- | --- |
| [Wiki 首页](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/Home.md) | 完整目录、架构图与专项审查 |
| [AI Coding 指引](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/00-AI-Coding指引.md) | 事实源、开发约束与阅读路由 |
| [项目与架构](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/01-项目与架构.md) | 模块、空间隔离与后台执行 |
| [调度引擎](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/02-调度引擎.md) | 工具循环、预算、确认与恢复 |
| [工具系统](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/03-工具系统.md) | 工具协议、文件范围与安全边界 |
| [模型服务与消息协议](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/04-LLM提供商与消息协议.md) | 模型能力、最大默认额度、推理与流式适配 |
| [存储与知识库](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/05-数据模型存储与知识库.md) | 数据归属、备份与检索 |
| [技能系统](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/06-技能系统.md) | 技能包、脚本与渐进披露 |
| [UI 层](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/07-UI层.md) | 页面状态、聊天、浏览器与交互 |
| [构建与测试](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/08-构建运行与测试.md) | SwiftPM、XcodeGen、签名与验证 |
| [原生小应用](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/11-原生小应用设计.md) | 应用库、控件、编辑器、数据与审批 |
| [权限模式](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/12-权限模式.md) | 工作区范围与操作确认 |
| [多智体协作](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/13-多智体协作.md) | 团队任务、预算与受控写入 |
| [定时任务](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/14-定时任务设计.md) | 调度、历史与失败恢复 |
| [邮箱工作流](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/17-邮箱工作流.md) | 会话、搜索、导入导出与归档 |
| [笔记与 Memozia 迁移](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/18-笔记与Memonta迁移.md) | 录音、转写、总结、待办与旧资料导入 |
| [目标执行](https://github.com/oceanix-pr/AgRoom/blob/main/docs/wiki/19-目标执行.md) | 持续执行、逐项验收与暂停恢复 |

## 反馈与授权

普通问题请提交 [Issue](https://github.com/oceanix-pr/AgRoom/issues)。涉及跨空间访问、越权或凭据泄露时，按 [安全政策](https://github.com/oceanix-pr/AgRoom/blob/main/SECURITY.md) 私下报告。自有代码与文档采用 [MIT 许可证](https://github.com/oceanix-pr/AgRoom/blob/main/LICENSE)，第三方资源保留各自授权。
