# tmui xDropdownMenu 图片图标改造记录

## 背景

退租查验列表页的蓝湖稿中，筛选栏图标尺寸需要按设计稿控制：

- 下拉箭头：使用 Remix `arrow-down-s-fill` / `arrow-up-s-fill`，tmui 全局单位配置为 `rpx` 后，页面中传 `26`，视觉尺寸接近蓝湖箭头
- 更多筛选：`15px x 15px`，tmui 全局单位配置为 `rpx` 后，页面中传 `30`

tmui 原生 `x-dropdown-item` 只支持 Remix icon 名称，不能直接使用本地切图，也不能单独控制标题栏图标尺寸。为保持 `x-dropdown-menu` 的弹层、遮罩、按钮项交互能力，同时还原设计稿图标，扩展了图片图标 props，并让原有 `x-icon` 支持 `iconSize`。

## 改造文件清单

| 文件 | 改动类型 |
|------|----------|
| `uni_modules/tmx-ui/interface.uts` | `XDROPDOWN_LISTITEM_INFO_TYPE` 新增图片图标字段 |
| `uni_modules/tmx-ui/components/x-dropdown-item/x-dropdown-item.uvue` | 新增 `iconSrc` / `activeIconSrc` / `iconSize` props，并传递给父组件 |
| `uni_modules/tmx-ui/components/x-dropdown-menu/x-dropdown-menu.uvue` | 标题栏优先渲染图片图标，未配置图片时保持原 `x-icon` 行为，并透传 `iconSize` |
| `pages/rent-check-out/rent-check-out.uvue` | 下拉箭头使用放大的 Remix icon，更多筛选接入蓝湖切图 |

## 新增 props

```ts
iconSrc: string
activeIconSrc: string
iconSize: string
```

使用规则：

- `iconSrc` 非空时，未选中状态渲染 `<image>`，不渲染 `x-icon`
- `activeIconSrc` 非空时，选中状态渲染 `<image>`，不渲染 `x-icon`
- 图片尺寸由 `iconSize` 控制，裸数字会按 tmui 全局单位补成 `rpx`
- 不传图片路径时，保留原有 `icon` / `activeIcon` 行为，且 `x-icon` 字号同样由 `iconSize` 控制
- 有展开/收起状态的箭头使用 `icon` / `activeIcon`，可以正常变方向、变色

## 页面用法

```html
<x-dropdown-item
  icon="arrow-down-s-fill"
  active-icon="arrow-up-s-fill"
  :icon-size="filterDropdownIconSize"
  active-font-color="#3093FF"
/>

<x-dropdown-item
  icon=""
  active-icon=""
  icon-src="/static/icons/rent-check-out/filter.png"
  active-icon-src="/static/icons/rent-check-out/filter.png"
  :icon-size="filterMoreIconSize"
  :is-btn="true"
/>
```

## 验证

运行：

```bash
node scripts/check-rent-check-filter-layout.mjs
```

脚本会校验列表页使用本地切图、尺寸常量与蓝湖一致，并确认 tmui 扩展字段仍存在。
