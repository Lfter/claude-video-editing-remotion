# 小克剪视频 · Remotion 复刻

30 秒手绘剪辑动画，1280×720，30 fps。以 [Motion Face 参考片段](https://motionface.cc/?recording=e3ee409a-50f7-4b4a-af27-288226e47a57) 为参考。界面、机器人、伸缩手臂、手机预览和剪辑操作都是可编辑的 React/SVG，并非内嵌视频。参考复刻底稿来自 [WiseWong6/claude-video-editing-remotion](https://github.com/WiseWong6/claude-video-editing-remotion)，保留作者署名和 MIT 许可。本版校对了参考关键帧，并调整了拖入时的侧身、手臂曲线及卡片摆动。

## 运行与渲染

需要 Node.js 22.18+ 和 npm。默认静音，不随代码发布参考视频或原音轨。

```sh
npm ci
npm start         # Remotion Studio
npm run build     # 在浏览器打开 dist/index.html 离线预览
npm run render    # delivery/claude-video-editing.mp4
npm run verify    # 需要 ffmpeg 和 ffprobe
```

如已获音频使用权，将音频另存为 `public/local-soundtrack.m4a`，仅在本地渲染时启用：

```sh
npm run render -- --props='{"localAudio":true}'
```

## 源码

- `src/timeline.ts`：分段、焦点和运镜。
- `src/Film.tsx`：手机预览、结尾和可选音轨。
- `src/components/`：矢量素材、操作界面和角色。
- [镜头拆解](docs/SHOT-NOTES.md)：按参考视频取样对照。
