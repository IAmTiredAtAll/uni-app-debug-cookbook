### 22. 2026-04-22 新手引导点击两次问题修复（uni.reLaunch竞态与storage预写解决方案）

#### 问题现象
1. **tabbar点击需要两次**：在步骤2"认识导航"中，用户点击Notes tab后，新手引导停留在原步骤，需要再次点击才推进
2. **技能树点击需要两次**：在步骤10"点击技能树"中，用户点击技能行后，有时需要点击两次才能进入SkillTimeline页面
3. **手机端引导显示不全**：某些步骤在手机端找不到目标元素，引导卡片漂浮但无高亮区域

#### 问题排查过程
1. **数据流追踪**：确认引导状态存储于localStorage的`TOUR_STEP_KEY`，每次推进时更新
2. **时序分析**：使用控制台日志跟踪`uni.reLaunch`、`uni.redirectTo`与`setTimeout`的执行顺序
3. **组件生命周期分析**：发现H5GuideTour组件在页面跳转时被销毁重建，导致状态同步问题

#### 根本原因分析

##### 1. uni.reLaunch竞态问题（tabbar场景）
**时序链分析**：
```
0ms: 用户点击tab → capture阶段设置lock=true → 启动350ms setTimeout
0ms: 冒泡到@click → uni.reLaunch('/pages/Notes')入队
~50ms: uni-app销毁旧页面 → H5GuideTour unmount
~150ms: 新页面挂载 → H5GuideTour重新mount → watch(visible, immediate:true)
          → 从storage读取TOUR_STEP_KEY（此时还是旧值2）
~350ms: 旧组件的setTimeout触发 → 在旧闭包中next() → stepIndex+1 → 写storage
```
**关键问题**：新组件读取storage时，旧组件的`next()`尚未执行，storage中仍是旧值，导致引导"原地不动"。

##### 2. uni.redirectTo竞态问题（技能树场景）
**时序链分析**：
```
0ms: 用户点击技能行 → 触发guide:exp_clicked事件
0ms: handleStepEvent捕获事件 → 启动2000ms setTimeout
~50ms: ensureStepRouteAndTarget() → uni.redirectTo('/pages/SkillTimeline')
~100ms: 旧Dashboard组件销毁，新SkillTimeline组件挂载
~2000ms: setTimeout触发 → next() → stepIndex+1 → 写storage
```
**关键问题**：`redirectTo`先执行，新组件在`next()`写入storage前已读取旧值，依赖设备性能表现出"有时要点两次"。

##### 3. 手机端目标元素缺失
**目标元素渲染条件**：
- `[data-guide="notes-editor-pane"]`：仅在`isDesktopWorkbench=true`时渲染（手机端不渲染）
- `[data-guide="atlas-add-child-node"]`：仅在`!atlasMobileCompact`时渲染（手机紧凑模式不渲染）
- `[data-guide="atlas-crud-bar"]`：浮动条在手机紧凑模式下不渲染

#### 已验证的解决方案

##### 1. 同步预写storage机制（核心修复）
**H5GuideTour.vue - autoAdvance handler**：
```javascript
// ❗ 关键：同步预写storage，避免uni.reLaunch/uni.redirectTo把组件销毁重建时，
// 新组件watch(immediate)读到的TOUR_STEP_KEY还是旧值
const nextIdx = Math.min(capturedStepIndex + 1, steps.length - 1);
try {
    uni.setStorageSync(TOUR_STEP_KEY, nextIdx);
} catch (e) { /* storage失败不阻塞 */ }
```

**H5GuideTour.vue - handleStepEvent**：
```javascript
// ❗ 同步预写下一步的storage，避免后续next() → redirectTo销毁组件时，
// 新组件watch(immediate)读到的TOUR_STEP_KEY还是旧值
try {
    const nextIdx = Math.min(stepIndex.value + 1, steps.length - 1);
    uni.setStorageSync(TOUR_STEP_KEY, nextIdx);
} catch (e) { /* 忽略storage错误 */ }
```

