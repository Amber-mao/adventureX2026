# 黑客松能力雷达 · 生成器 ⬡

![License: MIT](https://img.shields.io/badge/License-MIT-2a78d6?style=flat-square)
![Single File](https://img.shields.io/badge/Single%20File-index.html-eb6834?style=flat-square)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-1baf7a?style=flat-square)
![Vanilla JS](https://img.shields.io/badge/Vanilla-JS%20%2B%20Canvas-eda100?style=flat-square)
![Works Offline](https://img.shields.io/badge/Works-Offline-4a3aa7?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-e87ba4?style=flat-square)

> 组队 10 分钟，还在互相问"你会什么"？让每个人先亮出自己的六边形。

**一个零依赖的单文件网页工具，把"自我介绍"变成三张一目了然的图。** 每位队员花 3 分钟答完 20 道题（软件 8 题 + 硬件 6 题 + 软硬结合实战情境 6 题），立即生成可下载的 PNG：

1. **软件能力雷达**——软件开发 / AI 应用 / 产品意识 / 设计视觉 / 演讲表达 / 团队组织
2. **硬件能力雷达**——嵌入式固件 / 树莓派 / 芯片 FPGA / 电路 PCB / 传感器集成 / 装配调试
3. **选手报告卡**——亮点技能、适合方向、薄弱方向、12 个维度 1–10 打分条，以及自动生成的个性化组队建议

## 效果预览

| 打分问卷界面 | 选手报告卡 |
|:---:|:---:|
| ![打分问卷界面](preview-form.png) | ![选手报告卡](preview-report.png) |

| 软件能力雷达 | 硬件能力雷达 |
|:---:|:---:|
| ![软件能力雷达](preview-soft.png) | ![硬件能力雷达](preview-hard.png) |

## 为什么它能让分工更快、更准

黑客松最贵的资源是时间，而最常见的时间黑洞是开局的"摸底"：谁能写固件？谁敢上台 Pitch？传感器坏了谁来查？口头自我介绍模糊又健忘，等发现分工错位往往已是深夜。

这个工具把摸底压缩成一次问卷：

- **快** —— 每人 3 分钟，全队的能力地图在开赛前就拼完。图片直接发群里，不用开会互相盘问。
- **准** —— 不只问"你会不会"，还用 6 道实战情境题（Demo 前传感器罢工、软硬联调互相甩锅、只剩 4 小时功能做完一半……）探真实反应，答案会微调对应维度的分数，比自评更接近实战水平。
- **便捷** —— 单文件 HTML，双击即用；1–10 分制统一标尺，所有人的图可以直接横向对比：把每个人的雷达叠起来看，凹进去的角就是全队短板，招人或分工立刻有依据。
- **省心** —— 报告卡直接给出结论：谁适合当主讲、谁去扛固件、谁的短板该找人补位，甚至提醒"固件强电路弱的队伍请选成品模块方案"。分工讨论从半小时砍到五分钟。

**典型用法：** 组队群里丢一个链接 → 每人回传三张图 → 队长按雷达图排兵布阵 → 把省下的时间用来写代码和睡觉。

## 使用

无需安装、无需联网加载任何资源：

- 本地：直接双击 `index.html` 用浏览器打开
- 在线：部署到任意静态托管（GitHub Pages / Vercel / Netlify）

### 部署到 GitHub Pages

仓库 **Settings → Pages → Source** 选择 `main` 分支根目录，保存后访问
`https://<你的用户名>.github.io/<仓库名>/` 即可。

## 自定义

所有逻辑都在 `index.html` 一个文件里，改起来毫无门槛：

- **题目与评分**：`<script>` 开头的 `QS` 数组。基础题的每个选项带 `s`（该维度底分）和 `n`（雷达图上的注释）；情境题选项带 `add:{维度: 加分}`。
- **维度与角色名**：`score()` 里 `soft` / `hard` 两个对象的 `labels` 与 `roles`——换成你们比赛的赛道维度（Web3、机器人、生物黑客……）都行。
- **建议规则**：`buildReport()` 里的 if 规则，按分数生成建议文案。
- **配色**：CSS `:root` 变量和 JS 里的 `C` 常量（默认蓝 `#2a78d6` = 软件，橙 `#eb6834` = 硬件）。

## License

MIT
