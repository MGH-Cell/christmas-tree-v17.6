# Merry Christmas · 星屑圣诞树 v17.6

一个 3D 手势交互圣诞树。打开网页即可看到深蓝夜空下由 3 万颗冷白发光粒子组成的圣诞树，握拳聚合、张掌散开成照片星河，捏合抓取照片，移动手掌旋转视角。

**在线预览（GitHub Pages）**：https://mgh-cell.github.io/christmas-tree-v17.6/

![聚合态预览](shots/preview.png)

## 这是什么

本项目是「两者融合」的产物：

- **骨架**来自 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（Grand Luxury Tree v17.6.5，源自飞书文档《12.13号圣诞树代码🎄V17.6版本》的单文件实现，Three.js 0.160 + MediaPipe Hands）。保留了它的完整功能：IndexedDB 照片库、照片上传与管理、祝福语 / 字体 / 配色定制、背景音乐、密度与雪花滑杆、摄像头状态提示、桌面与手机自适应、UnrealBloom 后处理。
- **视觉与交互改进**来自本地 `D:\圣诞树` 项目（Three.js r187 / WebGPU / TSL 版本），把参考图的视觉语言移植回 WebGL：3 万点 GPU 形变的发光霜丝粒子树、金色螺旋灯带、金属 / 玻璃挂球（物理材质 + 环境反射，无白色描边）、顶部五角金星、树下礼物盒、常驻飘雪、深蓝夜空与代码水印、花体 Merry Christmas 与中文副标题。
- 额外补了：**点击 3D 相框打开大图查看层**（‹ › / 方向键翻页、Esc 关闭）、**摄像头权限改为点「🖐 开启手势」后才申请**。

### 关于「手势一直载入中」的修复

国内访问 `storage.googleapis.com` 的手势模型（7.5 MB）和 jsdelivr 经常超时，而旧实现没有超时保护，按钮会永久停在「⏳ 载入中…」。这一版做了四件事：

1. **资源全部同源化**：Three.js 0.160 + 4 个后处理 addons、MediaPipe 运行时 / WASM / 手势模型、Great Vibes 花体字，全部放在 `vendor/` 并随 Pages 一起部署。首屏和手势都不再请求国外 CDN；仅当同源资源缺失时才回退到备用 CDN 源。
2. **分步超时**：识别库、WASM、模型下载、摄像头授权各有独立超时（12s / 20s / 35s / 20s），模型用 `AbortController` 主动取消，另有 70s 整体兜底。任何一步挂起都会抛出错误，按钮必定恢复。
3. **分阶段状态与明确报错**：按钮依次显示「识别库 / WASM 运行时 / 模型 / 初始化推理器」，失败时用中文说明是【摄像头】还是【手势模型】问题（权限被拒 / 被占用 / 下载超时），并提示 3D 画面与鼠标键盘操作不受影响，可直接点按钮重试。
4. **并行加载与收尾清理**：摄像头在用户点击瞬间发起（保住浏览器 user activation），模型同时下载；任一失败立刻停掉可能已打开的摄像头，避免指示灯常亮。模型加载成功后会缓存，摄像头授权重试不重复下载 7.5 MB。

`file://` 直接打开会被浏览器拦截 ES Module / WASM，页面现在会直接显示醒目的原因提示，不再静默白屏。

## 交互

| 操作 | 效果 |
| --- | --- |
| ✊ 握拳 / `空格` | 星屑聚合成完整圣诞树（照片相框隐藏） |
| 🖐 张掌 / `Z` | 散开成 3D 粒子星云，浮现悬浮照片 |
| ↔ 移动手掌 / 鼠标拖动 / 方向键 | 旋转场景 |
| 🤏 捏合 / `X` | 抓取最近一张照片并聚焦放大 |
| 点击 3D 相框 | 打开大图查看层（‹ › 翻页、Esc 关闭） |
| 「📷 上传照片」 | 添加自己的照片，自动存入浏览器 IndexedDB |
| 「🖐 开启手势」 | 按需开启摄像头 + 手势识别（须 https / localhost，带进度与失败提示） |
| 「⚙ 场景设置」 | 展开左侧面板：祝福语、字体、配色、粒子、雪花、音乐 |

手机端：底部工具条 `聚合 / 散开 / 抓图 / 镜头 / 设置`，单指拖动旋转、双指捏合缩放，设置面板为底部抽屉。

## 运行

**不要直接双击 `file://` 打开**（ES Module 与摄像头都要求安全上下文），用任意静态服务器：

```bash
cd christmas-tree-v17.6
python -m http.server 8123 --bind 127.0.0.1
# 浏览器打开 http://127.0.0.1:8123/index.html
```

或直接访问上面的 GitHub Pages 在线地址。摄像头手势需要浏览器授权，且必须通过 https / localhost 打开。

`index.html` 本身仍是自包含单文件（HTML + CSS + JS + 花体字体全部内联，约 164 KB），但**运行时依赖同目录下的 `vendor/` 静态资源，需整目录一起部署**。若只单独拷走 `index.html`，页面会显示「缺少 vendor/ 依赖目录」提示，此时请下载完整仓库或使用在线版本。

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 完整应用（HTML + CSS + JS + 花体字体全部内联，约 164 KB） |
| `vendor/three/` | Three.js 0.160.0 `three.module.js` + 9 个后处理 / 环境依赖文件 |
| `vendor/mediapipe/` | MediaPipe 0.10.21 ESM 运行时、WASM（含 nosimd）、`hand_landmarker.task`（7.5 MB） |
| `shots/preview.png` | 聚合态实测截图 |
| `README.md` | 本文档 |

## 致谢

- 原版单文件实现与飞书文档整理：[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)
- Three.js、MediaPipe Tasks Vision、Great Vibes (Google Fonts)
