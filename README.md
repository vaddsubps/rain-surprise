# 🌧️ Rainy Day Mood Booster

一个有趣的雨滴接住游戏！点击雨滴，收集分数，获得鼓励～

<div align="center">

![Rainy Day](https://img.shields.io/badge/☔-Rainy%20Day-8ecae6?style=for-the-badge)
![Made with Love](https://img.shields.io/badge/💕-By%20雨雨-ff69b4?style=for-the-badge)
![Open Source](https://img.shields.io/badge/📖-Open%20Source-success?style=for-the-badge)

</div>

---

## 🎮 如何游玩

### 基础操作
- **点击雨滴** - 接住雨滴，获得 1 分
- **点击金色雨滴** - 特殊雨滴，获得 5 分 + 闪电效果
- **点击青蛙 🐸** - 隐藏的青蛙！获得 10 分
- **按空格键 SPACE** - 触发雨滴惊喜！一次生成 10 个特殊雨滴
- **点击雨伞 ☂️** - 获得保护信息和雨伞抖动动画

### 游戏元素

| 元素 | 分数 | 效果 |
|------|------|------|
| 💧 普通雨滴 | +1 | 水花效果 |
| ⚡ 金色雨滴 | +5 | 闪电闪光 |
| 🐸 隐藏青蛙 | +10 | 青蛙跳跃动画 |
| ☔ 雨伞 | +0 | 保护信息 |

### 有趣的提示
每 5 分或特殊雨滴会显示有趣的鼓励信息，比如：

> "You're DROP-dead gorgeous! 💅"
> "I'm just falling for you! 💕"
> "You're umbrella-believable! ☂️"

---

## 🚀 快速开始

### 在线游玩
1. 访问 [GitHub Pages](https://vaddsubps.github.io/rain-surprise/) （如果启用）
2. 或者克隆仓库后在浏览器中打开 `index.html`

### 本地运行
```bash
git clone https://github.com/vaddsubps/rain-surprise.git
cd rain-surprise
# 用浏览器打开 index.html
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux
```

---

## 🛠️ 技术栈

- **HTML5** - 结构
- **CSS3** - 动画和样式
  - CSS Keyframes 动画
  - 渐变背景
  - Flexbox 布局
- **JavaScript (Vanilla)** - 游戏逻辑
  - DOM 操作
  - Event Listeners
  - setInterval 定时器

---

## 🎨 特性

- ✨ 美观的渐变背景和云朵动画
- 🌧️ 流畅的雨滴下落动画
- ⚡ 闪电特效（特殊雨滴）
- 💧 水花和涟漪效果
- 🐸 随机出现的青蛙
- 💬 有趣的双关语鼓励信息
- ☔ 交互式雨伞
- 📊 分数追踪

---

## 🎯 游戏设置

### 调整难度

可以在 `index.html` 的 JavaScript 部分调整：

```javascript
// 雨滴下落速度
drop.style.animationDuration = (Math.random() * 1.5 + 2) + 's';

// 普通雨滴生成频率
setInterval(() => {
    for (let i = 0; i < 2; i++) {
        createDrop();
    }
}, 300);

// 特殊雨滴生成频率
setInterval(() => {
    createDrop(true);
}, 2000);
```

### 自定义消息

编辑 `funnyMessages` 数组添加你自己的双关语！

```javascript
const funnyMessages = [
    "You're DROP-dead gorgeous! 💅",
    "添加你的信息...",
];
```

---

## 📝 开发

### 修改项目

```bash
# 编辑 index.html
nano index.html  # 或使用你喜欢的编辑器

# 在浏览器中刷新查看变化
```

### 提交更改

```bash
git add .
git commit -m "描述你的更改"
git push
```

---

## 🌈 未来计划

- [ ] 添加难度级别（简单/中等/困难）
- [ ] 添加音效（雨滴声、闪电声）
- [ ] 添加排行榜
- [ ] 移动端优化
- [ ] 更多特殊雨滴类型
- [ ] GitHub Pages 部署
- [ ] PWA 支持

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

如果你想添加新功能或修复 bug：

1. Fork 本仓库
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

---

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 💖 致谢

- **Claude Code** - 帮助创建这个游戏！
- **小彭老师** - 启发和支持这个项目！
- **GitHub** - 托管这个项目！

---

## 🌧️ 关于

**Rainy Day Mood Booster** 是由 **雨雨** 🌧️ 制作的一个简单有趣的游戏，旨在通过接雨滴和有趣的鼓励信息来改善心情！

---

<div align="center">

**如果这个游戏让你开心，请给它一颗星 ⭐**

**Made with 💕 by 雨雨**

</div>
