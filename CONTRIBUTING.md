# 参与贡献 · Contributing

感谢你对 Muse AI Film Studio 感兴趣！这个项目由 AI 短片创作者在真实创作中打磨出来，欢迎任何形式的贡献。

## 可以贡献什么

- **新节点类型 / 分镜字段**：让画布更贴合你的创作流程
- **场景模板**：为 3D 摄影棚添加新的演示场景（室内、街道、自然……）
- **镜头语言预设**：常用的机位组合、运镜路径、焦段搭配
- **Bug 修复与体验优化**：连线手感、性能、移动端适配
- **文档与翻译**：README、使用教程、界面文案

## 开发方式

两个应用都是单文件 HTML，无构建步骤：

```bash
git clone https://github.com/lianpinran1-dev/muse-ai-film-studio.git
cd muse-ai-film-studio
python3 -m http.server 8000
# 打开 http://localhost:8000/apps/infinite-canvas/
#     http://localhost:8000/apps/3d-studio/
```

改完直接刷新浏览器即可验证。提交前请确认：

1. 页面打开无控制台报错
2. 画布：建节点、拖线、导出 JSON / Markdown 正常
3. 摄影棚：切场景、换机位、焦段滑杆、镜头模拟播放正常

## 提交流程

1. Fork 本仓库，从 `main` 切一个分支
2. 提交信息尽量说明改了什么、为什么（中英文均可）
3. 发起 Pull Request，描述里附上截图或录屏会更容易被合并

## 提 Issue

- Bug：用 Bug 模板，写清浏览器、操作步骤、期望与实际表现
- 新功能：用功能请求模板，说明它解决什么创作问题

## 准则

友善、就事论事。讨论创作方法时欢迎各抒己见，不欢迎人身攻击与广告刷屏。
