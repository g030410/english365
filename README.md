# English 365

English 365 是一款手机优先的中文界面英语学习 PWA，可通过 GitHub Pages 以 HTTPS 打开并添加到 iPhone 或 Android 主屏幕。

## 添加到手机主屏幕

- **iPhone / iPad：** 用 Safari 打开在线地址，点“分享”→“添加到主屏幕”→“添加”。
- **Android：** 用 Chrome 打开在线地址，点菜单中的“安装应用”或“添加到主屏幕”。

## 课程内容

Day 1–21 已补充完整课程：每课包含主题词汇、英中例句、实战对话、IELTS 口语或写作提示、参考表达，以及选择题、填空题和中译英练习。Day 22 为加拿大租房维修场景，练习 repair、maintenance、leak、landlord、tenant、fix、urgently，并包含报修对话和 IELTS Speaking Part 1。

每课练习满分 100 分，提交后立即显示答案解释、记录分数并把错题加入复习。课程内容已写好不代表掌握；只有提交练习才会记录成绩。

## 运行与发布

GitHub Pages 可通过仓库的 GitHub Actions 工作流自动发布更新。下载本文件夹后，也可在目录运行：

```sh
python3 -m http.server 4173
```

然后浏览 `http://localhost:4173`。

Service Worker 提供基础离线缓存。学习成绩、错题和 IELTS 文字回答只保存在当前设备，不会同步到 GitHub。语音练习和发音评分属于后续阶段；本版不伪造语音识别或发音分数。
