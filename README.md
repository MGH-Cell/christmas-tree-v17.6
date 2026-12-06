# Merry Christmas · 星屑圣诞树 v17.6

一个**单文件 HTML** 的 3D 手势交互圣诞树。打开网页即可看到深蓝夜空下由 3 万颗冷白发光粒子组成的圣诞树，握拳聚合、张掌散开成照片星河，捏合抓取照片，移动手掌旋转视角。

**在线预览（GitHub Pages）**：https://mgh-cell.github.io/christmas-tree-v17.6/

![聚合态预览](shots/preview.png)

## 这是什么

本项目是「两者融合」的产物：

- **骨架**来自 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（Grand Luxury Tree v17.6.5，源自飞书文档《12.13号圣诞树代码🎄V17.6版本》的单文件实现，Three.js 0.160 + MediaPipe Hands）。保留了它的完整功能：IndexedDB 照片库、照片上传与管理、祝福语 / 字体 / 配色定制、背景音乐、密度与雪花滑杆、摄像头状态提示、桌面与手机自适应、UnrealBloom 后处理。
- **视觉与交互改进**来自本地 `D:\圣诞树` 项目（Three.js r187 / WebGPU / TSL 版本），把参考图的视觉语言移植回 WebGL 单文件：3 万点 GPU 形变的发光霜丝粒子树、金色螺旋灯带、金属 / 玻璃挂球（物理材质 + 环境反射，无白色描边）、顶部五角金星、树下礼物盒、常驻飘雪、深蓝夜空与代码水印、花体 Merry Christmas 与中文副标题。
- 额外补了两处健壮性改进：**手势库改为按需动态加载**（CDN 慢或失败也不会白屏）、**摄像头权限改为点击「🖐 开启手势」后才申请**（不再一进页面就弹权限）；并新增**点击 3D 相框打开大图查看层**（支持 ‹ › / 方向键翻页、Esc 关闭）。

## 交互

| 操作 | 效果 |
| --- | --- |
| ✊ 握拳 / `空格` | 星屑聚合成完整圣诞树（照片相框隐藏） |
| 🖐 张掌 / `Z` | 散开成 3D 粒子星云，浮现悬浮照片 |
| ↔ 移动手掌 / 鼠标拖动 / 方向键 | 旋转场景 |
| 🤏 捏合 / `X` | 抓取最近一张照片并聚焦放大 |
| 点击 3D 相框 | 打开大图查看层（‹ › 翻页、Esc 关闭） |
| 「📷 上传照片」 | 添加自己的照片，自动存入浏览器 IndexedDB |
| 「🖐 开启手势」 | 按需开启摄像头 + 手势识别（须 https / localhost） |
| 「⚙ 场景设置」 | 展开左侧面板：祝福语、字体、配色、粒子、雪花、音乐 |

手机端：底部工具条 `聚合 / 散开 / 抓图 / 镜头 / 设置`，单指拖动旋转、双指捏合缩放，设置面板为底部抽屉。

## 运行

单文件、无需构建。因为是 ES Module + 摄像头安全上下文，**不要直接双击 `file://` 打开**，用任意静态服务器：

```bash
python -m http.server 8123 --bind 127.0.0.1
# 浏览器打开 http://127.0.0.1:8123/index.html
```

或直接访问上面的 GitHub Pages 在线地址。

**依赖 CDN**（单文件约 148 KB）：`three@0.160.0`、`three/addons`、`@mediapipe/tasks-vision@0.10.3`、MediaPipe 手势模型。默认的 Great Vibes 花体字已 **base64 内联**，不受 Google Fonts 可用性影响（字体切换面板里其余字体仍走 Google Fonts）。Three.js 与后处理是首屏静态依赖；MediaPipe 是懒加载，失败只影响手势，不影响 3D 画面与鼠标/键盘交互。

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 完整单文件应用（HTML + CSS + JS + 花体字体全部内联，约 148 KB） |
| `shots/preview.png` | 聚合态实测截图 |
| `README.md` | 本文档 |

## 致谢

- 原版单文件实现与飞书文档整理：[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)
- Three.js、MediaPipe Tasks Vision、Google Fonts
