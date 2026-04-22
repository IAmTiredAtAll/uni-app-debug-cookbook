### 23. 2026-04-22 Notes页面崩溃问题排查（日期处理与编辑器初始化）

#### 问题现象
1. **日期处理崩溃**：Notes页面打开时直接崩溃，控制台报错 `RangeError: Invalid time value`
2. **编辑器初始化失败**：打开Notes页面时弹出错误弹框，显示"编辑器初始化失败，请刷新重试"，导致页面无法正常显示

#### 问题排查过程

##### 第一阶段：日期处理崩溃排查
1. **错误定位**：快速定位到Notes页面相关改动，发现日期处理逻辑存在缺陷
2. **代码分析**：发现以下问题代码：
   ```javascript
   const contributionsByDate = computed(() => {
       notes.value.forEach((note) => {
           if (note && note.date) {
               const dateKey = new Date(note.date).toISOString().split('T')[0];
               counts[dateKey] = (counts[dateKey] || 0) + 1;
           }
           if (!note || !note.date) return;
           // ...
       });
   });
   ```
3. **根本原因**：当本地历史数据中存在非法日期（空值、脏字符串）时，`new Date(note.date).toISOString()`会抛出`RangeError: Invalid time value`异常，导致整个页面崩溃

##### 第二阶段：编辑器初始化失败排查
1. **错误定位**：根据"编辑器初始化失败，请刷新重试"错误信息，定位到`static/editor/editor.html`文件
2. **代码分析**：发现编辑器初始化强依赖KaTeX扩展对象，但CDN加载失败或全局变量名不一致时直接抛错
3. **根本原因**：
   - 编辑器初始化时缺少必要的兼容性处理
   - KaTeX扩展加载失败导致整个编辑器初始化流程中断
   - 弹框错误信息不具体，难以快速定位问题

#### 解决方案

##### 1. 日期处理崩溃修复
**pages/Notes.vue** 中添加防崩溃兜底逻辑：

```javascript
// 新增日期合法性校验函数
const getDateKey = (value) => {
    if (!value) return null;
    const d = new Date(value);
    if (Number.isNaN(d.getTime())) return null;
    return d.toISOString().split('T')[0];
};

// 修改contributionsByDate计算逻辑
const contributionsByDate = computed(() => {
    const counts = {};
    notes.value.forEach((note) => {
        if (note && note.date) {
            const dateKey = getDateKey(note.date);
            if (dateKey) {
                counts[dateKey] = (counts[dateKey] || 0) + 1;
            }
        }
    });
    return counts;
});

// formatDate函数也添加合法性判断
const formatDate = (dateStr) => {
    if (!dateStr) return '未知日期';
    const d = new Date(dateStr);
    if (Number.isNaN(d.getTime())) return '未知日期';
    // ... 原有格式化逻辑
};
```

##### 2. 编辑器初始化失败修复
**static/editor/editor.html** 中改进编辑器初始化逻辑：

```javascript
// 兼容不同UMD全局名
const Tiptap = window.Tiptap || window.tiptap;
const StarterKit = window.StarterKit || window.tiptapStarterKit;

// KaTeX扩展改为可选加载
let KatexExtension;
try {
    KatexExtension = window.tiptapExtensionKatex || window.TiptapExtensionKatex;
} catch (e) {
    console.warn('KaTeX扩展加载失败，降级为普通Markdown编辑');
    KatexExtension = null;
}

// 核心依赖校验
if (!Tiptap || !StarterKit) {
    const errorMsg = '缺少核心依赖: ' +
        (!Tiptap ? 'Tiptap ' : '') +
        (!StarterKit ? 'StarterKit' : '');
    showError('编辑器初始化失败', errorMsg);
    throw new Error(errorMsg);
}

// 编辑器配置
const editor = new Tiptap.Editor({
    extensions: [
        StarterKit.default || StarterKit,
        // 可选加载KaTeX扩展
        ...(KatexExtension ? [KatexExtension.default || KatexExtension] : []),
        // ... 其他扩展
    ]
});

// 弹框错误信息增强
function showError(title, message) {
    // 显示具体错误信息，便于下次直接定位
}
```

#### 修复效果验证
1. **日期处理稳定性**：即使storage中存在非法日期数据，Notes页面也能正常显示，不会崩溃
2. **编辑器健壮性**：CDN加载失败时自动降级为普通Markdown编辑，不会出现初始化弹框
3. **错误信息可读性**：弹框显示具体错误原因，便于快速定位问题

#### 核心教训
1. **数据合法性校验**：所有用户数据（包括本地存储数据）必须进行合法性校验，避免脏数据导致页面崩溃
2. **第三方依赖容错**：第三方CDN资源加载必须有降级方案，不能强依赖
3. **错误信息友好性**：错误提示应包含具体原因，便于快速定位问题
4. **防御性编程**：关键路径代码必须有异常捕获和兜底逻辑

#### 预防措施
1. **数据清洗机制**：定期检查本地存储数据的合法性，自动清理无效数据
2. **依赖加载监控**：对关键第三方依赖添加加载状态监控和超时处理
3. **异常边界设计**：在组件层面添加异常边界，防止局部错误影响整个页面
4. **回归测试覆盖**：将此类问题纳入回归测试用例，确保修复持久有效

---

**最后更新**: 2026-04-22