##### 2. 组件销毁时清理lock（防旧setTimeout残留）
**H5GuideTour.vue - onBeforeUnmount**：
```javascript
// ❗ 组件销毁时清lock，避免旧组件的setTimeout在新组件上下文里继续推进
stepEventAdvanceLock = false;
```

##### 3. 手机端备用选择器配置
**H5GuideTour.vue - 步骤配置增强**：
```javascript
// 步骤6: 笔记编辑区（手机端备用）
{
    selector: '[data-guide="notes-editor-pane"]',
    mobileSelector: '[data-guide="notes-sample-card"]',
    desc: '看看右侧笔记编辑区...',
    mobileDesc: '手机端为单栏布局，笔记列表在此...'
}
// 步骤14: 新增知识节点（手机端备用）
{
    selector: '[data-guide="atlas-add-child-node"]',
    mobileSelector: '[data-guide="atlas-sidebar-toggle"]',
    mobileDesc: '手机端请点击右下角按钮打开知识图谱抽屉...'
}
```

##### 4. 默认自动推进策略优化
**H5GuideTour.vue - setupTargetAutoAdvance逻辑优化**：
```javascript
const setupTargetAutoAdvance = () => {
    // 默认启用"点目标元素自动推进"；
    // 规则：
    //   1. 步骤显式写autoAdvanceOnTargetClick: false → 禁用
    //   2. 步骤有waitForEvent → 交给事件推进，避免双触发
    //   3. 没有selector（如纯欢迎步骤）→ 无需绑定
    if (step.autoAdvanceOnTargetClick === false) return;
    if (step.waitForEvent) return;
    // ... 绑定逻辑
};
```

#### 问题解决验证

##### 修复效果对比表
| 操作场景 | 修复前行为 | 修复后行为 | 验证方法 |
|---------|-----------|-----------|----------|
| **点击Notes tab** (reLaunch) | 新组件读到旧step，停原步；再点一次才推进 | storage预写 → 新组件直接读到step+1，一次命中 | 清localStorage，从step0测试 |
| **点击技能行** (redirectTo) | 偶尔点两次（赖设备快慢） | 2s延迟里预写storage，新组件读正确step | 多次测试不同设备模拟 |
| **快速点目标+下一步** | 可能连跳 | capturedStepIndex + lock=false双保险 | 故意快速操作测试 |
| **手机端步骤** | 遮罩闪烁/无高亮 | 备用选择器正确高亮 | 手机端DevTools测试 |

##### 关键代码文件
1. **components/H5GuideTour.vue**：核心修复（约30行关键修改）
2. **utils/guideTourDom.js**：增强自动滚动目标列表
3. **pages/Login.vue**：恢复VerifyHuman跳转
4. **store/config.js**：改为.env环境变量读取机制

#### 核心教训

1. **uni-app页面跳转竞态**：`reLaunch`、`redirectTo`会销毁当前组件，新组件挂载时序与异步操作存在竞态
2. **状态存储时机**：应在用户操作瞬间同步写storage，而非异步回调中
3. **组件生命周期隔离**：旧组件的异步操作可能在新组件中错误执行，需在unmount时清理
4. **移动端条件渲染**：引导步骤需考虑不同屏幕尺寸下的元素渲染条件

#### 预防措施

1. **竞态处理规范**：所有涉及页面跳转的引导步骤，必须采用"同步预写storage"模式
2. **移动端兼容性检查**：每个引导步骤需验证手机端目标元素是否存在，配置备用选择器
3. **组件销毁清理**：组件unmount时必须清理所有pending的异步操作
4. **默认推进策略**：引导步骤默认启用点击自动推进，显式禁用需明确标注

#### 相关修复扩展

##### 环境变量安全升级
1. **配置脱敏**：store/config.js改为从.env读取敏感信息
2. **模板提交**：.env.example作为模板可提交，真实.env被.gitignore保护
3. **回退机制**：读不到环境变量时使用YOUR_XXX_HERE占位符

##### Timer页面极端尺寸适配
1. **高度断点**：针对540×720、1024×600等极端屏幕优化立方体缩放比
2. **flex收缩保护**：确保按钮不被flex布局挤没
3. **小黑板排版**：题目与选项紧凑排布，避免过大空隙

---

