# 多色边框调试法 (7-Color Border Debugging)

## 概述

多色边框调试法是一种可视化CSS布局问题的技术，通过为不同容器元素添加不同颜色的边框，快速识别容器边界、尺寸和嵌套关系。

## 调试代码示例

```css
.notes-content { border: 2px solid red !important; }
.heatmap-container { border: 2px solid blue !important; }
.heatmap-grid { border: 2px solid green !important; }
.notes-actions { border: 2px solid orange !important; }
.search-bar { border: 2px solid purple !important; }
.notes-list-scroll { border: 2px solid pink !important; }
.notes-grid { border: 2px solid brown !important; }
```

## 使用场景

1. **容器边界可视化**：快速查看每个容器的实际尺寸和位置
2. **嵌套关系分析**：通过颜色区分不同层级的容器
3. **布局问题定位**：发现意外的尺寸、间距或对齐问题
4. **响应式调试**：在不同屏幕尺寸下观察容器行为

## 实施步骤

1. **选择关键容器**：识别需要调试的布局中的关键容器元素
2. **分配颜色**：为每个容器分配独特的边框颜色，便于区分
3. **添加调试样式**：通过浏览器开发者工具或临时CSS添加边框
4. **观察分析**：观察边框显示的容器边界，识别问题
5. **移除调试代码**：解决问题后移除调试边框

## 最佳实践

1. **使用醒目颜色**：选择高对比度颜色，确保边框清晰可见
2. **临时性应用**：通过开发者工具或条件编译应用，避免提交调试代码
3. **系统化分配**：建立颜色分配逻辑（如：红色-最外层，蓝色-次外层等）
4. **结合其他工具**：与浏览器开发者工具的盒模型查看器结合使用

## 实际案例

在Notes页面网格居中问题排查中，多色边框调试法帮助发现了以下关键问题：

- `uni-scroll-view-content` 容器宽度超出预期
- `.notes-grid` 实际宽度与预期不符
- 各容器之间的嵌套关系可视化

## 注意事项

1. **边框影响布局**：边框会占用空间，可能轻微影响布局计算
2. **!important 使用**：使用 `!important` 确保调试样式覆盖现有样式
3. **生产环境移除**：确保调试代码不会进入生产环境

## 相关文档

- [04-grid-center-failure.md](./04-grid-center-failure.md) - 使用多色边框调试法解决的完整案例
- [03-scroll-view-deep.md](./03-scroll-view-deep.md) - scroll-view 深度穿透问题

---

*来源：DEVELOPMENT.md - "### 21. 2026-04-09 Notes页面网格居中问题解决方案" 中的调试技巧总结部分*