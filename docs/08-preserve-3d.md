### Timer 页 3D 立方体（CSS 透视与缩放）

专注页里的「双立方体」用 **CSS `transform-style: preserve-3d` + `perspective`** 实现。调试或改小屏布局时请遵守下面原则，避免出现表面错位、内层套不准等问题。

1. **保持深度与几何一致**  
   六个面用 `translateZ(var(--cube-z))` 等定位；**不要**在窄屏里单独把 `--cube-z` / `--cube-inner-z` 改得很小、却仍用大边长画正方形面——可视大小与真实深度比例会不一致，透视下必歪。  
   **做法**：小屏沿用与桌面同一套 `--cube-z`（例如 175px），用下面的整体缩放收体积。

2. **小屏只改「整体等比缩放」，不改 3D 变量**  
   在 `@media (max-width: 480px)` 等对 `.cube-section` 使用 `transform: scale(0.65)`（数值可按设计调），并视需要微调 `.scene` 的 `perspective` / `perspective-origin`。  
   等价于把整个 3D 场景当作一个物体缩小，**比例关系不乱**；需要再小只动 `scale`，不要去改每个面的 `translateZ`。

3. **与 2D 布局的关系**  
   `scale` 会占布局盒子的逻辑尺寸仍按未缩放算，注意 `margin-bottom`、与下方计时文字的间距；必要时用负 margin 或略减 `timer-display` 字号平衡版面。

---

