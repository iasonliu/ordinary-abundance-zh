# 平凡的丰饶 (Ordinary Abundance 中文译本)

本项目是 [Ordinary Abundance](https://ordinaryabundance.com/) 的高质量中文翻译与交互式重构版本。

👉 **在线预览**: [https://iasonliu.github.io/ordinary-abundance-zh/](https://iasonliu.github.io/ordinary-abundance-zh/)

---

## 📖 项目简介

> “爱德华·贝拉米曾想象，随时随地听到音乐将是‘人类幸福的极限’。而今天一间普通的现代公寓里，处处充盈着曾引发同样敬畏与惊叹的奇迹。”

《平凡的丰饶》是一场穿行于现代公寓的交互式历史漫步。它通过 19 件我们今天早已习以为常的日常物件（电灯、自来水、冰箱、眼镜、自行车、疫苗等），带我们回到它们诞生的时刻，重温当时人们面对这些“新事物”时所产生的无与伦比的敬畏与震撼。

## 🎨 交互特效与技术实现

本项目完整保留并移植了原站的所有高级交互特性：
- **Scrollytelling (滚动叙事控制器)**：随着页面的滚动，镜头自动平移并缩放对焦到插画中对应的物品区域。
- **Spotlight Highlights (SVG 聚光灯动态高亮)**：结合高斯模糊与暗角过渡，让读者的目光随着文字叙事在插画中流转。
- **Timeline Navigation Track (时间线导航轨)**：直观展示阅读进度，支持点击快速跳转。
- **Lights-out Transition (关灯渐变)**：在故事临近尾声时，随着滚动，房间的灯光会缓缓熄灭，营造出静谧的深夜氛围。

## 🛠️ 安装与本地运行

1. 克隆本项目：
   ```bash
   git clone https://github.com/iasonliu/ordinary-abundance-zh.git
   ```
2. 本地直接双击打开 `index.html`，或者使用静态服务器运行：
   ```bash
   python -m http.server 8000
   ```

## ⚖️ 鸣谢与版权

- **原作设计与开发**: [Jordan Dworkin](https://ordinaryabundance.com/)
- **中文翻译与交互修复**: [iasonliu](https://github.com/iasonliu)
