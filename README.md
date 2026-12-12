# digital-assets · 方法论资产库

> 一个人的经验，如果只存在脑子里和离职的公司里，其实是很浪费的。
> 这个仓库是把它结构化之后，愿意公开的那部分。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/lizh-he/digital-assets/blob/main/LICENSE)

## 里面有什么

| 目录 | 内容 |
|---|---|
| [prompts/](prompts/) | 元提示词与 Agent 系统提示词——把「怎么把经验加工成资产」这件事流程化 |
| [cases/](cases/) | 8 个脱敏实战案例，每个都含难点、决策、结果、适用边界 |
| [materials/](materials/) | 脱敏与合规速查——把「不能暴露什么」写成规则 |
| [assets/](assets/) | 对外模板清单（正文待素材补齐） |
| [docs/](docs/) | 设计说明与关键决策记录 |

## 核心约束

这套资产有一条铁律：**能力声明必须挂证据锚点，挂不上就降级，绝不编。**

具体到加工流程上：

1. 私有层是唯一事实来源，公开层只是它的投影
2. 公开不可撤回——发布前必须过一遍敏感信息扫描
3. 通用技术常识要明确标注「这不是我的实战经验」
4. 同一事实只在一个地方说清楚，不重复堆砌

## 为什么公开这些

方法论本身不敏感，真正敏感的是「谁在什么场景下做了什么」。
把边界留在这条线上，别人拿到的仍然是一份能直接用的东西。

## 案例索引

- [CASE-01 生产级 Agent 的告警口径治理](cases/CASE-01.md)
- [CASE-02 新业务线 0→1 的系统搭建](cases/CASE-02.md)
- [CASE-03 跨系统审核链路的数据一致性](cases/CASE-03.md)
- [CASE-04 遗留系统重构与能力收口](cases/CASE-04.md)
- [CASE-05 模型评测与 Bad Case 闭环](cases/CASE-05.md)
- [CASE-07 回答指纹与漂移归因机制](cases/CASE-07.md)
- [CASE-08 ES 跨大版本无缝迁移](cases/CASE-08.md)
- [CASE-09 Agent 稳定性与降级设计](cases/CASE-09.md)

## 加工流程

整套资产是怎么从零做出来的，见 [prompts/00-master-prompt.md](prompts/00-master-prompt.md)。
核心步骤：建工作区 → 材料归一化 → 能力资产化 → 场景剧本 → 风格指纹 → 缺口诊断 → 生成系统提示词 → 第三方自检。

## 联系方式

个人主页：**[lizh-he](https://github.com/lizh-he)**

## License

代码与提示词：[MIT](LICENSE)｜文字内容：署名后可自由引用，商用请先联系。
