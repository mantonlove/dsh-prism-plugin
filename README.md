# DSH Background — Custom Background Images & Glassmorphism

**DSH Background** lets you upload your own photos or animated GIFs as the [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) Web GUI background, choose which of them join the carousel, reorder them by dragging, then tune glassmorphism, opacity, typography, colors, and motion. Version 4.0.0 targets DSH `0.3.0-rc.2` and later `0.3.x` releases on the React 19 client runtime, and ships prebuilt in `lib/`; the npm package name is `dsh-prism-plugin`, and installing the plugin does not require a build step.

## Screenshots

| Dark workspace · photo wallpaper | Dark workspace · water wallpaper |
|---|---|
| ![Dark workspace with a photo wallpaper](assets/screens/01-main-dark-anime.jpg) | ![Dark workspace with a water wallpaper](assets/screens/02-main-dark-water.jpg) |

| Light workspace · sky wallpaper | Background studio |
|---|---|
| ![Light workspace with a sky wallpaper](assets/screens/03-main-light-sky.jpg) | ![Background tab with light and dark wallpaper playlists](assets/screens/04-panel-background.jpg) |

| Themes and presets | Materials and zone opacity |
|---|---|
| ![Theme tab with six presets](assets/screens/05-panel-theme.jpg) | ![Glass tab with three materials and six zone sliders](assets/screens/06-panel-glass.jpg) |

| Typography |
|---|
| ![Type tab with font family, size, and a live type sample](assets/screens/07-panel-type.jpg) |

## Features at a glance

| Feature | 功能 |
|---|---|
| Upload your own photos or GIFs, one or many at a time | 上传自己的照片或 GIF 动图，支持一次多选 |
| Photo, GIF, and MP4/WebM backdrops stored in IndexedDB so clips never eat the settings quota | 照片、GIF 与 MP4/WebM 视频背景；视频存 IndexedDB，不占设置配额 |
| Separate light and dark playlists that follow the appearance mode | 亮色与暗色各一套背景列表，跟随明暗模式切换 |
| Per-image carousel selection: the corner badge decides which images rotate | 每张图独立参与轮播，右下角角标决定是否轮播 |
| Unselected images recede behind blur and frost, and sharpen when picked again | 未选中的图变模糊起雾，重新选中即恢复清晰 |
| Drag thumbnails to change the carousel order | 拖动缩略图即可调整轮播顺序 |
| Fixed or timed playback with an adjustable interval | 固定单张或定时轮播，间隔可调 |
| Clear, frosted, and velvet materials with separate blur and frost controls | 清透 / 磨砂 / 毛绒三档材质，模糊与磨砂强度分别可调 |
| Six independent zone opacities: base, sidebar, cards, inputs, overlays, bubbles | 六个区域独立透明度：主背景、侧边栏、卡片、输入框、弹层、气泡 |
| Accent, backdrop, and separate light/dark text colours | 强调色、底色，以及亮色 / 暗色文字各自独立 |
| Font family and scale applied to the whole workspace | 字体族与字号，作用于整个工作区 |
| Six presets plus portable custom themes exchanged as versioned JSON | 六套预设，外加可迁移的自定义主题（带版本号的 JSON） |
| Animated aurora, spring-damped transitions, and reduced-motion support | 流光极光、弹性过渡，并跟随系统「减弱动效」 |
| Master switch, `localStorage` persistence, and cross-tab sync | 总开关、`localStorage` 持久化、跨标签页同步 |

## Install

Requires DeepSeek Harness `0.3.0-rc.2` or later in the `0.3.x` series (React 19 client runtime). Version 4.0.0 does not load on `0.2.x` hosts; stay on 3.0.3 there.

### Desktop app

Open **Settings → Plugins → Add plugin** and enter:

```text
github:mantonlove/dsh-prism-plugin
```

For local development, use `link:/absolute/path/to/dsh-prism-plugin` instead. Linked builds can be hot-applied; refresh the Web GUI if necessary.

### npm

```sh
dsh plugin --profile web add dsh-prism-plugin
```

The package is published on npm as `dsh-prism-plugin`. DSH supplies the `@deepseek-ai/*` peer packages, so install it through the DSH plugin command rather than a plain `npm install` inside another project.

You can also install straight from the repository:

```sh
dsh plugin --profile web add github:mantonlove/dsh-prism-plugin
```

Restart `dsh web` and refresh the page. Open **设置 → 通用设置 → 外观 → DSH Background** to use the theme studio. The master switch is built into the DSH Background panel.

Uninstall:

```sh
dsh plugin --profile web remove dsh-prism-plugin
```

> **Upgrading from v2?** v3 renamed the package to `dsh-prism-plugin`. Remove the old entry first: both packages declare the same `ui-prism` layer, so only one of them should be installed at a time:
>
> ```sh
> dsh plugin --profile web remove @deepseek-ai/dsh-client-ui-prism
> ```

## What’s new in v4.0.0

- **DSH 0.3.0-rc.2 compatibility:** the host changed its client runtime to React 19.3 and tightened bundle compatibility checks (`engines.dsh`, `@deepseek-ai/dsh-*` peers with prereleases included). Prism 3.0.3 still declared `0.2.x` peers, so DSH 0.3 skipped the bundle and the plugin disappeared from the installed and market lists. Version 4.0.0 declares `engines.dsh: ^0.3.0-rc.2`, moves its DSH peers and dev dependencies to `0.3.0-rc.2`, and targets `react` / `react-dom` `^19.3.1`.
- **Retired invariant companion removed:** DSH stopped loading `@deepseek-ai/dsh-invariants` and `<pkg>/invariant` entries in 0.2.0-rc.2; the empty companion and its export are gone, so the package installs cleanly on 0.3 hosts.
- **Rebuilt bundle:** `lib/client.js` is rebuilt against the 0.3.0-rc.2 client packages. Saved themes, wallpapers, and the `dsh.ui-prism.settings.v1` storage key are unchanged.

