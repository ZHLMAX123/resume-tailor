# resume-tailor

针对目标岗位 JD 改写并优化简历的 Claude Code skill。
做匹配度评估、关键词对齐、个人优势定位、HR 打招呼语、面试准备清单。

> ⚠️ 所有内容必须有真实档案支撑，不编造数据。
> 这套 skill 强制执行「写得上」原则——每条 bullet 都假设面试官会追问。

---

## 它能做什么

给一份 JD，自动产出：

| # | 交付物 |
|---|--------|
| 1 | 匹配度评估报告（Fit Score + 缺口分析） |
| 2 | 叙事弧线（贯穿简历的 3-5 字主线） |
| 3 | 关键词映射表（含真实性校验） |
| 4 | 优化后简历（.docx，保留模板格式） |
| 5 | 改动说明（每处改动 + JD 依据） |
| 6 | HR 打招呼语（Boss 直聘版） |
| 7 | 高频面试题清单（基于面经爬取） |
| 8 | 行业特定准备提示（游戏公司 / 跨行业弥补等） |

---

## 安装

```bash
# 1. 克隆到 Claude Code 的 skills 目录
git clone <your-repo-url> ~/.claude/skills/resume-tailor

# 2. 重启 Claude Code 让它发现新 skill（或 /reload-skills）

# 3. 触发首次初始化
#    在任何会话里说「优化简历」、「/resume-tailor」、或粘贴一份 JD
```

---

## 首次使用：5 分钟初始化

第一次触发时，skill 会先告诉你它会做什么、会去哪些网站搜资料、不会做什么，然后开始问你 4 轮问题：

1. **选 workspace 位置**——默认 `~/resume-workspace/`，你也可以放进 Obsidian / 其他笔记仓库
2. **填基本信息**——姓名 / 求职阶段 / 教育背景 / 简历语言 / 控制页数
3. **选模板来源**：
   - **有现成简历 docx** → 把路径丢给它，自动拆解成 bullet 写入 `bullet_bank.md`
   - **从零开始** → 给你一份带说明的空模板，按提示自己填
4. **配置 Cookie**（可选，新人推荐跳过）：
   - 主流程靠 WebSearch 兜底就够用，cookie 不是必需
   - 想配的话 skill 会一步步引导拿 nowcoder + zhipin 的 cookie
   - cookie 仅存本地 `~/.claude/skills/resume-tailor/cookies/`，不上传，失效会主动提示

### skill 会做什么 / 不会做什么

**会做**：匹配度评估 + 简历改写 docx + HR 打招呼语 + 高频面试题清单

**会用哪些工具搜**：
- **WebSearch** — 主力。常见 query：牛客面经（site:nowcoder.com）、JD 扩充（site:zhipin.com）、公司战略 / 价值观
- **WebFetch** — WebSearch 找到具体 URL 后取页面全文细读

**不会做**：从零生成简历（必须有 base 模板）、替你投递、编造数据、触碰你的「红线」

完成后会创建：

```
~/resume-workspace/                # （或你选的别的位置）
├── config.yaml                    # 工作目录配置
├── profile.md                     # 你的身份档案
├── bullet_bank.md                 # 弹药库——所有简历 bullet 的唯一数据源
├── application_log.md             # 投递管理表
├── submitted/                     # 已投递（也是改写模板源）
└── drafts/                        # 未投递（输出位置）
```

---

## 日常使用

初始化完成后，给 skill 一份 JD：

```
公司名：XX 科技
岗位：AI 产品经理
JD：
[粘贴 JD 全文]
```

它会自动跑完 Phase 0–6，输出在 `drafts/` 目录。

**输出 PNG 预览**：docx 生成后，skill 会提示你手动从 WPS 导出 PNG（不能用 soffice / qlmanage，渲染差异太大）。

---

## 核心概念

### Bullet Bank（弹药库）

**所有 bullet 的唯一数据源**。要改某条经历的描述？只改这里，下次优化会自动同步。

每条 bullet 必填三栏：
- **内容**——动词开头，含量化结果
- **适用**——标签，如 `AI产品, 用户研究`
- **追问**——预想面试官的追问 + 档案里能不能答上

最后一栏是关键。如果一条 bullet 你预想到的追问都答不上，skill 会自动降低它的优先级，避免简历"看起来牛但面试翻车"。

### Application Log（投递管理）

每份生成的简历自动追加到 `application_log.md` 末尾。包含故事线、JD 来源、打招呼语、状态。
**不会回头改已有条目的编号**——只在末尾追加。

### Profile（身份档案）

`profile.md` 里写你的姓名、教育、定位、**学科背景转化映射**、**红线**（永远不能出现的内容）。
红线是绝对禁区——无论 JD 多匹配，红线条目永远不会出现在任何交付物里。

---

## 设计取舍

- **有 base 模板才优化**：必须从 `submitted/` 选一份相似的旧简历做改写模板。从零生成简历的格式 99% 会翻车，这套工具不做。
- **培训生岗 ≠ 社招**：会自动识别岗位类型，培训生岗不堆工具词，强调"主动发现问题→从零推进"。
- **不编造数据**：找不到档案证据的关键词不植入，标记为"面试风险词"提示用户。
- **页数严格守门**：改写后必须用脚本验证字符数与原版差值 ≤±50 字符。
- **PNG 必须 WPS 手动导出**：CLI 工具的灰底/字模糊问题无解，强制人工。

---

## 修改自己的配置

| 改什么 | 在哪改 |
|--------|-------|
| 切换 workspace 位置 | `~/.claude/skills/resume-tailor/workspace.txt` 单行写新路径 |
| 改个人档案（姓名/教育等） | `{workspace}/profile.md` |
| 增删 bullet | `{workspace}/bullet_bank.md` |
| 调拟人化采集规则 | `{workspace}/config.yaml` |
| 配 Cookie | `~/.claude/skills/resume-tailor/cookies/*.txt` |

---

## 不会做的事

- ❌ 不会替你投递（你自己复制粘贴到平台）
- ❌ 不会模拟面试（用其他 skill）
- ❌ 不会写求职信 / cover letter（除非明确要求）
- ❌ 不会从零生成简历——必须有 base 模板

---

## License

MIT。改了就改了，不用署名。
