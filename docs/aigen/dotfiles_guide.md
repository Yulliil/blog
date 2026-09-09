# Yulliil's Artix Rice — 食用指南

> **适用日期**：2026-09-09
> **系统**：Artix Linux（s6 init） · SwayFX · Wayland
> **仓库**（四个）：
>
> | 仓库 | 地址 |
> |------|------|
> | dotfiles | <https://codeberg.org/Yulliil/My_Artix_Configuration> |
> | GTK 主题 | <https://codeberg.org/Yulliil/Materia-dark-trans-compact-wal> |
> | 壁纸脚本 | <https://codeberg.org/Yulliil/wallpaper.sh> |
> | 图标主题 | <https://codeberg.org/Yulliil/Fluent-icon-matugen> |

---

## 0 · 总览

这套 rice 的核心设计是**壁纸驱动一切配色**。换一张壁纸，matugen 从中提取 Material You 色板，一次性生成所有组件的配色文件；各组件通过 `@import`、`include`、`dofile()` 或 symlink 引用生成产物，无需手动改色。

### 配色管线覆盖范围

| 组件 | 接入方式 |
|------|----------|
| SwayFX（窗口边框色等） | `include` sway 配色文件 |
| Waybar | `@import url()` CSS 变量文件 |
| Alacritty | `import` TOML 配色文件 |
| foot | `include` INI 配色文件 |
| Rofi | `@import` rasinc 配色文件 |
| Dunst | 配色文件直出到 `dunstrc.d/` |
| swayimg | `palette` 引用 Lua 配色文件 |
| GTK3 主题（M-d-t-c-w） | `@import url()` CSS 变量文件 |
| GTK4 主题（M-d-t-c-w） | 同上 |
| libadwaita | `@import url()` CSS 变量文件 |
| Chromium（通过 GTK） | 随 GTK 主题变色 |
| Qt / Kvantum | 随 GTK 配色 |
| 图标主题（Fluent-*-matugen） | matugen 生成 SVG → symlink 引用 |

### 运行时产物路径

所有 matugen 生成的配色文件统一输出到 **`/tmp/wallpaper.sh.d/`**。

唯一的例外是 Dunst，其配色文件直出到 `~/.config/dunst/dunstrc.d/00-look.conf`。

`/tmp` 下的产物在重启后消失——这是有意为之。重启后 wallpaper.sh 会重新运行并重新生成所有产物。在 wallpaper.sh 运行之前，各组件会 fallback 到各自配置文件里内嵌的默认色值。

---

## 1 · 依赖

### 核心

| 包 | 用途 |
|----|------|
| `swayfx` | 合成器（SwayFX = Sway + 模糊/圆角/动画） |
| `waybar` | 状态栏 |
| `matugen` | Material You 配色生成 |
| `swaybg` | 静态壁纸 |
| `mpvpaper` | 视频壁纸 |
| `rofi-wayland` | 应用启动器 |
| `dunst` | 通知守护进程 |
| `gtklock` | 锁屏 |
| `alacritty` | 默认终端 |
| `foot` | 备用终端 |
| `fish` | 默认 shell |
| `pipewire` + `pipewire-pulse` + `wireplumber` | 音频 |
| `fcitx5` | 输入法框架 |
| `pcmanfm` | 文件管理器 |
| `polkit-gnome` | 权限认证代理 |
| `gnome-keyring` | 密钥管理 |

### 工具

| 包 | 用途 |
|----|------|
| `grim` | 截图 |
| `slurp` | 区域选择 |
| `brightnessctl` | 亮度控制 |
| `playerctl` | 媒体控制 |
| `ffmpeg` | 视频壁纸帧提取 |
| `swayimg` | 图片查看器 |
| `galculator` | 计算器 |

### 字体

| 字体 | 用途 |
|------|------|
| Noto Sans / Noto Sans CJK | UI 字体 |
| Source Code Pro | Rofi 字体 |
| Material Symbols | Waybar 图标字体（通过 pango `<span>` 指定） |

### 主题

| 项目 | 名称 |
|------|------|
| GTK 主题 | Materia-dark-trans-compact-wal（自制） |
| 图标主题 | Fluent-dark-matugen / Fluent-light-matugen（自制） |
| 光标主题 | lingmo-dark 20px |

