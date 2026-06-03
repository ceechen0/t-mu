# tmui xSteps 组件改造记录

## 背景

tmui `x-steps` / `x-steps-item` 步骤条组件原生不支持控制步骤间线条长短，图标大小虽有 `iconSize` prop 但默认值偏小，无法满足退租查验工单详情页的 UI 要求。

需要实现：
1. 图标放大（14px → 20px）
2. 步骤间线条缩短（通过新增 `linePadding` prop）

## 改造文件清单

| 文件 | 改动类型 |
|------|----------|
| `uni_modules/tmx-ui/components/x-steps/x-steps.uvue` | 新增 `linePadding` prop + provide |
| `uni_modules/tmx-ui/components/x-steps-item/x-steps-item.uvue` | 新增 `linePadding` prop + inject + computed + 模板绑定 |
| `pages/rent-check-out/rent-check-out-detail.uvue` | 使用新 prop，调整图标和线条参数 |

## 改造详情

### 1. x-steps.uvue — 新增 linePadding prop

**新增 prop 定义：**

```js
// props 中新增
linePadding: {
  type: String,
  default: "5"   // 默认 5px，与原始 CSS padding 一致
},
```

**provide 传递：**

```js
provide() {
  return {
    // ...原有 provide 项
    xsetpslinePadding: this.linePadding,  // 新增
  }
},
```

### 2. x-steps-item.uvue — 接收并应用 linePadding

**类型定义新增：**

```ts
type xStepsItemPropsType = {
  // ...原有字段
  /** 图标两侧线条内缩间距，空值时取父级 */
  linePadding : string,
}
```

**withDefaults 新增默认值：**

```ts
const props = withDefaults(defineProps<xStepsItemPropsType>(), {
  // ...原有默认值
  linePadding: "",
})
```

**inject 接收父级值：**

```ts
const xsetpslinePadding = inject<string>('xsetpslinePadding', '5')
```

**computed 计算最终值（优先自身 prop，其次父级 inject）：**

```ts
const _linePadding = computed(() : string => {
  if (props.linePadding != "") return checkIsCssUnit(props.linePadding, xConfig.unit)
  return checkIsCssUnit(xsetpslinePadding, xConfig.unit)
})
```

**模板应用到图标容器：**

```html
<!-- 改动前 -->
<view class="xStepsItemH_border_h">

<!-- 改动后 -->
<view class="xStepsItemH_border_h" :style="{paddingLeft:_linePadding,paddingRight:_linePadding}">
```

### 3. rent-check-out-detail.uvue — 调整参数

```ts
// 改动前
const stepIconSize = '28'

// 改动后
const stepIconSize = '40'       // 图标放大
const stepLinePadding = '24'    // 新增：线条缩短
```

模板绑定：

```html
<x-steps
  :icon-size="stepIconSize"
  :label-size="stepLabelSize"
  :line-padding="stepLinePadding"
  :disabled="true"
>
```

## 原理说明

步骤条横向布局结构：

```
|--- 左线段 (flex:1) ---|--- 图标 (padding) ---|--- 右线段 (flex:1) ---|
```

- 左右线段 CSS 为 `flex: 1`，自动填充剩余空间
- 图标容器原 CSS `padding: 0 5px`
- `linePadding` 动态替换图标容器的 `paddingLeft` / `paddingRight`
- padding 越大 → 图标占位越宽 → 两侧线段越短

## 新增 API 参考

| Prop | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `linePadding` | String | `"5"` | 图标两侧线条内缩间距，支持 CSS 单位（px/rpx/% 等），值越大线条越短 |

支持在 `x-steps` 父级统一设置，也可在 `x-steps-item` 子级单独覆盖。

## 升级注意事项

改动位于 `uni_modules/tmx-ui/` 目录内，属于对第三方库的本地修改。**tmui 版本升级时会被覆盖**，需重新合并以下改动：

1. `x-steps.uvue` props 新增 `linePadding`，provide 新增 `xsetpslinePadding`
2. `x-steps-item.uvue` props 新增 `linePadding`，inject 新增 `xsetpslinePadding`，新增 `_linePadding` computed，模板 `.xStepsItemH_border_h` 绑定 style

建议在升级 tmui 后对照本文档重新 apply。
