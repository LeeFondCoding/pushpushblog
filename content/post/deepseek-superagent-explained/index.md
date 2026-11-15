---
title: "DeepSeek SuperAgent 到底解决什么？先看四种让 AI 干活的方式"
date: 2026-11-15T23:27:42+08:00
draft: false
description: "从人工组织、子 Agent 委派、固定工作流和常驻协调四种方式，理解 SuperAgent 为什么需要工单、授权、订阅和恢复机制。"
slug: deepseek-superagent-explained
image: "imgs/cover-rethink-v3.webp"
categories:
  - 技术笔记
tags:
  - DeepSeek
  - Agent
  - 软件架构
toc: true
---

假设你已经让 AI 修好了一个 bug。接下来，自动测试失败了，同事又补了一条要求，另一个任务也在等回复。谁来判断这些消息分别属于哪件事，谁该继续做，什么时候需要你拍板？

如果答案始终是“我自己看着办”，AI 帮你完成了部分执行工作，你仍然要负责组织和跟进。DeepSeek 的 SuperAgent 原型，研究的就是怎样把这些工作交给系统持续处理。

理解它，可以先比较几种组织 AI 工作的方式，再跟着一次假设的修复看完整流程。本文依据截至 2026 年 11 月 13 日的[官方公开原型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/README.md)，没有部署实测。官方明确说明：这是研究原型，并非正式产品，也没有实现设计长文里的全部设想。文中图片为解释机制而绘制，鲸鱼形象参考 [DeepSeek 官方标识](https://github.com/deepseek-ai)。

## 同样让 AI 干活，有哪几种组织方式？

先把问题分开：一件工作怎样完成，以及很多件工作怎样持续跟进。针对后一个问题，可以按“谁决定下一步、谁记住进度”归纳出四类做法。

| 做法 | 谁组织和跟进 | 适合什么情况 | 主要代价 |
| --- | --- | --- | --- |
| 人工组织会话 | 人分配任务、转交消息、验收结果 | 任务少，彼此关系简单 | 要自己记住各处进度 |
| 主 Agent 委派子任务 | 主 Agent 拆解工作，子 Agent 执行，再汇总 | 一个目标能拆成可独立检查的部分 | 分工、汇总和上下文交接也需要设计 |
| 固定工作流编排 | 程序按预先定义的步骤、分支和检查推进 | 流程稳定，输入输出较明确 | 情况变化时要维护流程 |
| 常驻协调与独立执行 | 系统持续接收事件，协调者路由，执行者处理任务 | 多项工作长期交错，有不断到来的反馈 | 要维护授权、状态、恢复与运行环境 |

![人工组织、子任务委派、固定工作流、常驻协调四种方式的比较](imgs/07-comparison-work-organization.webp)

*图 1：四种方式的区别，在于谁持续组织工作；它们可以组合使用。*

第一种很容易开始：开一个会话做完一件事，或者开多个会话分别处理。把操作经验写成 Skill，也能减少重复交代。但 Skill 主要提供“这类工作怎么做”的知识；它本身不负责监听新消息、保存工单和跟踪后续。

第二种是由主 Agent 组织执行者。它可以把一个较大的目标拆开，比如修改导出功能时，让一个子 Agent 看实现，另一个检查测试，再汇总结果；也可以把不同的外部任务交给不同的子 Agent。如果主 Agent 持续负责接入与协调，任务状态也独立保存，就已经接近第四种方式。“主 Agent＋subagent”描述的是角色关系，不能仅凭这些名字判断系统是否具备持续协调能力。

第三种适合步骤相对明确的工作。例如：代码变化后运行检查，检查失败就保存日志并通知负责人。工作流也可以包含模型判断和多个分支，只是主要路径由程序事先设计。Anthropic 的工程文章对[预定义工作流与模型动态决策](https://www.anthropic.com/research/building-effective-agents)作了这种模式上的区分。

第四种关注的是：消息来了要不要接、交给谁，已有任务的反馈怎样继续送达，进程中断后怎样接上。SuperAgent 的公开原型属于这一方向。[项目说明](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/README.md)

这些分类是本文为了比较而做的归纳，不是产品排名。能用简单会话或稳定工作流解决的问题，没有必要仅为“更自主”引入整套常驻系统。

## 和“主 Agent 编排 subagent”有什么差别？

如果你的主 Agent 接收外部请求，把不同任务分给不同 subagent，自己专职路由和协调，那么核心分工已经与 SuperAgent 很接近。两者可以属于同一种架构模式，不能简单地把它们当成两代技术。

进一步需要核对的是这些机制，而不是执行者叫 Worker 还是 subagent：

| 要核对的机制 | 具体看什么 | DeepSeek 公开原型的做法 |
| --- | --- | --- |
| 主会话是否持续处理调度 | 分派以后，是否会因等待某个执行者而卡住新请求 | 主会话不长期等待工作完成，新请求与报告通过事件送达 |
| 后续消息如何找到负责人 | 每条反馈都重新问主 Agent，还是有确定的任务关联 | 相关讨论可被订阅，部分跟进消息直接进入对应工单的 Worker |
| 任务是否独立于会话 | 执行者结束或更换后，任务身份、范围和进度是否还在 | 用独立工单记录工作，执行会话通过分派关系承接任务 |
| 中断后如何续接 | 能否找回待办，并核对外部已经完成的操作 | 保存运行状态与宿主待办，恢复时检查工作目录、Git 历史和 PR |
| 谁能发起或扩大工作 | 由模型自行判断权限，还是有程序检查的规则 | 宿主检查准入和授权范围，外部消息不会自动增加权限 |

这些机制可以用在你自己的主 Agent＋subagent 系统里。DeepSeek 的价值在于给出一套相互配合的实现与约定，而不是证明只有它才能组织多个执行者。[领域模型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/001-domain.md) · [角色约定](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/004-prompts.md)

其中一个具体差别，是统一接入与逐条调用主 Agent 的区别。比如某个 Worker 已经负责一份 PR，测试失败的消息可以根据订阅关系直接送给它，不必让主 Agent 每次重新判断“这是谁的任务”。超出原范围的新要求，再交回路由流程。[订阅与跟进](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/002-authorization.md)

Worker 内部还可以继续使用 subagent，所以这几层也能组合。只做分派与汇总的系统，已经具备角色分工；再加上异步接入、消息续接、独立任务状态、恢复和授权检查，就会越来越接近这里讨论的持续工作系统。[执行说明](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/003-execution.md)

## SuperAgent 加在哪一层？

这里有三个容易混淆的名字。模型理解信息、生成判断和代码；**Harness** 是承载 Agent 的运行框架，提供会话和工具等能力；**SuperAgent** 是运行在 DeepSeek Harness 上的插件包，组织事件、授权和任务。[项目说明](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/README.md)

![SuperAgent、Harness、主会话、执行会话、模型与状态存储的职责关系](imgs/03-framework-system-architecture-v2.webp)

*图 2：两类会话都需要调用模型；插件与运行框架负责组织执行和保存状态。*

从左边开始读：GitHub、可选的飞书提供消息。系统判断消息的去向，创建或续接任务，再安排会话执行。会话向模型发送上下文，取得结果，通过工具推进工作。SQLite 是保存运行状态的数据库，不是模型额外长出的一份记忆。[实现架构](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/007-architecture.md)

这个原型一次面向一个 GitHub 仓库。

## 为什么协调者不亲自修 bug？

如果负责接收新请求的会话同时忙着读代码、排查测试，它处理下一条消息也会受到这些工作的影响。原型因此把会话分成两种角色：主会话负责路由与协调，Worker，也就是执行者，负责具体工作。

主会话收到候选请求、跟进通知或执行报告后再处理，没有事情就结束这一轮，不一直等待某个代码任务完成。Worker 则读取原始资料、判断任务范围、修改和验证。[角色分工](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/004-prompts.md)

![主会话向不同工单派发任务，各工单有自己的执行会话和工作目录，报告返回主会话](imgs/05-framework-main-workers.webp)

*图 3：协调任务之间的关系，与完成某项任务，是两种职责。*

图中的 A、B 是两张示例工单，不表示固定只有两个 Worker。每张工单有自己的执行会话和工作目录；部署时可以用 git worktree 为任务准备单独的代码工作区。目录只是工作组织方式，不等于安全沙箱。[执行流程](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/003-execution.md)

这种分工也有成本：多了会话、消息交接和运行状态，需要额外维护。它是否值得，取决于你是否真的需要持续处理多项交错的工作，不能只看能同时启动多少个 Agent。

## 跟着一条修复请求走一遍

假设项目托管在 GitHub。团队用 **Issue** 记录问题和讨论；**PR** 是提交代码修改、请团队审查的请求；**CI** 是代码变化后自动运行测试等检查的机制。PR 通过评审后被合并，修改才进入目标代码分支。

一位有权发起任务的成员，在“大文件导出超时”的 Issue 下留言：

> @agent 帮我复现大文件导出超时的问题。如果能确认原因，就提交修复 PR，先不要合并。

对系统来说，这条评论是一次输入事件，官方称为 Trigger；相关讨论组成 Thread。新工作需要经过评估，检查来源、发送者和策略，再决定是否接单。

接单后创建 Ticket，即内部工单，同时记录 Mandate，也就是这项工作的授权依据和范围。原请求中的“先不要合并”，也需要执行者遵守。[领域与授权规则](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/002-authorization.md)

![收到请求、核对授权、创建工单、执行修复、交付 PR 的初次接单流程](imgs/01-flowchart-task-lifecycle.webp)

*图 4：接收消息只是起点，获准的工作才进入执行。交付 PR 也不代表自动合并。*

随后，系统分配执行会话与工作目录。Worker 尝试复现、查找原因、修改并运行检查。这个例子只是说明流程：如果未能复现，它应报告尝试和缺少的信息，再按任务规则结束或等待补充；不能为了交出 PR 而假定问题已经确认。

## 如果没人明确提要求，它能自己接单吗？

可以配置，但“看见一条消息”和“获准开工”之间仍有规则。

对于推断出来的任务，原型有三种模式：off 不将这类输入作为候选；observe 评估并记录原本会接下什么，但不实际接单；auto 则允许评估通过、匹配规则的候选进入执行。默认是 observe。

![明确请求与推断任务的授权路径，推断任务默认只观察不接单](imgs/04-flowchart-authorization.webp)

*图 5：主动接单模式控制推断出来的工作；符合授权规则的明确请求在三种模式下都可处理。*

因此，团队可以先看系统准备接哪些活，再决定是否放开自动接单。自动化的范围来自团队策略，而不是模型自己给自己授予权限。[授权规则](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/002-authorization.md)

这也约束后续讨论。如果有人在导出问题下面追加“顺便更换整个权限系统”，执行者应识别它超出了当前范围，交回系统重新路由。话出现在同一个讨论里，不代表授权范围随之扩大。

## 测试失败以后，为什么不用重新布置任务？

继续假设：Worker 已提交修复 PR，CI 随后报告测试失败，评审者也补了一条修改意见。

对于仍在进行的任务，相关 Issue、PR 的讨论可以被订阅。消息通过订阅关系进入对应任务，Worker 继续处理范围内的要求。已有任务的跟进与新任务的准入，是两条不同的路径；不必让每条评论重新走一次完整接单流程。[跟进与订阅](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/002-authorization.md)

![创建 PR 后，评审与 CI 经订阅送达 Worker，Worker 更新当前 PR 后再次评审与检查](imgs/06-flowchart-pr-feedback-v2.webp)

*图 6：反馈环更新的是当前 PR；修改后的代码重新进入评审和检查。*

回到这个假设案例：Worker 根据失败结果调整修复，再次验证，通过后报告结果可以审阅。因为请求明确说了先不要合并，这时应等待人的评审与后续操作。

对于跟随 PR 的工单，PR 关闭或合并等外部状态会参与结束判断，同时还要考虑是否有未处理的跟进。Worker 的 ready 报告表示结果可审阅，不等于工单立即结束。若人明确停止任务，自动反馈也不能把它重启。[交付与结束](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/003-execution.md)

这才把最初的修复请求走到了交接处：谁提出的要求、允许做到哪里、目前交付了什么、下一步由谁处理，都有对应的任务和状态。

## 中途重启，会不会从头再修一遍？

长期运行就会遇到中断。原型把事件、工单、决策等状态保存在 SQLite 中；同一事件 ID 重复到达时，也有去重处理。[事件接收代码](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/src/core/intake.ts)

宿主还会把启动执行任务、投递输入、转发报告和发送回复等操作记成持久化待办，状态事务提交后再执行。发送消息另有发送记录和重试机制。这些措施帮助它续接尚未完成的系统工作。[操作队列](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/007-architecture.md#effects)

![保存状态、重启核对实际工作进度、继续处理未完成步骤的恢复流程](imgs/02-framework-restart-recovery.webp)

*图 7：恢复先核对实际进度，再决定下一步。*

这些队列并不意味着 Worker 的每条命令、每次代码推送都自动获得“只执行一次”的保证。官方的重启约定仍要求执行者查看工作目录、Git 历史和 GitHub 状态。已经创建了 PR，就要先找到它，不能仅因为会话中断而再建一份。[重启约定](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/003-execution.md#restart)

## 哪些边界仍需要人和其他系统负责？

授权、代码合并和机器权限，不能只靠同一个“Agent 会遵守规则”来概括。

| 边界 | 公开原型的做法 | 使用时应分清什么 |
| --- | --- | --- |
| 谁能发起工作、范围是什么 | 策略、准入检查与授权记录 | 外部消息提供信息，不自动增加权限 |
| PR 能否自动合并 | 默认未配置合并 CLI 时由人合并；部分交付条件写在提示词中 | 宿主没有专门的合并决策逻辑，强制审批还需分支保护等措施 |
| Worker 能操作什么 | 以运行者的操作系统身份执行命令 | 独立目录和账户包装器不提供安全沙箱 |

官方部署文档建议，使用只包含 Agent 凭据的独立操作系统账户。它与 GitHub 的分支保护分别约束不同问题，不能互相替代。[部署权限](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/006-deployment.md) · [合并规则](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/003-execution.md#merging)

这里也保留研究原型的边界：不能从存在任务队列推出运行永不出错，也不能把更完整的设计设想当成公开版本已经提供的能力。本文没有真实团队的部署结果，不据此承诺提速或节省多少成本。

## 怎么判断自己需要哪一种？

可以回到开头那张方案表，先问眼下最费精力的是什么。

如果只需要偶尔完成一项任务，清楚的请求、一个会话和可复用的 Skill 就可能够用。如果一个目标可以拆成几项独立工作，可以考虑委派子 Agent。如果步骤稳定，就先把流程和检查写成程序。

当多项工作长期交错，新的讨论、测试结果和人工决定不断到来，你又不想持续搬运上下文时，才值得认真评估常驻协调系统。接着要算的，就是运行维护、会话与模型调用、权限管理和故障恢复的成本，而不只是能启动多少个 Worker。这是本文基于职责与复杂度的选择建议，不是性能实测排名。

我们前面做的[博客写作 Skill](https://pamiryuan.pages.dev/p/blog-publishing-agent-skill/)也可以放到这些不同方式里使用：它告诉执行者怎样研究、写作、配图和验收。SuperAgent 这类系统进一步处理的是任务何时开始、后续消息送给谁、工作怎样持续推进；官方原型支持团队添加这种按需读取的技能。[团队技能](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/004-prompts.md)

最后要验收的仍然是工作结果：修复是否有依据，测试是否充分，剩下的问题有没有说清楚，以及需要人接手时能否找到对应的讨论和产物。
