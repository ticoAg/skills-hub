# Skills Hub

可复用的 AI 助手技能集合。

| 技能 | 用途 |
| --- | --- |
| [cloudflare-free-tier](cloudflare-free-tier/SKILL.md) | Cloudflare 免费计划与 Workers Paid 低成本架构选择 |
| [design-contract](design-contract/SKILL.md) | 从设计到评审随时可用的业务代码指导，新建模块前先给一页契约 |
| [poetry-poster](poetry-poster/SKILL.md) | 原文驱动的诗词意境海报与中文排版 |

## 诗词意境海报 · poetry-poster

将诗、词、曲或原创诗句转为有准确中文排版的封面海报。根据原文意境、主体关系与用途，自行推导风格、尺寸与比例；用户明确要求优先。可采用摄影、水墨、工笔、版画等形式和横幅、竖幅、方幅，不固定东方极简、宣纸白或 9:16，也不将每首诗套用“古风女子＋长卷”。

**内容理解**：提取对象与动作、时空进程、观察者、情绪转折、感官节奏、对照修辞与主题留白。区分原文事实、推断和艺术隐喻。

**语义画面规格**：用原文证据连接必须保留的锚点、关系和具体视觉决定；记录风格、比例与尺寸策略的理由，明确不变量、可变构图与禁止项。

**视觉展示**：比较三种风格／构图／画幅候选，使用可用图像工具出图，配准确原句并验收。SQLite 历史工具兼容旧记录，保存新表现信息并检查至少三个核心构图维度变化；只换尺寸、比例或风格名称仍算相似。无额外 Python 依赖。

入口：[poetry-poster/SKILL.md](poetry-poster/SKILL.md)。支持 `gpt-image-2.5` 家族偏好，实际版本与调用能力以当前工具、官方文档和账号为准；不保证内置工具可选模型。

## 安装到 Codex

将 `poetry-poster` 整个目录复制到 Codex skills 目录，例如 `~/.codex/skills/poetry-poster`，保留 `agents`、`references` 与 `scripts`。重新加载后用 `$poetry-poster` 调用。其他支持 `SKILL.md` 的助手按其目录规范安装。

## 使用

```text
使用 $poetry-poster，根据“孤帆远影碧空尽，唯见长江天际流”做一张诗词海报。
自行按原文意境推导风格、比例和合适尺寸，配准确原句。
```

```text
使用 $poetry-poster，把柳宗元《江雪》画成 9:16 东方极简封面：
千山鸟飞绝，万径人踪灭。孤舟蓑笠翁，独钓寒江雪。
留白处排“独钓寒江雪”，不要额外人物。
```

```text
使用 $poetry-poster，根据“兴尽晚回舟，误入藕花深处。
争渡，争渡，惊起一滩鸥鹭。”做一张有惊喜感的诗词海报，
保留文艺封面感，自行补充合理画面。
```

```text
使用 $poetry-poster，同一首诗再做一张，保留原句与配色，
与当前项目历史作品至少改变三个构图维度。
```

```text
使用 $poetry-poster，保留巨大空白垂卷和下方偏侧的米白古风女子，
她抬手轻触卷边。结合我提供的诗句，只输出完整生成提示词。
```

跨会话变化依赖可访问历史，构图分类不保证感知上的绝对不重复。无图像工具时只输出提示词，不声称已生成海报。

## 验证

运行 `python -m unittest discover -s tests -v` 检查历史工具行为。语义预演案例见 [evaluation-cases.md](poetry-poster/references/evaluation-cases.md)。这些检查不代表未经生成的图像已通过实际验收。
