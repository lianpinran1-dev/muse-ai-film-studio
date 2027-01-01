# Muse Video Studio · Muse 视频生成工作台

> 解决 Muse AI 视频**前后一致性**与**单一场景镜头调度统一性**的创作工作台：无限画布锁定人物、场景与分镜，3D 摄影棚统一机位调度。
> A toolkit for consistent AI video generation in Muse — lock characters, scenes and storyboards on an infinite canvas, and unify camera direction for a single scene in a 3D studio.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Online Demo](https://img.shields.io/badge/demo-online-brightgreen.svg)](https://lianpinran1-dev.github.io/muse-ai-film-studio/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-success.svg)](https://lianpinran1-dev.github.io/muse-ai-film-studio/)

**在线试用：https://lianpinran1-dev.github.io/muse-ai-film-studio/**

这是一个面向 Muse AI 视频创作者的开源工具集，专门解决两个最头疼的问题：**前后一致性**——逐镜生成时人物长相、服装、场景道具容易漂移，前一镜和后一镜对不上；**单一场景镜头调度统一性**——同一个场景拍多个镜头时，机位、轴线、焦段和运镜缺乏统一规划，剪到一起就穿帮。它们最初是在 [Muse](https://muse.ai) 里为真实短片项目搭建的创作空间，现整理为不依赖任何平台、打开浏览器即可使用的独立版本。

## 界面预览

![无限画布](docs/screenshots/infinite-canvas.png)

![3D 摄影棚 · 田间小径](docs/screenshots/3d-studio.png)

## 三个应用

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

### 3. 项目进度条 · Project Tracker

`apps/quota-tracker/index.html`

把多个创作项目的进度量化成进度条集中看管：

- 每个项目一张进度卡，附状态与下一步说明；底部附视频额度速览
- 侧边栏跟随滚动（sticky），默认收成窄轨，点开才展开完整导航，当前项目高亮
- 每张卡可直接「结束项目」：确认后归入页面底部默认折叠的「已完成」组，误点可恢复
- 可勾选最多 3 个项目放上起始界面展示，页面顶部有起始界面预览
- 设计令牌化样式（4px 间距标尺、等宽数字、分层阴影、半透明边框）；所有状态只保存在使用者自己的浏览器里（localStorage），预置通用演示数据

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
#         http://localhost:8000/apps/quota-tracker/
```

## 仓库结构

```text
muse-ai-film-studio/
├── apps/
│   ├── infinite-canvas/   # 无限画布（单文件应用）
│   ├── 3d-studio/         # 3D 摄影棚（单文件应用）
│   └── quota-tracker/     # 额度进度条（单文件应用）
├── docs/                  # 设计说明与使用文档
├── README.md
└── LICENSE
```

## 为什么做这个

用 Muse 逐镜生成 AI 视频时，最容易翻车的是两件事：

1. **前后一致性**：每一镜单独生成，人物长相、发型服装、场景陈设、道具位置都可能悄悄变化，观众一眼看出穿帮。
2. **单一场景镜头调度统一性**：同一场戏切多个镜头时，如果机位、轴线、焦段、运镜方向没有统一规划，镜头之间空间关系混乱，剪辑时接不上。

这套工具的做法是把「生成之前」做扎实：

- **无限画布锁一致性**：角色、场景、分镜、提示词、禁止项、参考图顺序、验收点和一致性检查全部结构化写死在一块画布上，每镜生成前对照、生成后逐项验收，人物和场景不再漂移。
- **3D 摄影棚统调度**：先把单一场景搭成可多角度观看的 3D 摄影棚，统一规划每个镜头的机位、焦段与运镜路径，预演通过再逐镜生成，同一场景的镜头天然成组、轴线统一。

## 它是怎么解决的

1. **先锁定，再生成**：在无限画布上把角色形象、场景陈设、每镜的景别运镜、提示词、禁止项和参考图顺序一次写死，并为每镜设好验收点与一致性检查项。生成时照单执行，不再每镜重新描述一遍、越描越偏。
2. **先预演，再开拍**：把单一场景搭进 3D 摄影棚，在同一个空间里统一规划所有镜头的机位、轴线、焦段和运镜路径，播放镜头调度模拟确认空间关系无误，再把机位参数写回画布分镜。
3. **逐镜验收，闭环回写**：导出 Markdown 提示词任务包逐镜生成，每镜生成后对照验收点检查人物、服装、道具和机位是否与锁定设定一致，通过或需重做都回写到画布状态，全片进度一目了然。

这样一来，前后镜的人物和场景有了同一份「设定档案」作锚点，同一场景的多个镜头共享同一套机位调度规划，一致性和统一性都从事后补救变成事前锁定。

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
