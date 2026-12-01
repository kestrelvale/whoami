# whoami · 个人站

纯静态个人站。四个页面都是单文件、零依赖、无构建，互为入口。

| 文件 | 页面 |
|---|---|
| `index.html` | 中文首页 |
| `index-en.html` | 英文首页（顶部 `EN` / `中` 互切） |
| `resume.html` | 中文简历（脱敏摘要） |
| `resume-en.html` | 英文简历（脱敏摘要） |

线上地址：<https://kestrelvale.github.io/whoami/>
部署方式：GitHub Pages，源为 `main` 分支根目录，`git push` 后自动发布。

## 脱敏原则

这个仓库是公开的，所以：

- **不出现公司名、客户名、产品名、内部代号、内部数字。** 经历只写行业、职责与年限，时间精确到月。
- **不放简历 PDF。** 公开 PDF 等于整份简历上公网；需要带量化结果的完整版，邮件索取。
- **开源项目只写可验证的事实**：仓库地址、技术栈、版本、许可证。

改完页面后自查（敏感词表放本地，不要提交进仓库）：

```bash
git grep -nF -f ~/private/sensitive-words.txt
# 应该没有任何输出
```

## 结构

### `index.html`

| 段 | 锚点 | 内容 |
|---|---|---|
| 首屏 | `#top` | 名字逐字落位、指针光晕、`$ whoami`、关键词带 |
| 01 是谁 | `#about` | 一人称自述 + 「此刻」卡 |
| 02 能力 | `#caps` | 五张能力卡，每张带 `<details>`：否决了什么、上线后怎么观察 |
| 03 信什么 | `#beliefs` | 四条判断 + 「什么时候说不 / 怎么和研发对齐 / 交付什么算完」 |
| 04 开源 | `#opensource` | 三个自己的项目 + 「其他小东西」虚线卡 |
| 05 工具栈 | `#stack` | 三列：AI/Agent、工程、产品，每条写「用它解决什么」 |
| 06 在写 | `#writing` | 六张平台卡，公众号与视频号用悬停/点按弹二维码 |
| 07 问答 | `#qa` | 五个常被问的问题 |
| 08 简历 | `#resume` | 四条时间线 + 入口（跳 `resume.html`，不提供下载） |
| 09 找我 | `#contact` | 邮箱、GitHub、组织、微信卡 |

导航：左侧导轨 01–09 + `CV` 圆钮 + 明暗切换 + `EN↔中`；右侧竖排社交栏；移动端导轨变成顶部横条。

### `resume.html`

摘要 → 经历区间（只写行业）→ 能力 → 教育 → 联系方式。没有打印按钮，也没有打印样式。

## 技术

- 单文件，CSS 与 JS 全部内联，不引任何库。
- 动画走原生 `requestAnimationFrame` 与 CSS transition，`prefers-reduced-motion` 下全部关闭。
  入场动画是滚动扫描（每次滚动算一次可见性），不用 IntersectionObserver——锚点跳转或直接拖到底时不会漏元素。
- 响应式断点：平台卡 3 → 2 → 1 列，能力卡 2 → 1 列，简历行 双列 → 上下两行，全程无横向滚动。
- 二维码：原图裁掉头像与说明文字，补白边做静区，重采样到 640×640；触屏下直接内联展示，不靠 hover。

## 平台链接

公众号、视频号没有公开主页地址，只能用二维码（`assets/qr-mp-clean.png`、`assets/qr-channels-clean.png`）。个人微信在 `assets/qr-wechat-clean.png`。原图放在 `assets/source/`，已在 `.gitignore` 中排除。

## 可选加项

- **自定义域名**：仓库根目录加 `CNAME`，Pages 里勾上 Enforce HTTPS。
- **404**：复制 `index.html` 为 `404.html`。
- **主页 README**：`github-profile-README.md` 是文字版草稿，扔进与用户名同名的仓库即可。
