<div align="center">

# 🎄 Christmas Tree

**A particle Christmas tree that blooms when a glowing white deer touches the ground.**
**一棵由光点汇聚而成的圣诞树：白色发光的小鹿走来，低头触地，树随之盛开。**

[English](#english) · [简体中文](#简体中文)

[**▶ Live Demo / 在线预览**](https://aniyafujie.github.io/christmas-tree/)

</div>

<!-- Add a screenshot named preview.png to the repo, then remove this comment:
![Preview](preview.png)
-->

---

## English

A single-file HTML/Canvas Christmas animation. No frameworks, no build step, no dependencies. Just open `index.html`.

### ✨ What happens

1. **Boot sequence**: a 2-second `Loading...` screen, a fake Linux boot log, then `python3 tree.py` is typed into a terminal.
2. **The deer**: a soft, glowing white deer (no outlines) walks in from the left, lowers its head and touches the ground. Light waves spread out and sparkles burst up from the touch point.
3. **The bloom**: as the deer steps back, about 3,960 light particles swirl up from a disc, gather layer by layer into a tree and light the star on top. A live terminal log (`disc()` → `gather()` → `star()`) narrates it.
4. **Free roaming**: once the tree is complete, the deer wanders around at random: walking, grazing, looking up at the sky, or just standing.
5. Falling snow, aurora ribbons and a soft bloom glow set the mood.

### 🎮 Controls

- **Drag**: rotate the tree
- **Tap / click**: replay the whole animation

Works on desktop and phones (portrait and landscape).

### 🚀 Run it

Open `index.html` in any modern browser. Or serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

### 🌐 Deploy with GitHub Pages

`Settings` → `Pages` → Source: **Deploy from a branch** → Branch: `main` / `(root)` → `Save`.
Your site will be live at `https://<your-username>.github.io/christmas-tree/`.

### 🛠 Customize

Everything lives in `index.html`. Handy places to tweak:

| What | Where |
|---|---|
| Particle colors | `COLS` |
| Particle count (phones / desktop) | `n=W<720?1900:3700` |
| Second at which the tree starts to bloom | `BT` |
| Terminal text | `termUpdate()` |
| Deer shape, antlers, gait | `deer()` |
| Deer behavior (intro and roaming) | `scene()` |

### 🧩 How it's made

- Pure **Canvas 2D**, about 40 KB, one file.
- Particles are pre-rendered glow sprites drawn with additive blending, plus a downscaled blur pass for the bloom.
- The deer is drawn into an offscreen canvas as a solid silhouette (tapered limbs, 2-bone IK legs, a gait cycle with planted feet) and composited several times with different `shadowBlur` values to get the soft glow.
- Layout, deer size and terminal font scale for small screens.

### 📄 License

[MIT](LICENSE)

### 🙏 Credits

Author: [AniyaFujie](https://github.com/AniyaFujie) ([2857526316@qq.com](mailto:2857526316@qq.com)). Contributor: 𝓕𝓸𝓻𝓰𝓮𝓽𝓶𝓮 ([2412627990@qq.com](mailto:2412627990@qq.com)). Created with AI assistance (DeepSeek, Claude).

---

## 简体中文

一个单文件的 HTML/Canvas 圣诞树动画。不依赖任何框架，不需要构建，直接打开 `index.html` 就能看。

### ✨ 动画流程

1. **开机序列**：先是 2 秒的 `Loading...`，接着是模拟 Linux 的启动日志，然后终端里敲出 `python3 tree.py`。
2. **小鹿登场**：一只柔和发光的白色小鹿（没有轮廓线）从左边走来，低头触碰地面，触点处荡开光波，迸出一簇光点。
3. **圣诞树盛开**：小鹿后退的同时，约 3960 颗光点从星盘中旋转升起，逐层收拢成树，最后点亮树顶的星星。终端日志（`disc()` → `gather()` → `star()`）同步播报进度。
4. **自由活动**：树完成后，小鹿开始随机活动：散步、低头吃草、昂首望天，或者安静站着。
5. 背景有飘落的雪花、流动的极光和柔和的光晕。

### 🎮 操作

- **拖动**：旋转圣诞树
- **轻点**：重新播放整段动画

支持电脑和手机（竖屏、横屏都可以）。

### 🚀 运行

用任意现代浏览器打开 `index.html` 即可。也可以在本地起一个服务：

```bash
python3 -m http.server 8000
# 然后访问 http://localhost:8000
```

### 🌐 用 GitHub Pages 部署

`Settings` → `Pages` → Source 选 **Deploy from a branch** → Branch 选 `main` / `(root)` → `Save`。
稍等一两分钟，网站就会出现在 `https://你的用户名.github.io/christmas-tree/`。

### 🛠 自定义

所有代码都在 `index.html` 里，常改的位置：

| 想改什么 | 在哪里改 |
|---|---|
| 光点颜色 | `COLS` |
| 光点数量（手机 / 电脑） | `n=W<720?1900:3700` |
| 圣诞树开始盛开的时间（秒） | `BT` |
| 终端里的文字 | `termUpdate()` |
| 小鹿的外形、鹿角、步态 | `deer()` |
| 小鹿的行为（开场和随机活动） | `scene()` |

### 🧩 实现方式

- 纯 **Canvas 2D**，约 40 KB，单文件。
- 光点是预先渲染好的发光贴图，用叠加混合绘制，再加一层缩小后的模糊来做光晕。
- 小鹿先画在离屏画布上，作为一整块实心剪影（渐细的四肢、两段式 IK 腿、落脚稳定的步态循环），再用不同的 `shadowBlur` 叠加多次，得到柔和的发光效果。
- 布局、小鹿大小和终端字号都会按小屏幕自动调整。

### 📄 许可证

[MIT](LICENSE)

### 🙏 致谢

作者 [AniyaFujie](https://github.com/AniyaFujie)（[2857526316@qq.com](mailto:2857526316@qq.com)）；贡献者 𝓕𝓸𝓻𝓰𝓮𝓽𝓶𝓮（[2412627990@qq.com](mailto:2412627990@qq.com)）。
