# 重力翻转方块 / Gravity Flip Blocks

[中文](#中文) · [English](#english)

## 中文

一款带「重力翻转」机制的方块游戏：每 16 秒重力方向会随机改变，连已经落地的方块也会按新方向重新堆积。纯前端单文件实现，无需安装依赖。页面右上角可随时切换 **中文 / EN**，语言会保存在浏览器本地；也可用 `?lang=en` 或 `?lang=zh` 直接指定。

### 玩法特色

- 初始重力向下，之后每次从其余三个方向中随机切换
- 按键始终对应屏幕方向：沿重力加速、垂直重力平移、**逆重力禁用**
- 重力翻转时，已落地方块重新堆积，并再检测一次消行
- 纵向消整行、横向消整列；消行越多，粒子、震动、飘字和音效越强
- 四行消除播放原创号角旋律；背景配乐为自创循环旋律，均由 WebAudio 实时合成
- 声音三档：静音 / 仅音效 / 音效+音乐
- 本机历史高分榜，可署名，保存在浏览器 localStorage
- 支持单人模式与双人同屏；双人两侧重力独立随机，语言切换同步

### 运行

在线试玩：[https://finnfinn1f.github.io/gravity-flip-block/](https://finnfinn1f.github.io/gravity-flip-block/)（可加 `?lang=en` 直接以英文打开）

本地直接用浏览器打开：

```text
gravity-tetris/index.html
```

不需要构建、不需要服务器、不依赖任何第三方库或外部素材。

### 操作

#### 单人模式

| 按键 | 作用 |
| --- | --- |
| 方向键 / WASD | 按屏幕方向移动 |
| Z / X | 旋转 |
| 空格 | 沿重力瞬间落下 |
| P | 暂停 |
| R | 重新开始 |
| 主菜单按钮 | 返回模式选择 |

#### 双人同屏

两侧重力独立随机，按键互不干扰：

| 玩家 | 移动 | 旋转 | 瞬降 |
| --- | --- | --- | --- |
| 左侧 | WASD | Q | 空格 |
| 右侧 | 方向键 | J | Enter |

### 仓库结构

```text
.
├── index.html              # GitHub Pages 入口（跳转到游戏）
├── gravity-tetris/
    └── index.html          # 主游戏（单文件）
```

### 许可

本项目采用 [MIT License](LICENSE)，可自由使用、修改和分发，但请保留版权与许可声明。

---

## English

A block-stacking game with **flipping gravity**: every 16 seconds gravity switches to a random direction, and even the already-landed blocks restack along the new direction. Single-file front-end implementation with no dependencies. Use the **中文 / EN** button in the top-right corner to switch language at any time (saved locally in your browser), or append `?lang=en` / `?lang=zh` to the URL.

### Features

- Gravity starts pointing down, then randomly picks one of the other three directions each time
- Keys always follow **screen directions**: along gravity accelerates, perpendicular moves sideways, **moving against gravity is disabled**
- On each flip, settled blocks restack and a line-clear check runs again
- Vertical gravity clears rows; horizontal gravity clears columns. More lines = stronger particles, shake, floating text and sound
- Four-line clears play an original horn fanfare; the looping background music is also original — both synthesized in real time with WebAudio
- Three sound levels: Mute / SFX only / SFX + Music
- Local high-score board with optional player name, stored in browser localStorage
- Solo mode and local 2-player split screen; each side has independent random gravity, and language switching stays in sync

### Run

Play online: [https://finnfinn1f.github.io/gravity-flip-block/](https://finnfinn1f.github.io/gravity-flip-block/) (append `?lang=zh` to open in Chinese)

Or open locally in a browser:

```text
gravity-tetris/index.html
```

No build step, no server, no third-party libraries or external assets.

### Controls

#### Solo

| Key | Action |
| --- | --- |
| Arrow keys / WASD | Move in screen directions |
| Z / X | Rotate |
| Space | Hard drop along gravity |
| P | Pause |
| R | Restart |
| Menu button | Back to mode selection |

#### Local 2P

Both sides have independent random gravity and do not interfere with each other:

| Player | Move | Rotate | Hard drop |
| --- | --- | --- | --- |
| Left | WASD | Q | Space |
| Right | Arrow keys | J | Enter |

### Repository structure

```text
.
├── gravity-tetris/
    └── index.html    # Main game (single file)
```

### License

Released under the [MIT License](LICENSE). Free to use, modify and distribute, provided the copyright and license notice are retained.
