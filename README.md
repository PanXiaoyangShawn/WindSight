# WindSight 城市风向与污染物浓度关联分析平台

## 运行和操作
下载 index.html，使用 Edge、Chrome 或 Firefox 打开。所有样式、样本和图形都包含在文件中，无需安装依赖。阅读顶部杭州快照，再在“污染物”下拉框切换 PM₂.₅、PM₁₀ 或 NO₂，对照极坐标分布和条形图。不同指标的坐标上限会调整，跨图比较请读取数值。

## 数据与制作
依据用户提供的 AQIStudy 保存页摘录杭州 2026-12-02 19:00 的 AQI、风向、风速、PM₂.₅。参考城市总览的指标卡布局，采用 HTML 与 CSS 构建单页，JavaScript 在浏览器内计算均值并生成 SVG。八方位按来风方向排列，北在上，东在右。模拟日从 0 时至 23 时按每三个小时一个方向编排，对各方向设定的浓度中心值依次加上 −2、0、2 μg/m³。每组和除以 3 得到图中均值。这组人为设定的差异只演示读图方法。

## GitHub Pages 发布
将 index.html 与本说明放入 GitHub 仓库根目录并提交。在 Settings → Pages 选择 Deploy from a branch，选择实际存放文件的分支（例如 main）与 /(root)，保存。部署结束后打开 Pages 给出的站点地址，检查三个污染物选项。将站点地址和仓库地址填入课程报告。实验报告含个人信息，可单独提交到课程主页。
## 在线同步与地形
页面打开时及之后每 15 分钟分别请求 Open-Meteo Weather API 和 Air Quality API，显示杭州中心附近网格 PM₁₀、PM₂.₅、风速和风向，以及各自的北京时间。空气质量来自 CAMS 模型。同步失败时保留上一次成功值；首次连接失败则展示带日期的历史快照。模型资料：https://open-meteo.com/en/docs/air-quality-api 。实时请求需要联网。19 个站点按参考页原始时次展示，风向对照沿用模拟日数据。

地形图以内嵌 WebP 保存。原始高程来自 AWS Open Data 托管的 Mapzen Terrain Tiles（https://registry.opendata.aws/terrain-tiles/），使用第 9 级 Terrarium 瓦片解码高程，按地形坡度明暗和海拔着色。城镇标注与地形使用相同的 Web Mercator 投影。单页离线时仍可查看地形、站点档案及模拟分析。