---

## 2 · 安装

### 2.1 克隆仓库

```bash
# dotfiles
git clone https://codeberg.org/Yulliil/My_Artix_Configuration.git ~/.config-rice

# GTK 主题
git clone https://codeberg.org/Yulliil/Materia-dark-trans-compact-wal.git

# 壁纸脚本
git clone https://codeberg.org/Yulliil/wallpaper.sh.git ~/Projects/wallpaper

# 图标主题
git clone https://codeberg.org/Yulliil/Fluent-icon-matugen.git
```

### 2.2 部署 dotfiles

将 `~/.config-rice` 下的各目录部署到 `~/.config/` 对应位置：

```
~/.config-rice/sway/       →  ~/.config/sway/
~/.config-rice/alacritty/  →  ~/.config/alacritty/
~/.config-rice/foot/       →  ~/.config/foot/
~/.config-rice/rofi/       →  ~/.config/rofi/
~/.config-rice/dunst/      →  ~/.config/dunst/
~/.config-rice/swayimg/    →  ~/.config/swayimg/
~/.config-rice/waybar/     →  （不需要，waybar 由 sway/config 指定路径启动）
~/.config-rice/fish/       →  ~/.config/fish/
~/.config-rice/wal/        →  ~/.config/wal/
```

可以 symlink 也可以直接拷贝。waybar 的配置和样式文件在 `sway/` 目录下（`waybar_config_material_symbols_sim.jsonc` 和 `waybar_style.css`），通过 sway config 里的 `exec waybar -c ... -s ...` 指定路径启动。

### 2.3 安装 GTK 主题

GTK 主题包含两个变体：

| 变体 | 用途 |
|------|------|
| `Materia-dark-trans-compact-wal` | 正式主题（透明背景 + 动态配色） |
| `Materia-dark-trans-compact-wal-alt` | 中间态（wallpaper.sh 换色时临时切到此主题触发 GTK 热重载，再切回正式主题） |

**GTK3**：将两个变体目录复制到 `/usr/share/themes/`：

```bash
sudo cp -r Materia-dark-trans-compact-wal /usr/share/themes/
sudo cp -r Materia-dark-trans-compact-wal-alt /usr/share/themes/
```

**GTK4**：GTK4 主题文件（`gtk-4.0/` 目录）同样在两个变体下，安装路径为 `/usr/share/Materia-dark-trans-compact-wal/gtk-4.0/` 和 `/usr/share/Materia-dark-trans-compact-wal-alt/gtk-4.0/`。

**libadwaita**：仓库根目录的 `libadwaita.css` 需要链接到用户配置目录：

```bash
ln -sf /path/to/Materia-dark-trans-compact-wal/libadwaita.css ~/.config/gtk-4.0/gtk.css
```

libadwaita.css 内部通过 `@import url("/tmp/wallpaper.sh.d/Materia-dark-trans-compact-wal-color.css")` 引用 matugen 生成的色值文件，并将 Material You 色板映射到 libadwaita 的语义变量（`window_bg_color`、`accent_color` 等）。

### 2.4 安装图标主题

图标仓库包含三个主题：

| 主题 | 用途 |
|------|------|
| `Fluent-dark-matugen` | 深色图标主题，主题色由 matugen 动态生成 |
| `Fluent-light-matugen` | 浅色图标主题，与 dark 共享同一份动态色图标 |
| `Fluent-blank` | 中间态（主题色替换为透明，与 M-d-t-c-w-alt 的角色相同） |

将三个主题目录复制到系统图标目录：

```bash
sudo cp -r Fluent-dark-matugen /usr/share/icons/
sudo cp -r Fluent-light-matugen /usr/share/icons/
sudo cp -r Fluent-blank /usr/share/icons/
```

图标主题中 `scalable/places/` 下涉及主题色的 SVG 是 symlink，指向 `/tmp/wallpaper.sh.d/Fluent-dark-matugen/` 下的 matugen 生成产物。其余图标是独立的常规 SVG 文件。

`Inherits=hicolor`——未覆盖的图标 fallback 到 hicolor。

### 2.5 配置 wallpaper.sh

