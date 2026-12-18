<div align="center">
  <img src="./assets/logo.png" alt="好佳学长 Logo" width="96" />
  <h1>好佳学长 · Haojia Studio</h1>
  <p>用轻盈的设计，做有趣又好用的数字产品</p>
  <p>
    <a href="https://talenxie.github.io/public/index.html">官网首页</a>
    &nbsp;·&nbsp;
    <a href="mailto:596998764@qq.com">反馈邮箱：596998764@qq.com</a>
  </p>
  <p>
    🎮 <a href="https://talenxie.github.io/public/loveStory/index.html">《总裁恋爱日常》宣传页</a><br />
    🎮 <a href="https://talenxie.github.io/public/tank/index.html">《坦克联机大战》宣传页</a><br />
    💬 <a href="https://talenxie.github.io/public/heikeji-tools/index.html">《好佳学长的黑科技工具》宣传页</a>
  </p>
</div>

---

本仓库用于托管 **好佳学长（Haojia Studio）** 个人开发官网首页与各产品宣传页，通过 GitHub Pages 自动部署发布。

## 产品方向与作品

| 模块 | 状态 | 简介 |
| --- | --- | --- |
| 🎮 **小游戏** | 即将上线 | 聚焦剧情互动与轻量趣味体验；代表作 [**《总裁恋爱日常》**](https://talenxie.github.io/public/loveStory/index.html)（三消闯关 + 20 幕有声剧情多结局）、[**《坦克联机大战》**](https://talenxie.github.io/public/tank/index.html)（经典街机坦克对战 + 35 关地图双人联机协同） |
| 💬 **微信小程序 & 公众号** | 已上线 | 依托微信生态的即点即用轻量服务；代表作 [**《好佳学长的黑科技工具》**](https://talenxie.github.io/public/heikeji-tools/index.html)（极简图片与效率工具箱，证件照换底色、水印、拼版、切图、照片去隐私与数字抽取等，多数功能在设备本地处理，少数功能需要联网处理） |

## 目录结构

```text
.
├── .nojekyll                      # 禁用 Jekyll，确保静态资源原样发布
├── index.html                     # 官网首页（首屏展示、小游戏网格区、微信小程序/公众号精简区、联系方式）
├── README.md                      # 仓库说明文档
├── assets/
│   ├── logo.png                   # 品牌 Logo
│   ├── style.css                  # 官网与宣传页通用样式（游戏网格、微信服务卡片、响应式布局）
│   └── main.js                    # 轮播交互脚本（保留备用）
├── heikeji-tools/                 # 《好佳学长的黑科技工具》宣传页目录
│   ├── index.html                 # 小程序介绍页
│   ├── icon.png                   # 小程序图标
│   └── qrcode.jpg                 # 微信小程序码
├── loveStory/                     # 《总裁恋爱日常》作品目录
│   ├── index.html                 # 作品宣传页（宣传图、核心玩法介绍）
│   ├── promo.jpg                  # 作品宣传图
│   └── privacy-policy.html        # 《总裁恋爱日常》隐私政策页
└── tank/                          # 《坦克联机大战》作品目录
    ├── index.html                 # 作品宣传页（宣传图、核心玩法、实机截图）
    ├── promo.jpg                  # 作品宣传图
    ├── battle-solo.png            # 单人闯关实机截图
    ├── room-lobby.png             # 双人联机房间大厅截图
    └── battle-coop.png            # 双人联机协同信号截图
```

## 新增作品与维护规范

1. **新增作品页面**：在根目录新建英文目录（如 `my-tool/`），直接参考 `loveStory/` 或 `heikeji-tools/` 的结构放置宣传页 `index.html` 与素材。
2. **更新首页入口**：
   - 新增小游戏时，在 `index.html` 的 `#games .game-grid` 中新增一张 `.game-card` 卡片（并同步更新 `.section-badge` 数量），网格会自动随数量扩展排布。
   - 新增微信小程序或公众号时，在 `index.html` 的 `#wechat .wechat-grid` 中新增一张 `.wechat-card` 卡片。
3. **递增资源版本号**：GitHub Pages 会缓存静态资源；每次修改页面或 `assets/style.css`、`assets/main.js`、图片后，需同步递增引用链接中的版本号参数（例如 `?v=16` → `?v=17`）。
4. **自动部署**：推送至 `main` 分支后，GitHub Actions（`pages build and deployment`）会自动构建并发布到 GitHub Pages。
