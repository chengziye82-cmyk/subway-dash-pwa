# 地铁冲刺（Subway Dash）— PWA 版

一个可直接在浏览器游玩的 3D 跑酷小游戏（Three.js），并支持安装为手机“App”（PWA）。

## 本地运行（推荐，便于手机安装/离线测试）

在本目录执行：

```bash
node server.mjs
```

启动后终端会输出：
- 本机：`http://localhost:5173`
- 局域网地址（例如 `http://192.168.x.x:5173`）：**手机与电脑在同一 Wi-Fi 时**，在手机浏览器打开该地址即可。

> 说明：PWA 的“安装到主屏幕/离线缓存（Service Worker）”需要在 **http(s)** 下运行，直接双击 `index.html`（`file://`）时仍可玩，但不会启用安装与离线能力（游戏资源已本地化到 `lib/three.min.js`，仍可游玩，但离线/独立应用特性不可用）。

## 手机上安装（添加到主屏幕）

### Android（Chrome）
1. 用 Chrome 打开局域网地址（如 `http://192.168.x.x:5173`）
2. 等待页面加载完成
3. 菜单中选择 **“安装应用”** / **“添加到主屏幕”**
4. 从桌面图标启动，即为独立全屏窗口

### iOS（Safari）
1. 用 Safari 打开局域网地址
2. 点击分享按钮 → **“添加到主屏幕”**
3. 从主屏幕图标启动（全屏体验）

## 游戏操作

- 键盘：`A/←` 左、`D/→` 右、`W/↑/空格` 跳跃、`S/↓` 下滑
- 触屏：左右滑换道、上滑跳跃、下滑滑铲；轻点可跳跃
- 最高分保存在浏览器 `localStorage`（键：`subway-dash-best`）

## 离线说明

首次在 http(s) 下成功打开并加载后，Service Worker 会缓存关键资源（含 Three.js 本地文件）。之后即使断网也可再次打开游玩（需要浏览器支持 PWA/Service Worker）。

## 文件结构（与计划相关）

- `index.html`：游戏主页面（含逻辑与样式）
- `lib/three.min.js`：Three.js 本地库（已从 CDN 下载到本地）
- `manifest.webmanifest`：PWA 安装清单
- `sw.js`：Service Worker（预缓存与离线回退）
- `icons/`：应用图标（含 `apple-touch-icon.png`）
- `server.mjs`：零依赖静态服务器（用于手机同网段访问）
