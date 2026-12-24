# Cowabunga 图标主题扩展包（5 套原创主题）

每套主题 32 个图标（Ice Relief 为 70 个），均为 256×256 PNG，文件名 `<bundleid>-large.png`，zip 内为 `<主题名>/` 目录，直接对应 Cowabunga 图标主题格式。

| 主题 | 风格 | 说明 |
| --- | --- | --- |
| Aurora Glass | 深空玻璃拟态 + 极光流光 | 深蓝底、磨砂玻璃圆角块、白描图标 |
| Neon Arcade | 复古霓虹线条 | 纯黑底、青/粉/紫霓虹发光描边 |
| Clay Pastel | 马卡龙软陶 3D | 奶油粉彩底、圆润黏土质感 |
| Paper Cut | 牛皮纸多层剪纸 | 牛皮纸纹理、层叠纸片 + 长投影 |
| Ice Relief | 冰感毛绒浮雕 | 统一冰玻璃底板 + 严格居中的立体毛绒图标 |

> Ice Relief 已扩展到 **53 个图标**：在原 32 个基础上新增 企业微信、快手、腾讯视频、哔哩哔哩、汽水音乐、DJ多多、闲鱼、领克、九号出行、交管12123、开心消消乐、王者荣耀、豆包、高德地图、百度网盘、QQ邮箱、小米运动（含 Zepp Life）、招商银行、中国工商银行、网商银行。新增预览见 `icon-theme-previews/Ice-Relief-Extra.png`。
>
> Ice Relief v1.2 已扩展到 **70 个图标**：新增 平安好车主、海康慧眼、滴滴、台铃智能、王者营地、个人所得税、京东秒送骑士、深圳农商银行、小米耳机、Seetong、UC浏览器、Shadowrocket、中国联通、中国电信、TP-LINK物联、水星WiFi、WxPusher。新增预览见 `icon-theme-previews/Ice-Relief-Extra2.png`。

## 包含图标（32 个）
- 苹果自带（20）：电话、信息、Safari、相机、照片、邮件、日历、时钟、天气、备忘录、提醒事项、地图、App Store、设置、音乐、计算器、文件、健康、钱包、家庭
- 第三方（12）：微信、QQ、支付宝、淘宝、京东、拼多多、小红书、微博、美团、知乎、抖音、网易云音乐

## 两种安装方式
1. **手动导入单个主题**：把 `icon-themes/<主题>.zip` 传到手机，用 Cowabunga 的图标主题导入功能选择该 zip。
2. **搭建/自建主题仓库**：把 `icon-themes/`、`icon-theme-previews/` 两个目录和 `icon-themes.json` 按本目录结构放到 GitHub 仓库（如 fork `sourcelocation/Cowabunga-theme-repo` 后覆盖），推送后在 Cowabunga 刷新主题源即可看到 5 套新主题。
   - `icon-themes.json` 已合并原仓库 7 套 + 新增 5 套，共 12 条。
   - 如果用的是自己的 GitHub 仓库，记得把 `url` / `preview` 保持为仓库内相对路径即可（与原仓库写法一致）。

## 目录
- `icon-themes/*.zip`：主题包（5 个）
- `icon-theme-previews/*.png`：500×500 预览图 + 新增 App 预览
- `icons/<主题>/*.png`：散装单图标（方便二次修改）
- `icon-themes.json`：合并后的索引（12 条，含原仓库 7 条）
- `raw/*.png`：1536×1536 原始 4×4 网格图
- `build_themes.py`：切图 / 打包 / 预览图 / 索引生成脚本
