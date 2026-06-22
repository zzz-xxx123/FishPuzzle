# 🐟 鱼拼图小游戏 (Fish Puzzle Game)

一个简单有趣的网页拼图小游戏，将小鱼的身体部件拖拽到正确的位置，拼出一条完整的小鱼！

## 🎮 玩法

- 页面上散落着小鱼的 5 个身体部件（鱼头、鱼身、鱼尾、上鳍、下鳍）
- 用鼠标**拖拽**每个部件到虚线提示区域的正确位置
- 当部件靠近正确位置时会**自动吸附**
- 所有部件归位后弹出拼图成功提示，并播放音效 🎉

## 🖼️ 预览

| 部件 | 图片 |
|------|------|
| 鱼头 (Head) | `head.png` |
| 鱼身 (Body) | `body.png` |
| 鱼尾 (Tail) | `tail.png` |
| 上鳍 (Top Fin) | `fin_top.png` |
| 下鳍 (Bottom Fin) | `fin_bottom.png` |

## 🚀 运行

直接在浏览器中打开 `index.html` 即可开始游戏，无需任何依赖或构建工具。

```bash
# 方式一：直接双击
index.html

# 方式二：用命令行打开
start index.html
```

## 📁 项目结构

```
FishPuzzle/
├── index.html        # 游戏主文件（HTML + CSS + JS）
├── head.png          # 鱼头部件
├── body.png          # 鱼身部件
├── tail.png          # 鱼尾部件
├── fin_top.png       # 上鳍部件
├── fin_bottom.png    # 下鳍部件
└── success.mp3       # 成功音效
```

## ✨ 功能特点

- 🖱️ **拖拽交互** — 原生 JavaScript 实现，流畅的鼠标拖拽体验
- 🧲 **自动吸附** — 拖到正确位置附近（40px 以内）自动对齐
- 👁 **提示开关** — 可显示/隐藏半透明底图，辅助定位
- 🔄 **重新开始** — 一键打乱所有部件，重新挑战
- 🔊 **成功音效** — 完成拼图时播放庆祝音效
- 🎨 **清新风格** — 浅蓝色海洋主题，简洁美观

## 🛠️ 技术栈

- 纯 HTML / CSS / JavaScript，零依赖
- 原生 DOM 事件处理（mousedown / mousemove / mouseup）
- Audio API 播放音效

## 📄 许可协议

仅供学习和娱乐使用。
