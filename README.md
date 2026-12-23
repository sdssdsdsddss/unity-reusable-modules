# Unity Reusable Modules / Unity 可复用功能库

A collection of independent Unity utilities and gameplay modules, distilled from personal game-development practice.
从个人游戏开发实践中提炼的独立、可复用 Unity 功能与工具集合。每个模块都是单独仓库、可独立安装和维护。

## 算法与数值计算 / Numerics

- [多项式实根求解 / unity-polynomial-roots](https://github.com/sdssdsdsddss/unity-polynomial-roots) — 求解给定区间内四次及以下多项式实根，提供快速近似和精确根区间两种选择。

## 动画与回放 / Animation

- [绝对时间旋转回放 / unity-rotation-timeline](https://github.com/sdssdsdsddss/unity-rotation-timeline) — 用分段角速度生成可随机定位的旋转轨迹，不需要按渲染帧累加。

## 玩法系统 / Gameplay

- [掉落物合并与拾取 / unity-ground-drop-pickup](https://github.com/sdssdsdsddss/unity-ground-drop-pickup) — 处理地面堆叠合并、拾取期间预留和部分拾取数量一致性。
- [合成配方材料计算 / unity-crafting-material-plan](https://github.com/sdssdsdsddss/unity-crafting-material-plan) — 聚合同类材料，计算缺口和可制作批次，不直接修改库存。

## 视觉特效 / Visual effects

- [二维全息碰撞特效 / unity-hologram-impact-2d](https://github.com/sdssdsdsddss/unity-hologram-impact-2d) — 在矩形二维墙面上生成与碰撞速度相关的局部全息半椭圆网格。

## 编辑器工具 / Editor tools

- [工程结构报告工具 / unity-project-structure-report](https://github.com/sdssdsdsddss/unity-project-structure-report) — 从 Unity 编辑器导出资产树、层级、路径和脚本规模报告。

## 用户界面 / UI

- [智能提示框定位 / unity-smart-tooltip-anchor](https://github.com/sdssdsdsddss/unity-smart-tooltip-anchor) — 让提示框贴近目标 UI，并在空间不足时自动换向或限制到屏幕内。
- [过场电影黑边 / unity-cinematic-letterbox](https://github.com/sdssdsdsddss/unity-cinematic-letterbox) — 无第三方 Tween 依赖的可反转过场黑边过渡。

## 使用说明
进入对应仓库，按 README 安装包、导入示例并使用 API。各包采用 MIT 许可证。
各模块的纯 C# 核心已有独立测试；Unity 实机验收状态在对应仓库 README 中说明。