1. **`custom.sh`**：在 `~/Projects/wallpaper/` 下创建 `custom.sh`，用于覆盖默认变量：

   ```bash
   icon_dark=Fluent-dark-matugen
   icon_light=Fluent-light-matugen
   opacity_dark=0.7
   opacity_light=0.5
   ```

   wallpaper.sh 在启动时会 `source custom.sh`（如果存在），custom.sh 不在仓库中跟踪。

2. **`matugen.toml`**：matugen 配置文件，定义所有模板的输入路径和输出路径。目前约 **40+ 条目**，涵盖终端配色、GTK 色值、Rofi 配色、Dunst 配色、swayimg 配色，以及图标 SVG 模板。所有输出路径统一指向 `/tmp/wallpaper.sh.d/`（Dunst 除外）。

3. **壁纸目录**：准备壁纸目录，例如 `~/Pictures/wallpaper/cycle/`，放入 png/jpg/jpeg/mp4/mkv 文件。

---

## 3 · 使用

### 3.1 启动

Sway 配置中会自动执行 wallpaper.sh：

```
exec ~/Projects/wallpaper/wallpaper.sh ~/Pictures/wallpaper/cycle/
```

这行命令在 Sway 启动时从指定目录随机选一张壁纸，运行 matugen 生成全部配色文件，设置壁纸，然后通过 gsettings 设置 GTK 主题和图标主题。

### 3.2 换壁纸

手动执行即可换壁纸并刷新全部配色：

```bash
# 深色模式，从目录随机选
~/Projects/wallpaper/wallpaper.sh ~/Pictures/wallpaper/cycle/

# 深色模式，指定图片
~/Projects/wallpaper/wallpaper.sh ~/Pictures/wallpaper/specific.png

# 浅色模式
~/Projects/wallpaper/wallpaper.sh -l ~/Pictures/wallpaper/cycle/
```

支持的格式：png、jpg、jpeg、mp4、mkv。视频壁纸会先用 ffmpeg 提取一帧用于配色生成，然后用 mpvpaper 播放。

### 3.3 wallpaper.sh 工作流程

```
用户执行 wallpaper.sh <壁纸路径>
    │
    ├── 切换 GTK 主题到 alt（触发热重载，清除旧色缓存）
    ├── 清理旧壁纸进程
    ├── 运行 matugen，一次性生成所有配色文件到 /tmp/wallpaper.sh.d/
    │     ├── 终端配色（alacritty、foot）
    │     ├── GTK 色值 CSS
    │     ├── Waybar 色值 CSS
    │     ├── Sway 色值
    │     ├── Rofi 配色
    │     ├── Dunst 配色 → ~/.config/dunst/dunstrc.d/
    │     ├── swayimg 配色
    │     └── 图标 SVG（~40 个模板）
    ├── 设置壁纸（swaybg / mpvpaper）
    ├── gsettings 设置 color-scheme（prefer-dark / prefer-light）
    ├── gsettings 设置 icon-theme
    ├── gsettings 切换 GTK 主题回正式主题（触发热重载，加载新色）
    └── 执行 wallpaper-reload.sh（重启 dunst 等需要 reload 的组件）
```

alt 主题 ↔ 正式主题的来回切换是 **GTK3 热重载的关键机制**：GTK3 不会在同一个主题名下重新加载 CSS，必须先切到另一个主题再切回来。alt 主题（以及图标的 Fluent-blank）承担的就是这个中间态角色。

---

## 4 · 组件配置详解

### 4.1 SwayFX

**窗口布局**：
- `gaps inner 1` — 窗口之间间距 1px
- `gaps bottom/left/right 4` — 窗口与屏幕边缘间距 4px（加上 inner 的 1px，实际距屏 5px）
- `default_border pixel 0` — 无窗口边框
- `default_floating_border pixel 0` — 浮动窗口也无边框

**视觉效果**（`swayfx_config`）：
- 模糊：`blur_passes 3`、`blur_radius 10`
- 动画：`animation_duration_ms 250`
- 圆角：`corner_radius 0`（直角）
- 特定层效果：rofi 启用 blur + shadows，通知层启用 blur + xray，Firefox 禁用 blur

**锁屏**：`$mod+l` → gtklock

**常用快捷键**：

