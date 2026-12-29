# Muse AI Film Studio

> AI 短片创作工作台：无限画布组织分镜，3D 摄影棚预演机位。
> An open-source toolkit for planning AI short films — storyboard on an infinite canvas, rehearse camera moves in a 3D studio.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Online Demo](https://img.shields.io/badge/demo-online-brightgreen.svg)](https://lianpinran1-dev.github.io/muse-ai-film-studio/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-success.svg)](https://lianpinran1-dev.github.io/muse-ai-film-studio/)

**在线试用：https://lianpinran1-dev.github.io/muse-ai-film-studio/**

这是一个面向 AI 视频创作者的开源工具集，由两个可独立运行的 Web 应用组成。它们最初是在 [Muse](https://muse.ai) 里为真实短片项目搭建的创作空间，现整理为不依赖任何平台、打开浏览器即可使用的独立版本。

## 界面预览

![无限画布](docs/screenshots/infinite-canvas.png)

![3D 摄影棚 · 田间小径](docs/screenshots/3d-studio.png)

## 两个应用

### 1. 无限画布 · Infinite Canvas

`apps/infinite-canvas/index.html`

仿 LibTV 式节点画布，用于组织一次视频创作的全部材料：

- 九类节点：文本 / 脚本分镜 / 角色 / 场景关键帧 / 图片 / 视频 / 音频 / 提示词 / 备注
- 多画板管理，数据保存在浏览器本地（localStorage），无需服务器
- 节点拖拽、画布平移缩放、小地图导航
- 端口连线：拖线或单击端口再单击目标节点，亮色贝塞尔曲线，选中可删除
- 分镜节点结构化字段：镜号、时长、景别、运镜、提示词、禁止项、参考图顺序、台词、环境声、状态、验收点、一致性检查
- 底部时间线按片序排列镜头并统计总时长
- 导出 / 导入画板 JSON；导出 Markdown 提示词任务包，方便逐镜生成与验收

### 2. 3D 摄影棚 · 3D Studio

`apps/3d-studio/index.html`

在生成视频之前，先把场景搭成可多角度观看的 3D 摄影棚，预演机位与运镜：

- 多个演示场景（室内、田间小径、街道等），一键切换
- 预设机位与 18–135mm 焦段滑杆，拖拽旋转、滚轮缩放
- 场景标注开关、遮挡墙体 / 屋顶隐藏、自动环绕
- 镜头调度模拟：按镜头表播放相机全程运动，含时间轴、跳镜与倍速

## 快速开始

无需构建。克隆后任选一种方式：

```bash
git clone https://github.com/lianpinran1-dev/muse-ai-film-studio.git
cd muse-ai-film-studio

# 方式一：直接用浏览器打开
#   apps/infinite-canvas/index.html
#   apps/3d-studio/index.html

# 方式二：起一个本地静态服务器（推荐）
python3 -m http.server 8000
# 然后访问 http://localhost:8000/apps/infinite-canvas/
#         http://localhost:8000/apps/3d-studio/
```

## 仓库结构

```text
muse-ai-film-studio/
├── apps/
│   ├── infinite-canvas/   # 无限画布（单文件应用）
│   └── 3d-studio/         # 3D 摄影棚（单文件应用）
├── docs/                  # 设计说明与使用文档
├── README.md
└── LICENSE
```

## 为什么做这个

AI 视频生成越来越强，但「生成之前」的规划环节一直缺工具：分镜散落在文档和聊天记录里，机位全靠脑补，逐镜提示词没有统一格式，验收时无从对照。这套工具把导演的工作台搬进浏览器——先在画布上把每一镜想清楚，再在 3D 摄影棚里把机位预演一遍，最后导出结构化提示词任务包逐镜生成。

## 路线图与贡献

- 规划中的功能见 [docs/ROADMAP.md](docs/ROADMAP.md)
- 更新记录见 [CHANGELOG.md](CHANGELOG.md)
- 想参与开发？先看 [CONTRIBUTING.md](CONTRIBUTING.md)，两个应用都是单文件、无构建，改完刷新即可

## 说明

- 本仓库只包含工具本身与通用演示数据，不包含任何未公开作品的剧本、分镜提示词或素材。
- 画布数据保存在使用者自己的浏览器里；导出 JSON 即可备份与迁移。
- 欢迎 Issue 与 Pull Request：新节点类型、场景模板、镜头语言预设都很好。

## License

MIT — 见 [LICENSE](LICENSE)。
