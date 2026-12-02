# Random Pixel Stream Test

一个用于压测串流/编码器带宽的单页工具。每帧生成全屏随机像素，帧间无相关性，使 H.264 / H.265 / AV1 的帧间预测几乎无法获得收益。

## 在线演示

https://PlayXboxtion963.github.io/random-pixel-stream-test/

## 特性

- 默认 WebGL2 高速伪随机，每帧更换随机种子
- 按 `C` 切换 CPU / Web Crypto 真随机模式
- 帧率不设上限，直接跟随 `requestAnimationFrame`
- 左上角只显示分辨率、帧率、理论带宽；前 2 秒有中文说明，之后只剩数值
- 右下角纯图标按钮切换全屏
- 单文件、无依赖，可直接本地打开

## 快捷键

| 按键 | 功能 |
| --- | --- |
| `F` | 进入 / 退出全屏 |
| `H` | 隐藏 / 显示左上角数值 |
| `Space` | 暂停 / 继续 |
| `G` | GPU 高速伪随机模式 |
| `C` | CPU Web Crypto 真随机模式 |

## 本地运行

直接双击 `random-pixel-stream-test.html`，或在目录下启动一个静态服务器：

```bash
python -m http.server 8000
```

然后打开 <http://localhost:8000/random-pixel-stream-test.html>。

## 原理与限制

- GPU 模式使用 PCG 哈希，并由 Web Crypto 每帧提供新种子；CPU 模式使用 Web Crypto 逐像素填充。
- 理论带宽按 8-bit RGB 计算：`宽 × 高 × 3 字节 × 帧率`。例如 1920×1080×60 ≈ **373 MB/s ≈ 3.0 Gbps**。
- 这不是真实网卡上传速度；浏览器无法直接读取系统上传带宽。
- 严格来说无法让编码器“完全不能编码”：H.264 / H.265 有 I_PCM 等原始样点模式。能做到的是让压缩比接近 1，码率逼近原始像素率。
- 若采集链路使用 4:2:0，色度熵会减半；4:4:4 / 10-bit 更能压满编码器。

## 部署

GitHub Pages 已从 `main` 分支根目录启用。