| 快捷键 | 功能 |
|--------|------|
| `$mod+Return` | 打开 Alacritty（fish） |
| `$mod+Shift+Return` | 打开浮动 Alacritty |
| `$mod+r` | Rofi 启动器 |
| `$mod+e` | PCManFM 文件管理器 |
| `$mod+q` | 关闭窗口 |
| `$mod+l` | 锁屏（gtklock） |
| `$mod+b` | 切换 Waybar 可见性 |
| `$mod+p` | 全屏截图 |
| `$mod+Shift+p` | 区域截图（脚本） |
| `$mod+Ctrl+p` | slurp 选区截图 |
| `$mod+wasd` | 焦点移动 |
| `$mod+Shift+wasd` | 窗口移动 |
| `$mod+z` | 进入 resize 模式 |

### 4.2 Waybar

**配置文件**：`sway/waybar_config_material_symbols_sim.jsonc`

**布局**：

```
[左侧]  workspaces | mode | scratchpad | window
[右侧]  cpu  memory  sound  network  power-profiles  battery  tray  time
```

- cpu 和 memory 带文本数据
- time 是文本
- 其余模块为 icon-only
- 图标字体通过 pango markup（`<span>`）指定为 **Material Symbols**

**样式**（`sway/waybar_style.css`）：
- 直角一体化条
- 距屏幕边缘 5px（`margin-top: 5px; margin-left/right: 5px`）
- 距窗口 1px（由 sway gaps 控制）
- 背景色 `@background`（来自 matugen 色值）
- **空工作区时 opacity 变为 0**（`window#waybar.empty { opacity: 0; }`）
- 托盘区域有圆角背景（`border-radius: 20px`）
- 当前工作区指示器为顶部 3px 横线（`box-shadow: inset 0 3px 0 0 @primary`）
- 配色通过 `@import url("/tmp/wallpaper.sh.d/Materia-dark-trans-compact-wal-color.css")` 引入

### 4.3 GTK 主题（Materia-dark-trans-compact-wal）

**设计**：Material Design 风格，透明背景，紧凑间距，动态配色。

**GTK3**（`/usr/share/themes/M-d-t-c-w/gtk-3.0/gtk.css`）：
- 内嵌 `colors-fallback.css` 提供默认色值
- `@import url("/tmp/wallpaper.sh.d/Materia-dark-trans-compact-wal-color.css")` 引入 matugen 色值（覆盖 fallback）
- 文本色使用 `@on_surface`（Material You 语义色）
- 支持 `:backdrop` 状态渐变（`transition: background-color 0.25s`）

**GTK4**（`/usr/share/M-d-t-c-w/gtk-4.0/gtk.css`）：
- 结构与 GTK3 类似，使用同一套色值变量
- 文本色同样使用 `@on_surface`

**libadwaita**（`~/.config/gtk-4.0/gtk.css` → 链接到仓库的 `libadwaita.css`）：
- 将 matugen 色板映射到 libadwaita 语义变量
- `--window-radius: 0px`（直角窗口）
- 透明背景 + backdrop 渐变
- popover 背景 `alpha(@background_no_alpha, 0.9)`

**alt 主题**：GTK3 和 GTK4 均有 alt 变体，用于热重载中间态。

### 4.4 图标主题（Fluent-*-matugen）

基于 Fluent 图标主题，将文件夹等 places 类图标的主题色（原 `#198ee6`）替换为 matugen 生成的 Material You 主色。

- **Fluent-dark-matugen**：深色模式图标
- **Fluent-light-matugen**：浅色模式图标（主题色部分与 dark 共享同一份生成产物）
- **Fluent-blank**：主题色替换为 `#00000000`（透明），用于热重载中间态

matugen 生成的 SVG 输出到 `/tmp/wallpaper.sh.d/Fluent-dark-matugen/`，图标目录中的 symlink 指向此处。约 40 多个图标模板参与动态配色。

### 4.5 终端

**Alacritty**（默认终端）：
- 配色：`import = ["/tmp/wallpaper.sh.d/colors-alacritty.toml"]`
- `live_config_reload = true`

**foot**（备用终端）：
- 配色：`include=/tmp/wallpaper.sh.d/colors-foot.ini`

### 4.6 Rofi

