---
name: ielts-writing-review
description: 雅思 (IELTS) Writing Task 1 / Task 2 作文批改 + 从 Notion 生成模拟考试 HTML 页面。触发条件：(1) 用户输入 /ielts-review 或 /ielts-html；(2) 用户要求"批改雅思作文 / 雅思 writing 批改 / IELTS Task 1 评分 / 改进雅思作文"；(3) 用户要求"把剑桥 N 生成 HTML / 生成雅思考试模拟页面 / 从 Notion 生成 IELTS 页面"。两种模式：Review (批改并彩色写回 Notion) + Generate (从 Notion 题库生成 HTML 模拟器)。
---

# IELTS Writing Review & HTML Generator

## 两种模式

| 模式 | 触发 | 输出 |
|------|------|------|
| **Review** | `/ielts-review`，或用户给我题目+作文要批改 | 彩色批改写入 Notion 对应页面 |
| **Generate** | `/ielts-html`，或用户说"把 15 生成 HTML" | `~/Desktop/IELTS-{N}.html` 文件 |

如果用户意图模糊，先用 AskUserQuestion 确认。

---

## Mode 1 · Review（批改作文）

### Step 0 — 解析输入

用户会给：作文文本 + 题目来源（三选一）：
- **明确文本** — 题目直接贴在对话里
- **Notion 页面** — 形如 "15-1"、"16-2"（剑桥册号-Task 号）
- **图片** — 直接发图片

### Step 1 — 读题（关键步骤，不可跳过）

**⚠️ 教训 2026-06-11**：剑桥 15 Test 1 题目文字写 "coffee and tea"，但图表实际只有 coffee 数据。我那次没读图就批评学生"漏写 tea"，是错的。

