# 霜境 · FROSTLINE — 冰原勘测

一个可以直接在浏览器里开起来玩的冰原勘测小场景：驾驶 06 号勘测车穿越冰面，用雷达扫描波逐个测完 3 个测点。

整站只有一个 `index.html`，three.js、样式、脚本、贴图、字体全部内联，不装依赖、不联网，双击即可运行。

`单文件` · `零依赖` · `免安装` · `WebGL / three.js`

## 演示视频（20 秒）

[![点击播放演示视频](cover.jpg)](Frostline.mp4)

点封面图或这个链接播放：[Frostline.mp4](Frostline.mp4)

## 玩法

驾驶 06 号勘测车走完冰原上的 3 个测点：把车开到测点 22 米内，按 `Q` 发射雷达扫描波完成勘测。三个测点全部测完即算测绘结束，可以查看勘测记录与地图。不想手动开也可以按 `P` 交给自动驾驶。

## 操作指南

| 按键 | 功能 |
| --- | --- |
| `WASD` | 驾驶、移动、转向 |
| `Shift` | 加速 |
| `空格` | 刹车 |
| `Q` | 发射雷达扫描波 |
| `E` | 下车步行 / 返回车辆 |
| `V` | 自由飞行，空格上升、Shift 下降 |
| `C` | 切换跟车、车顶、高空视角 |
| `P` | 自动驾驶并完成勘测 |
| `B` | 切换暴风雪 |
| `L` | 开关车灯 |
| `M` | 开关环境音效 |
| `H` | 隐藏操作界面 |
| `F` | 全屏 |
| `Tab` | 查看地图和勘测记录 |
| `R` | 车辆复位 |
| `Esc` | 暂停、设置、保存照片 |
| 鼠标拖动、滚轮 | 旋转视角、缩放 |

界面上的仪表会实时显示车速、温度、风速和勘测进度。

## 开始游玩

### 方式一：在线玩（推荐，手机也能开）

开启 GitHub Pages 后直接访问：

```
https://kkka20.github.io/shuangjie-web-replica/
```

> 仓库维护者首次开启：`Settings` → `Pages` → `Source` 选 `Deploy from a branch` → `Branch` 选 `main`、目录选 `/ (root)` → `Save`。约 1 分钟后上面的地址即可访问。

### 方式二：下载到本地玩

1. 打开仓库页，点绿色 `Code` → `Download ZIP`
2. 解压后双击 `index.html` 即可

或者用命令行：

```bash
git clone git@github.com:kkka20/shuangjie-web-replica.git
cd shuangjie-web-replica
python3 -m http.server 8000   # 浏览器访问 http://localhost:8000
```

> 注意：在 GitHub 页面里直接点 `index.html` 只会显示源码，GitHub 不渲染 HTML，所以想玩请用上面两种方式。

## 目录

```
shuangjie-web-replica/
├── index.html      # 霜境场景本体，单文件自包含
├── Frostline.mp4   # 20 秒演示录屏
├── cover.jpg       # 视频封面
└── README.md
```

## 实现要点

- **场景**：three.js 渲染冰面、冰穹隧道、雪峰与星空，配合粒子风雪营造极地氛围
- **交互**：WASD 驱动车辆，`E` 切到步行，`V` 切自由飞行，`C` 在跟车 / 车顶 / 高空三种机位间切换
- **音效**：Web Audio 实时合成环境音，可按 `M` 开关
- **截图**：`Esc` 面板里的「保存照片」通过 canvas 直接导出当前画面

## 制作

本项目由 **ChatGPT 6.3 Astra** 制作。

## 说明

画面与交互参考抖音上看到的原作，仅为个人学习用的视觉复刻练习，非官方版本；内置 three.js 遵循其 MIT 许可协议。
