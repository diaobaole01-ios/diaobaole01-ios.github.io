# diaobaole01-ios.github.io

个人开发者账号下 iOS App 的公开页面（GitHub Pages，**公开仓库**）。App Store Connect 里的隐私政策网址、支持网址指到这里。

- **这里只放给公众看的东西**：隐私政策、支持页、介绍页、图标、商店截图。游戏代码在各自的私有仓库。
- 每个 App 一个目录：`neat-slices/`（`index.html` 介绍、`privacy.html`、`support.html`）。
- 联系邮箱会公开显示。发布前 `grep -r '{{CONTACT_EMAIL}}' .` 必须为空。
- 隐私政策写的是 App 的**真实行为**。App 加了联网、广告、统计、登录之前，先改这里，再发那一版。