**Task 1 永远先读图**：
- 如果题目来自 Notion，按 [Notion 结构](#notion-题库结构) 找到 image block
- `curl` 下载到 `/tmp/`，然后 `Read` 工具查看
- 确认图表实际呈现哪些变量、数值范围、单位

```bash
# 模板
curl -s -o /tmp/ielts-chart.png "<image-url-from-notion>"
# 然后 Read /tmp/ielts-chart.png
```

### Step 2 — 4 维度评分

| 维度 | 中文 | 检查重点 |
|------|------|---------|
| Task Achievement | 任务完成 | overview 是否完整、数据是否选取均衡、是否回答了题目所有要点 |
| Coherence & Cohesion | 连贯衔接 | 段落划分、连接词多样性、信息流逻辑 |
| Lexical Resource | 词汇资源 | 词汇多样性、用词准确性、拼写、搭配 |
| Grammatical Range & Accuracy | 语法准确 | 句式复杂度、时态、主谓一致、冠词 |

每项给 0–9 分（步长 0.5），并给 1–2 句理由。最后给整体预估分。

### Step 3 — 彩色批改写入 Notion

如果题目来自 Notion 页面，把批改追加到那个页面末尾。用 `mcp__notion__API-patch-block-children`。

**颜色映射规范**：

| 板块 | block 类型 | 颜色 | annotations |
|------|-----------|------|-------------|
| 主标题 | heading_2 | — | bold + color: orange |
| 重要澄清 (如纠正之前的错误判断) | callout 💡 | color: yellow_background | bold |
| 评分维度 | bulleted_list_item | — | 分数 bold + color: orange (低分用 red) |
| 整体预估分 | paragraph | — | bold + color: orange_background |
| 原作文标题 | heading_3 | — | bold + color: gray |
| 原作文段落 | paragraph | color: gray_background | — |
| 语法错误标题 | heading_3 | — | bold + color: red |
| 语法错误项 | bulleted_list_item | — | 错误: strikethrough+red, 正确: bold+green |
| 表达升级标题 | heading_3 | — | bold + color: blue |
| 表达升级项 | bulleted_list_item | — | 原文: gray, 升级版: bold+blue |
| 句式建议 callout | callout 💡 | color: blue_background | — |
| 改进版标题 | heading_3 | — | bold + color: green |
| 改进版段落 | paragraph (italic) | color: green_background | italic |
| 提升潜力总结 | callout 🎯 | color: green_background | 关键词 bold+green |

### Step 4 — Notion API quirks（必看）

⚠️ **MCP tool 的 schema 撒谎了**：`mcp__notion__*` 工具的 JSONSchema 看起来只支持 paragraph 和 bulleted_list_item，且 rich_text 不含 annotations 字段。**这是骗人的。** Notion 服务端实际接受：
- 所有 block 类型：`heading_1/2/3`, `callout`, `divider`, `image`, `quote`, `numbered_list_item` 等
- annotations 完整字段：`bold`, `italic`, `strikethrough`, `underline`, `code`, `color`
- block-level `color` 字段（背景色用 `*_background` 后缀）
- callout 的 `icon: { type: "emoji", emoji: "💡" }`

照常发送即可，服务端会接受。

⚠️ **`API-update-a-block` 工具不能用** — 工具 schema 把 callout/paragraph 包在 `type` 参数下，但服务端要求顶层字段。绕过方案：
1. `API-delete-a-block` 删掉旧 block
2. `API-patch-block-children` 用 `after` 参数在原位置插入修正版

⚠️ **分批发送** — `children` 数组单次 ≤10 个 block 比较稳。一个完整批改约需要 5 批：评分+澄清 → 原作文 → 语法错误 → 表达升级 → 改进版+总结。

---

## Mode 2 · Generate（生成 HTML 模拟器）

### Step 0 — 确定测试册号

用户会说 "生成 15 的 HTML" / "把剑桥 16 做成页面"。提取数字 N。

### Step 1 — 从 Notion 提取题目

按 [Notion 结构](#notion-题库结构)，找到 `IELETS → N → N-1, N-2`。

**Task 1 (`N-1`)**：
1. `API-get-block-children` 获取 page 的 block
2. 找 `column_list` → 进入第一个 `column`（width 0.4375，左列）
3. 进入 `callout` 块 → 获取其 children
4. children 里第一个 paragraph 是题目文字
5. children 里 image 块 → 提取 `image.file.url` → curl 下载

**Task 2 (`N-2`)**：
1. `API-get-block-children` 获取 page 的 block
2. 找根级 `callout` → 获取其 children
3. children 里第一个 paragraph 是题目文字
4. 无图片

### Step 2 — 图片转 base64

```bash
curl -s -o /tmp/ielts-task1-chart.png "<url>"
base64 -i /tmp/ielts-task1-chart.png | tr -d '\n' > /tmp/chart.b64
# 在 HTML 里嵌入: src="data:image/png;base64,<内容>"
```

### Step 3 — 基于模板生成 HTML

**模板文件**：`/Users/csho0o/Desktop/IELTS-15-1.html`（这是用户的基准模板，结构稳定）

模板核心字段（需替换）：
- `<title>IELTS Academic Writing — Test 15</title>` → `Test {N}`
- `<div class="brand">IELTS Academic Writing — Test 15</div>` → `Test {N}`
- `TASKS[1].question` 字符串 → Task 1 题目
- `TASKS[2].question` 字符串 → Task 2 题目
- `<img id="chart-img" src="data:image/png;base64,...">` → 新的 base64
- 若 Task 1 不是 20min/150words 或 Task 2 不是 40min/250words → 改 `TASKS[N].minutes` 和 `minWords`

**特性保留**（模板已内置，别改）：
- 双 Task 切换 (Task 1/2 tabs)
- 计时器（带暂停、超时红色 pulse）
- 字数实时统计（below/minimum/good 三档颜色）
- 提交后弹出 Claude 批改选项（grade / improve / both）
- buildPrompt 函数生成批改 prompt（直接复制到剪贴板）

### Step 4 — 保存

默认输出：`~/Desktop/IELTS-{N}.html`

完成后告诉用户绝对路径，让 ta 双击打开。

---

## Notion 题库结构

```
IELETS                                       (workspace 顶级页面)
└── {N}                                      (剑桥真题册号: 15, 16, ...)
    ├── {N}-1                                (Task 1 页面)
    │   └── column_list
    │       ├── column (左, width 0.4375)
    │       │   └── callout 💡 (gray_background, "20 minutes, 150 words")
    │       │       ├── paragraph (题目文字)
    │       │       └── image (图表)
    │       └── column (右, width 0.5625)
    │           └── (用户写作区，留空)
    └── {N}-2                                (Task 2 页面)
        └── callout 💡 (gray_background, "40 minutes, 250 words")
            └── paragraph (题目文字)
```

**定位指南**：
- 顶级页面 "IELETS" 直接挂 workspace 下（不是任何页面的子页面），用 `API-post-search` 搜 "IELETS" 找到 id
- 用 `API-get-block-children` 在 IELETS 下找 child_page，title 匹配 N
- 在 N 下找 child_page，title 是 "N-1" 或 "N-2"

⚠️ 旧题目页可能没用 `column_list` 包装，直接是 callout —— 先 fetch 看 block 类型，再决定怎么钻。

---

## 评分模板（粘贴版）

```markdown
## 📊 Part 1 — 评分

- **Task Achievement (任务完成)**: {score} — {1 句理由}
- **Coherence & Cohesion (连贯衔接)**: {score} — {1 句理由}
- **Lexical Resource (词汇资源)**: {score} — {1 句理由}
- **Grammatical Range & Accuracy (语法准确)**: {score} — {1 句理由}

🎯 整体预估分：Band {overall}

## 📝 原作文
{原文不动}

## ❌ 语法 & 拼写错误
- {错误} → {改法}（{1 句解释}）
- ...

## ✨ 表达 & 词汇升级
- {原文表达} → {升级版}
- ...

## ✅ 改进版作文
{重写后的完整作文}

📈 提升潜力：Band {target}
```

---

## 常见陷阱（教训累积区）

1. **2026-06-11 · 没读图就扣分**：剑桥 15 Test 1 题面写 "coffee and tea"，但图表里只有 coffee 三类（fresh / instant / café）。tea 只是 café 图例里 "Went to a café for coffee or tea" 顺带提了一下。⇒ 给 Task 1 评分前 **必须** Read 图片。

2. **MCP schema 撒谎**：见 Step 4 [Notion API quirks](#step-4--notion-api-quirks必看)。

3. **HTML 文件巨大**：模板内嵌 base64 图片，整个文件 150KB+。读取时一次性会爆 token 限制。用 `awk 'NR>=X && NR<=Y'` 按行号片段读取，或先用 `grep -n` 定位关键行。

4. **Task 2 没图**：别试图给 Task 2 找 image block，没有的。
