# 随机像素串流测试 / Random Pixel Stream Test

一个生成全屏随机噪点的网页，专门用于串流测试、编码测试、直播码率测试和视频压缩效果测试。每一帧都是全新的随机画面，编码器很难压缩。

## 中文

### 用途

- 串流压力测试
- 编码器 / 直播码率测试
- 视频压缩效果对比

### 使用

打开页面后，点击右下角图标进入全屏。左上角显示当前状态，按 `H` 可以隐藏。

快捷键：

- `F`：全屏 / 退出
- `H`：显示 / 隐藏左上角信息
- `Space`：暂停 / 继续
- `G`：GPU 模式（更快）
- `C`：CPU 模式（随机性更强）

### 本地运行

直接双击 `random-pixel-stream-test.html`，或在目录下运行：

```bash
python -m http.server 8000
```

然后打开 <http://localhost:8000/random-pixel-stream-test.html>。

### 在线地址

https://PlayXboxtion963.github.io/random-pixel-stream-test/

## English

A single-page tool that fills the screen with fresh random noise every frame. Use it for streaming stress tests, encoder testing, live bitrate testing and video compression comparison.

### Use cases

- Streaming stress tests
- Encoder / live bitrate testing
- Video compression comparison

### How to use

Open the page and click the bottom-right icon to enter fullscreen. The top-left corner shows the current status; press `H` to hide it.

Shortcuts:

- `F`: Enter / exit fullscreen
- `H`: Show / hide the top-left info
- `Space`: Pause / resume
- `G`: GPU mode (faster)
- `C`: CPU mode (stronger randomness)

### Run locally

Open `random-pixel-stream-test.html` directly, or run this in the folder:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000/random-pixel-stream-test.html>.

### Live demo

https://PlayXboxtion963.github.io/random-pixel-stream-test/
