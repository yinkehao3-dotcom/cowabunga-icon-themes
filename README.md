# Cowabunga 图标主题扩展包（4 套原创主题）

每套主题 32 个图标，均为 256×256 PNG，文件名 `<bundleid>-large.png`，zip 内为 `<主题名>/` 目录，直接对应 Cowabunga 图标主题格式。

| 主题 | 风格 | 说明 |
| --- | --- | --- |
| Aurora Glass | 深空玻璃拟态 + 极光流光 | 深蓝底、磨砂玻璃圆角块、白描图标 |
| Neon Arcade | 复古霓虹线条 | 纯黑底、青/粉/紫霓虹发光描边 |
| Clay Pastel | 马卡龙软陶 3D | 奶油粉彩底、圆润黏土质感 |
| Paper Cut | 牛皮纸多层剪纸 | 牛皮纸纹理、层叠纸片 + 长投影 |

## 包含图标（32 个）
- 苹果自带（20）：电话、信息、Safari、相机、照片、邮件、日历、时钟、天气、备忘录、提醒事项、地图、App Store、设置、音乐、计算器、文件、健康、钱包、家庭
- 第三方（12）：微信、QQ、支付宝、淘宝、京东、拼多多、小红书、微博、美团、知乎、抖音、网易云音乐

## 两种安装方式
1. **手动导入单个主题**：把 `icon-themes/<主题>.zip` 传到手机，用 Cowabunga 的图标主题导入功能选择该 zip。
2. **搭建/自建主题仓库**：把 `icon-themes/`、`icon-theme-previews/` 两个目录和 `icon-themes.json` 按本目录结构放到 GitHub 仓库（如 fork `sourcelocation/Cowabunga-theme-repo` 后覆盖），推送后在 Cowabunga 刷新主题源即可看到 4 套新主题。
   - `icon-themes.json` 已合并原仓库 7 套 + 新增 4 套，共 11 条；只想追加时用 `icon-themes.new.json`（仅新增 4 条）。
   - 如果用的是自己的 GitHub 仓库，记得把 `url` / `preview` 保持为仓库内相对路径即可（与原仓库写法一致）。

## 目录
- `icon-themes/*.zip`：主题包（4 个）
- `icon-theme-previews/*.png`：500×500 预览图（4 张）
- `icons/<主题>/*.png`：散装单图标（32×4 张，方便二次修改）
- `icon-themes.json`：合并后的索引（11 条）；`icon-themes.new.json`：仅新增 4 条
- `raw/*.png`：1536×1536 原始 4×4 网格图
- `build_themes.py`：切图 / 打包 / 预览图 / 索引生成脚本
