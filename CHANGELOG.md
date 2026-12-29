# Changelog

## 0.2.19 (2026-12-29)

- 扩展兼容范围，新增 Cordis 4.3.1-alpha.1、DSH 0.4.1-alpha.1。
- Add Cordis 4.3.1-alpha.1, DSH 0.4.1-alpha.1 to the supported version ranges.

## 0.2.18 (2026-12-26)

- 兼容目标：DSH 0.4.0-rc.1。保留已有版本范围，验证待完成。
- Compatibility target: DSH 0.4.0-rc.1. Existing version ranges remain; validation is pending.

## 0.2.17 (2026-12-26)

- 安装清单增加对 DSH 0.4.0-alpha.2、Cordis 4.2.2-alpha.4 的支持，原有版本范围保持不变。
- The manifest adds support for DSH 0.4.0-alpha.2, Cordis 4.2.2-alpha.4 and retains the previous version ranges.

## 0.2.16 (2026-12-23)

- 插件安装清单新增 Cordis 4.2.2-alpha.3，保留原版本范围。
- The plugin manifest now accepts Cordis 4.2.2-alpha.3. Previous version ranges remain in the manifest.

## 0.2.15 (2026-12-23)

- 插件安装清单新增 DSH 0.4.0-alpha.1、Cordis 4.2.2-alpha.1、React 19.3.1，保留原版本范围。
- The plugin manifest now accepts DSH 0.4.0-alpha.1, Cordis 4.2.2-alpha.1, React 19.3.1. Previous version ranges remain in the manifest.

## 0.2.14 (2026-12-15)

- 窄屏抽屉打开时屏蔽遮罩下聊天区的点击并隐藏菜单按钮，官方侧栏收起后同步关闭本地抽屉状态；只把覆盖大部分外壳的对话框当作设置页，避免侧栏内小弹窗撑满全屏。
- Block the conversation under the compact drawer scrim, hide the menu button while the drawer is open, mirror the official sidebar collapse into local drawer state, and treat only a nearly shell-wide dialog as the settings surface.

## 0.2.13 (2026-11-07)

- 识别官方侧栏遮罩，避免窄屏切换后隐藏聊天和项目媒体库。
- Exclude the official drawer backdrop when identifying shell columns and clear stale column annotations after viewport changes.

## 0.2.12 (2026-11-01)

- 限制移动导航抽屉宽度并让侧栏内容填满，消除宽窗口中的空白。
- Cap the compact navigation drawer width and fill it with the sidebar content.

## 0.2.11 (2026-10-07)

- 缩小图标绘制内容约三分之一，增加方框内的留白。
- Reduce icon artwork by one third with a centered, padded viewBox.

## 0.2.10 (2026-10-07)

- 为插件列表提供中英文名称与说明，并发布独立的 SVG 图标。
- Publish English and Chinese plugin display metadata and a dedicated SVG icon.
