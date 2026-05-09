# Cookie 配置说明

## 文件列表
- `nowcoder.txt` → 牛客网（面经详情页深度抓取）
- `zhipin.txt` → Boss直聘（完整 JD 抓取）
- `bilibili.txt` → 复用 bilibili-subtitle-fetcher/config.txt（仅游戏公司用）

## 是否必填？
**全部可选**。没有 cookie 时 skill 会自动降级到 WebSearch，但面经只能拿到搜索结果摘要，质量会打折。
建议至少配 `nowcoder.txt`——面经是简历改写的关键输入。

## 获取方式
1. 用浏览器登录对应平台
2. 打开开发者工具（F12 / 右键 → 检查）
3. 进入 Application（Chrome）/ Storage（Firefox）→ Cookies
4. 把对应字段值复制到 .txt 文件（去掉 `.template` 后缀，覆盖创建新文件）

## 注意事项
- Cookie 过期后 skill 会提示你更新，不会静默失败
- 不要把填好的 cookie 文件提交到 Git——这个目录已经在 .gitignore 建议列表里
