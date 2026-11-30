# English 365

English 365 已通过 GitHub Pages 在线发布：**https://g030410.github.io/english365/**

这是手机优先的中文界面英语学习 PWA。Day 22 是当前完整互动课；Day 1–21 保留原课程的主题脉络，并标记为未作答，不会预设掌握度或成绩。

## 添加到手机主屏幕

- **iPhone / iPad：** 用 Safari 打开上方网址，点“分享”→“添加到主屏幕”→“添加”。
- **Android：** 用 Chrome 打开上方网址，点菜单中的“安装应用”或“添加到主屏幕”。
- **电脑：** 支持安装的浏览器地址栏会显示安装入口。

GitHub Pages 自动提供 HTTPS。更新 `main` 分支后，GitHub Actions 会自动重新发布。

## 本地预览

需要 Python 3。在本文件夹中运行：

```sh
python3 -m http.server 4173
```

然后打开 `http://localhost:4173`。

## 当前功能

- 今日首页、Day 1–22 课程目录与学习进度
- Day 22 词汇卡、租房维修对话、8 道选择/填空/中译英题
- 即时校验与解释；满分 100 分；错题列表和复习入口
- IELTS Speaking Part 1 自由回答记录（不自动评分）
- Service Worker 离线缓存基础

学习记录和 IELTS 文字回答只保存在当前设备的浏览器中，不会同步到 GitHub。清除站点数据或更换设备后，本地记录不会保留。AI 语音练习和发音评分留待后续版本，本版不会伪装语音识别或发音分数。
