# 暗夜游乐场 · Single-File Web Games Arcade

四款各自独立的**单文件网页小游戏**合集，零依赖、无后端、离线可玩。根目录的 `index.html` 是一个统一入口大厅，点击卡片即可游玩。

> 全部游戏均为单个 `.html` 文件（HTML + CSS + 原生 JS，含 Canvas / SVG / Web Audio），数据保存在浏览器 `localStorage`，刷新不丢档。

## 🎮 收录的游戏

| 游戏 | 类型 | 文件 | 简介 |
| --- | --- | --- | --- |
| **拾光·星图** | 光路解谜 | `games/shiguang.html` | 用一束光点亮沉睡的星：旋转灯镜、分光镜一分为二、绕开岩石与沉灯，五章共 30 关。 |
| **黄金现货 · 交易模拟器** | 市场模拟 | `games/gold_trader.html` | 实时 K 线、积存金点差、突发新闻驱动的沙盒行情，没有目标，只有判断。 |
| **果然多 · 水果摊** | 经营模拟 | `games/guoran.html` | 按顾客订单上货，连击 × 小费 × 客单价滚雪球；天气、顾客类型、无限升级。 |
| **深渊牌局 · Abyss Deck** | 卡牌构筑 Roguelike | `games/abyss_deck.html` | 组牌、收遗物、读敌人意图博弈，九层深渊随机地图逐层闯关。 |

## 📁 目录结构

```
.
├── index.html            # 游戏大厅（入口页）
├── games/
│   ├── shiguang.html      # 拾光·星图
│   ├── gold_trader.html   # 黄金现货·交易模拟器
│   ├── guoran.html        # 果然多·水果摊
│   └── abyss_deck.html    # 深渊牌局
├── README.md
└── LICENSE
```

> 大厅页会自动探测 `games/` 下每个文件是否存在：缺失的游戏卡片会显示「待加入」，把自己对应的 HTML 放进 `games/` 即可点亮。

## ▶️ 本地运行

直接用浏览器打开 `index.html` 即可（无需服务器）。
个别游戏用到 `localStorage` 存档，用 `file://` 打开也完全可用。

如需更贴近线上环境，可起一个静态服务器：

```bash
# Python 3
python3 -m http.server 8080
# 然后访问 http://localhost:8080
```

## 🚀 发布到 GitHub Pages（手把手）

```bash
# 1. 在 GitHub 新建一个空仓库（假设名为 arcade），不要勾选 README
# 2. 在本目录内执行：
git init
git add .
git commit -m "Add single-file web games arcade"
git branch -M main
git remote add origin https://github.com/<你的用户名>/arcade.git
git push -u origin main

# 3. 打开仓库 Settings → Pages
#    Source 选 "Deploy from a branch"
#    Branch 选 main，文件夹选 / (root)，保存
# 4. 约 1 分钟后访问： https://<你的用户名>.github.io/arcade/
```

根目录的 `index.html` 会成为站点首页，`games/` 下的游戏通过相对路径 `games/xxx.html` 访问，直接可用。

> 提示：仓库名如果是 `<用户名>.github.io`，站点会发布在 `https://<用户名>.github.io/` 根路径，同样适用。

## 🛠 技术说明

- **零依赖**：不引入任何框架、库或构建工具，全部原生实现。
- **可视化**：Canvas 2D（黄金现货 K 线）、程序化 SVG（深渊牌局怪物与主角）、DOM/CSS 动画（水果摊、星图）。
- **音频**：部分游戏使用 Web Audio API 实时合成音效（无音频文件）。
- **存档**：`localStorage`，各游戏使用独立的 key，互不干扰。
- **响应式**：面向桌面与手机横竖屏都做了适配。

## 📄 许可

代码以 [MIT License](./LICENSE) 开源，欢迎随意学习、修改、二次创作。

---

*Built as a pure front-end experiment. 玩得开心!*
