# 🎄 christmas-tree — 我的圣诞树页面

个人圣诞树网页：基于 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（Grand Luxury Tree v17.6.5）复刻改造。

- 照片与背景音乐已直接烘焙进 `index.html`，打开即是成品；
- MediaPipe 手势模型（`hand_landmarker.task`）本地化，手机在任何网络都可用手势：
  张开手掌 = 散开星云 · 握拳 = 聚成圣诞树 · 捏合 = 抓取照片（需允许摄像头权限，手距离镜头 20–30cm）；
- 手机端有底部工具条：聚合 / 散开 / 抓图 / 镜头 / 设置，设置抽屉里可改祝福语、字体、音乐、粒子密度、上传照片；
- 本页新增了「蝴蝶环绕」特效（圣诞树形态下四色发光蝴蝶绕树飞舞）。

## 音乐署名

背景音乐："Dance of the Sugar Plum Fairy" — Kevin MacLeod (https://incompetech.com/)
授权：Creative Commons: By Attribution 3.0（https://creativecommons.org/licenses/by/3.0/）

## 手势模型

`hand_landmarker.task` 来自 Google MediaPipe（Apache-2.0）。

## 来源

原仓库：https://github.com/Hwescon/christmas-tree-v17.6
原在线版：https://hwescon.github.io/christmas-tree-v17.6/