## What’s new in v3.0.3

Three things changed: the sidebar header stays put while you scroll, the collapse toggle shares the logo's line, and scrolling itself got cheaper.

- **The sidebar header holds still.** The panel list (Plugins / Plugin market / Automation / Context insight / Free search / More) and the workspace toolbar no longer scroll out of view. rc.3 routes both of them and the session list through a single scrollport and then switches the session list's own vertical scroll back off (`overflow-y: hidden`), so one wheel gesture dragged the header away — and the sessions below the fold could not be reached at all. The scroll now belongs to the session list. Replaying rc.3's own stylesheet in Chromium: a wheel burst moved the panel list from y=18 to y=−202 and the workspace toolbar from y=230 to y=10; after the change both hold their position while the list scrolls through all 120 sessions.
- **The collapse toggle moved up next to the logo.** The column used to open with a 52px strip that held nothing but the sidebar toggle, then a logo row underneath — two lines and about 34px of empty height. The strip now rides the logo row's own 60px band and the button sits at that row's trailing edge, vertically centred with the brand, so the column starts one line higher and the freed height goes to the session list.
- **New conversations no longer show an empty card.** With no session open (new project / new conversation) the host renders a blank header flagged `headerBlank`; the plugin used to wrap it in the glass card, which read as a dead rounded bar. The card now applies only to headers with content, so the blank state keeps the host's flat strip.
- **Glass blur no longer sits on scrolling content.** The frosted-overlay rule reached the sidebar's session rows and every card in the conversation, so each frame re-blurred the wallpaper under a few hundred elements. Blur now covers only surfaces that float above sharp content and appear briefly — context menus, popovers, and the settings dialog — while panels, headers, bubbles, and cards keep the same translucent fill. In a 300-row scroll test at 2× DPR, average frame time went from 21.3 ms (46.9 fps, p95 33.4 ms) to 16.7 ms (60 fps, p95 16.7 ms).
- **The aurora animates on the compositor.** It used to animate `background-position` across a full-screen gradient, repainting the viewport every frame; it now moves with `transform` and `opacity`.

The glass look is unchanged: the wallpaper layer is already pre-blurred by your blur setting, so a translucent fill over it reads the same. Only the redundant second blur is gone.

## What’s new in v3

- **npm distribution:** published on npm as `dsh-prism-plugin`, so the plugin can be installed by package name. Whether a plugin market reports download numbers depends on that platform's own statistics.
- **Package rename:** the old `@deepseek-ai/dsh-client-ui-prism` name is retired; the `ui-prism` layer id and the `dsh.ui-prism.settings.v1` storage key are unchanged, so saved themes, wallpapers, and preferences carry over.
- **Zone opacity corrected:** cards, inputs, overlays, and bubbles now use the slider value directly, so 100% is fully opaque. The settings dialog follows the overlay zone and keeps a readable floor instead of letting text sit on the wallpaper.

## What’s new in v2

- **DSH 0.2.2-rc.3 compatibility:** supports the new sidebar-glass and card token family and opens the workspace columns to the backdrop, while retaining the rc.1/rc.2 token names.
- **Six visual presets:** Night, Aurora, Crystal, Dune, Rose, and Forest apply a complete, coordinated appearance recipe.
- **Portable custom themes:** save up to 24 named looks, apply or delete them, and exchange versioned JSON theme files. Import validates every value before applying it; duplicate names receive numeric suffixes instead of overwriting an existing look.
- **Task-oriented studio:** Themes, Glass, Backdrop, and Type tabs replace the old accordion and the retired `settings.plugin.item` master card.
- **Clearer controls:** accessible switches and buttons, selected/focus/disabled states, keyboard-operated sliders, double-click slider reset, and section-level zone reset.
- **Live miniature preview:** inspect the active palette and material before changing the main interface.
- **Reworked preset and material pickers:** presets are two-column rows whose colour chip carries the backdrop, accent, and a diagonal light trace; materials reuse the same trace in sharp, diffused, and softened treatments so clear, frosted, and velvet can be compared side by side before choosing.

## Theme features

- Clear, frosted, and velvet materials; blur and global frost; six independent zone opacities for the base, sidebar, cards, inputs, overlays, and bubbles.
- Hex and color-picker controls for the accent, backdrop, and light/dark text colors.
- **Custom backgrounds, still or moving:** upload several photos, animated GIFs, or MP4/WebM clips at once into separate light/dark playlists (clips are stored in IndexedDB, play muted on a loop, and pause when the window loses focus); switch between fixed and automatic playback. The checkbox in each thumbnail's bottom-right corner decides whether that image joins the carousel (unchecked ones blur behind a frosted veil), and dragging the top-left grip changes the playback order.
- Spring-damped adjustments, font scale and family, and animated aurora.
- A master switch that restores the stock interface, persistent `localStorage` settings, cross-tab synchronization, and reduced-motion support.
- Theme exports contain appearance settings only. Wallpaper images, wallpaper playlists, and the master-switch state are never included.


## Development

Requires Node.js 22+ and pnpm 11.

```sh
pnpm install
pnpm typecheck
pnpm test
pnpm bundle
```

`pnpm bundle` builds the host modules, browser bundle, CSS modules, and declarations into `lib/`. The DSH client packages and React remain external and are supplied by the host Web GUI. Prebuilt release files are committed so source installs work without developer tooling.

[简体中文](README.zh.md) · [License](LICENSE)