- 配色：`@import "/tmp/wallpaper.sh.d/rofi-colors.rasinc"`
- 内嵌 fallback 色值（`color-bg`、`color-fg`、`selected-bg`）
- 字体：Source Code Pro 12
- 单列 12 行，带滚动条

### 4.7 Dunst

- 配色文件直出到 `~/.config/dunst/dunstrc.d/00-look.conf`
- wallpaper-reload.sh 会在换壁纸后重启 dunst 以加载新配色

### 4.8 swayimg

- 配色：`palette = "/tmp/wallpaper.sh.d/swayimg-colors.lua"`
- 内嵌 fallback 色值（`bg_color`、`fg_color`、`accent_color`）

---

## 5 · 已知硬编码

| 位置 | 内容 | 说明 |
|------|------|------|
| `wallpaper.sh` | `mpvpaper ... eDP-1` | 视频壁纸输出固定为 eDP-1，多显示器需修改 |
| `sway/config` | `output eDP-1 scale 1` | 显示器配置固定为 eDP-1 |
| `sway/config` | `seat seat0 xcursor_theme lingmo-dark 20` | 光标主题硬编码 |

---

## 6 · 架构图

```
~/Pictures/wallpaper/
        │
        ▼
  wallpaper.sh ──── custom.sh（图标主题名、透明度等覆盖）
        │
        ├── matugen image <壁纸> --config matugen.toml
        │        │
        │        ▼
        │   /tmp/wallpaper.sh.d/
        │        ├── colors-alacritty.toml ←── alacritty import
        │        ├── colors-foot.ini ←──────── foot include
        │        ├── Materia-dark-trans-compact-wal-color.css
        │        │       ↑           ↑            ↑
        │        │    GTK3 css    GTK4 css    waybar css
        │        │                            libadwaita.css
        │        ├── colors-sway ←───────────── sway include
        │        ├── rofi-colors.rasinc ←────── rofi @import
        │        ├── swayimg-colors.lua ←────── swayimg palette
        │        └── Fluent-dark-matugen/
        │                ├── folder.svg
        │                ├── folder-open.svg
        │                └── ...（~40 个生成 SVG）
        │                      ↑
        │             /usr/share/icons/Fluent-*-matugen/
        │                scalable/places/ 下的 symlink
        │
        ├── ~/.config/dunst/dunstrc.d/00-look.conf ←── dunst 直出
        │
        ├── gsettings set gtk-theme / icon-theme / color-scheme
        │
        └── wallpaper-reload.sh（重启 dunst 等）
```

---

## 7 · FAQ

**Q: 重启后配色消失？**
A: 正常。`/tmp` 下的产物在重启后被清除。Sway 启动时 wallpaper.sh 会自动运行，重新生成所有产物。在 wallpaper.sh 运行完成之前，各组件使用内嵌的 fallback 色值。

**Q: 图标显示为默认 hicolor？**
A: 同上。图标 symlink 指向 `/tmp` 下的生成产物，重启后 symlink 悬空，图标 fallback 到 hicolor。wallpaper.sh 运行后恢复。

**Q: 如何切换浅色模式？**
A: `wallpaper.sh -l <壁纸路径>`。会切换 `color-scheme` 为 `prefer-light`，图标主题切为 `Fluent-light-matugen`，透明度从 0.7 调整为 0.5。

**Q: GTK 应用没有跟着变色？**
A: 检查 alt 主题是否安装。wallpaper.sh 通过 `gsettings set gtk-theme` 在正式主题和 alt 主题之间切换来触发 GTK3 热重载。如果 alt 主题缺失，切换不会生效。

**Q: libadwaita 应用没有跟着变色？**
A: 检查 `~/.config/gtk-4.0/gtk.css` 是否正确链接到仓库的 `libadwaita.css`。

**Q: 视频壁纸不工作？**
A: 需要 mpvpaper 和 ffmpeg。视频壁纸目前硬编码输出到 eDP-1，如果你的显示器标识不同需要修改 wallpaper.sh。

**Q: Waybar 看不见？**
A: 当前工作区没有窗口时 Waybar 会 opacity 变为 0（设计如此）。打开一个窗口即可显示。也可以用 `$mod+b` 手动切换显示。
