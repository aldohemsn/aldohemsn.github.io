# 账号级共享资源引用规则

本目录为 `app.aldo.fun` 旗下多个 GitHub Pages 子项目提供**可选**共享资源。共享的目标是减少重复下载和重复维护，不建立强制统一的视觉系统。

## 目录

- `fonts/v1/inter.css`：Inter 400/500/600，仅包含拉丁字符及常用符号。
- `fonts/v1/noto-serif-sc.css`：Noto Serif SC 400/700，含中文 CJK 字形，体积较大。
- `fonts/v1/LICENSES/`：字体许可证及来源说明。
- `styles/v1/tokens.css`：可选设计变量，仅声明 CSS 自定义属性，不直接修改任何 HTML 元素。

## 基本原则

1. **按需引用，不强制统一。** 每个子项目根据内容、性能和离线要求自行决定。
2. **字体二进制可共享，应用样式应独立。** 组件、布局、动画、响应式规则和项目主题留在各自仓库。
3. **使用版本化绝对路径。** 已发布的 `v1` 视为不可破坏版本；不兼容调整新建 `v2`，不得原地改变字体含义、字重或变量语义。
4. **禁止直接引用未版本化路径。** 不使用 `/assets/fonts/fonts.css`、`/assets/styles/global.css` 等易产生隐式升级的地址。
5. **共享资源不得成为下载包的隐性依赖。** 需要独立部署、内网运行或完全离线的交付包，应把实际使用的资源复制到项目包内并改为相对路径。
6. **项目专属资源留在项目内。** PWA 图标、manifest、Service Worker、项目图片、脚本和组件 CSS 不放入本目录。
7. **新增字体前先核实许可证和来源。** 字体文件必须与许可证、来源说明同时提交。

## 推荐引用方式

一般界面仅需 Inter：

```html
<link rel="stylesheet" href="/assets/fonts/v1/inter.css">
```

确实需要中文衬线字体时再加载 Noto Serif SC：

```html
<link rel="stylesheet" href="/assets/fonts/v1/noto-serif-sc.css">
```

选择共享设计变量：

```html
<link rel="stylesheet" href="/assets/styles/v1/tokens.css">
```

项目 CSS 仍需明确应用字体：

```css
body {
  font-family: var(--aldo-font-ui);
}

.long-form-reading {
  font-family: var(--aldo-font-reading);
}
```

不要把两个字体样式表合并为全站默认文件。Noto Serif SC 的中文文件每个字重约 1.5 MB，应只在排版收益明确时加载。

## PWA 与离线规则

- 共享路径适合 `app.aldo.fun` 和 `aldohemsn.github.io` 下的在线项目，浏览器可跨子项目复用同一 URL 的缓存。
- 需要首次加载后离线运行的 PWA，可以把选定的共享 URL加入 Service Worker 缓存；更新缓存清单时同步更新缓存版本。
- Service Worker 不应因一个可选字体下载失败而使全部核心资源安装失败。可选字体宜与核心壳资源分开缓存。
- 面向第三方的静态下载包必须自带字体，不能依赖本账号的共享目录。

## 当前项目决策

`work-break-timer` 属于轻量工具：中文正文继续使用系统字体即可；如需改善数字和拉丁界面，可选择 Inter 400/600。当前不建议为该工具加载 Noto Serif SC CJK 文件。

## 变更流程

新增或升级资源时：

1. 核实来源、格式、体积和许可证；
2. 删除重复或未被样式表引用的文件；
3. 保持旧版本可用；
4. 新建版本目录并更新本说明；
5. 只在明确受益的子项目中升级引用。
