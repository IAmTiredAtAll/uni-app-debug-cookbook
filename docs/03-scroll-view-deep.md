# Scroll-view 深度选择器穿透 (:deep())

## 问题背景

在 uni-app 中，`<scroll-view>` 组件被编译为多层嵌套结构，这导致常规 CSS 选择器难以直接作用于内部生成的容器元素。当需要控制滚动容器的样式（如居中、宽度限制）时，必须使用 `:deep()` 穿透选择器。

## uni-app 滚动容器特殊性

`<scroll-view>` 被 uni-app 编译为以下多层嵌套结构：

```
<scroll-view class="notes-list-scroll">
  <div class="uni-scroll-view">
    <div class="uni-scroll-view-content">
      <view class="notes-grid">...</view>
    </div>
  </div>
</scroll-view>
```

## 问题现象

- 需要在 `.uni-scroll-view` 和 `.uni-scroll-view-content` 两层容器上同时设置样式
- 常规 CSS 选择器无法穿透到编译生成的内部容器
- 导致布局居中、宽度限制等样式无法生效

## 解决方案：使用 :deep() 穿透选择器

```css
/* 确保滚动内容容器居中且宽度受限 */
.notes-list-scroll :deep(.uni-scroll-view),
.notes-list-scroll :deep(.uni-scroll-view-content) {
  display: flex;
  flex-direction: column;
  align-items: center;  /* 水平居中 */
  min-height: 100%;
  width: 100%;
  max-width: 800px;  /* 限制滚动容器宽度 */
}
```

## 关键要点

1. **:deep() 的作用**：穿透 Vue 单文件组件的样式隔离，选择子组件中的元素
2. **同时控制两层容器**：必须同时为 `.uni-scroll-view` 和 `.uni-scroll-view-content` 设置样式
3. **宽度限制需求**：在滚动容器上设置 `max-width` 限制，为内部网格居中创造条件

## 预防措施

所有使用 `<scroll-view>` 的页面都应考虑 uni-app 生成的结构穿透需求，在需要控制内部容器样式时使用 `:deep()` 选择器。

## 相关文档

- [04-grid-center-failure.md](./04-grid-center-failure.md) - 网格居中问题的完整解决方案
- [07-7color-debug.md](./07-7color-debug.md) - 多色边框调试法

---

*来源：DEVELOPMENT.md - "### 21. 2026-04-09 Notes页面网格居中问题解决方案"*