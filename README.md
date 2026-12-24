# 太空救援可视化系统

纯静态网页，无需安装依赖。GitHub Pages 可直接部署。

## 本地调试
1. 解压项目。
2. 双击 `index.html` 用 Chrome / Edge / Safari 打开。
3. 修改参数后点“应用场景并计算”。
4. 打开浏览器开发者工具（F12 或右键检查）查看 Console 报错。

## GitHub Pages 部署
1. GitHub 登录后点右上角 `+` -> `New repository`。
2. 仓库名可用 `space-rescue-visualizer`，建议 Public，点 Create repository。
3. 将本项目中的 `index.html` 和 `README.md` 上传到仓库根目录（Add file -> Upload files -> Commit changes）。
4. 仓库 Settings -> Pages。
5. Build and deployment 选择 `Deploy from a branch`；Branch 选 `main`，目录选 `/ (root)`，点 Save。
6. 等待页面显示已发布网址，通常形式为 `https://你的用户名.github.io/space-rescue-visualizer/`。

## 算法说明
- NN：最近邻贪心。
- EDF：截止期优先贪心。
- DP：状态压缩动态规划，优先最大获救人数、再最小累计时间。
- 计算使用三维坐标与匀速漂移模型；画布为 x-y 俯视投影。
- 为遵循 C 源码注释中 DP 的择优规则，网页端将 bestTime 初值设为 Infinity。原 C 文件 bestTime=0 会导致同获救人数时无法正确按更短时间更新。
