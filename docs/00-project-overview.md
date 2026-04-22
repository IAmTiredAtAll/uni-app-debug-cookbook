# Crystal 开发注意事项（开发者提示：优先搜索 ### 标题理解文档结构）

本文档旨在帮助开发人员快速上手 Crystal 项目，理解项目架构、代码规范和最佳实践。

## 🏗️ 技术栈概览

- **前端框架**: Vue 3 (混合使用 Composition API 和 Options API)
- **状态管理**: Pinia (主) + 响应式对象
- **UI框架**: Uni-app 原生组件 + 自定义CSS
- **构建工具**: Vite (通过 HBuilder X)
- **图表库**: uCharts (通过 qiun-data-charts 组件)
- **移动端**: 支持 H5、小程序等跨平台部署

## 📁 项目结构

```
Crystal/
├── components/          # 全局组件
│   ├── Layout.vue      # 页面布局组件
│   ├── Report.vue      # 结晶报告组件
│   └── ...
├── pages/              # 页面组件
│   ├── Dashboard.vue   # 数据总览页
│   ├── Timer.vue       # 专注计时器
│   ├── Login.vue       # 登录页
│   └── ...
├── store/              # 状态管理
│   ├── config.js       # 环境配置
│   ├── userStore.js    # 用户状态
│   ├── useTimerStore.js # 计时器状态
│   └── ...
├── uni_modules/        # Uni-app 模块
│   └── qiun-data-charts/ # uCharts 图表组件
├── unuseing-server/    # 后端相关（测试配置）
└── unpackage/          # 构建输出目录
```

## ⚡ 核心开发原则

### 1. Uni-app Easycom 机制

**重要**: 项目使用 Uni-app 的 easycom 组件自动引入机制。`uni_modules/` 目录下的组件无需手动导入。

✅ **正确做法**:
```vue
<template>
  <!-- 直接使用标签，无需 import -->
  <qiun-data-charts
    type="radar"
    :opts="radarChartOpts"
    :chartData="radarChartUChartsData"
  />
</template>

<script>
export default {
  // 无需在 components 中注册
  // easycom 会自动处理
}
</script>
```

❌ **错误做法**:
```vue
<script>
import qiunDataCharts from '@/components/qiun-data-charts/qiun-data-charts.vue'; // ❌ 不需要
export default {
  components: { qiunDataCharts } // ❌ 不需要
}
</script>
```

### 2. 状态管理规范

#### Pinia Stores 使用
```javascript
// store/useTodoStore.js
import { defineStore } from 'pinia';

export const useTodoStore = defineStore('todo', {
  state: () => ({
    allNotes: [],
    dailyPlan: []
  }),
  getters: {
    // 计算属性命名使用名词
    activeTasks: (state) => state.allNotes.filter(note => !note.completed),
  },
  actions: {
    // 方法命名使用动词短语
    async loadData() {
      // 异步操作
    },
    addManualTodo(content) {
      // 同步操作
    }
  }
});
```

#### 响应式对象 Store (旧模式)
```javascript
// store/userStore.js
export const userStore = reactive({
  isLoggedIn: false,
  user: null,
  // 方法直接定义
  login(userData) {
    this.user = userData;
    this.isLoggedIn = true;
  }
});
```

### 3. 组件开发规范

#### 选项式 API (Options API) 组件
```vue
<script>
export default {
  data() {
    return {
      // 数据属性使用描述性名称
      currentQuestionIndex: 0,
      isDragging: false
    };
  },
  computed: {
    // 计算属性命名清晰
    currentQuestion() {
      return this.questions[this.currentQuestionIndex];
    },
    progressPercentage() {
      return (this.currentQuestionIndex / this.questions.length) * 100;
    }
  },
  methods: {
    // 方法命名使用动词
    handleButtonClick() {
      // 处理逻辑
    },
    toggleMode() {
      // 切换模式
    }
  }
};
</script>
```

#### 组合式 API (Composition API) 组件
```vue
<script setup>
import { ref, computed } from 'vue';

// 响应式状态
const count = ref(0);
const isActive = ref(false);

// 计算属性
const doubledCount = computed(() => count.value * 2);

// 方法
function increment() {
  count.value++;
}
</script>
```

### 4. 数据持久化

所有用户数据使用 Uni-app 的本地存储 API：

```javascript
// 存储数据
uni.setStorageSync('pomodoro_notes', JSON.stringify(notes));

// 读取数据
const storedNotes = uni.getStorageSync('pomodoro_notes');
if (storedNotes) {
  this.notes = JSON.parse(storedNotes);
}

// 支持的存储键名:
// - pomodoro_notes: 番茄钟笔记数据
// - app_settings: 应用设置
// - crystal_question_bank: 题库
// - dailyPomodoroData: 每日番茄钟计数
// - isLoggedIn: 登录状态
```

### 5. API 调用与错误处理

#### 环境配置
项目支持多环境部署，配置位于 `store/config.js`：

```javascript
const isDevelopment = process.env.NODE_ENV === 'development';
const DEV_API_URL = 'YOUR_API_URL_HERE'; // 请替换为你的API地址
const PROD_API_URL = ''; // 生产环境地址

export const API_CONFIG = {
  BASE_URL: isDevelopment ? DEV_API_URL : (PROD_API_URL || DEV_API_URL),
};
```

#### API 调用示例
```javascript
async function fetchData() {
  try {
    const response = await uni.request({
      url: `${API_CONFIG.BASE_URL}${API_CONFIG.ENDPOINTS.PROCESS_NOTE}`,
      method: 'POST',
      data: { note: noteContent },
      header: { 'Content-Type': 'application/json' }
    });

    if (response.statusCode === 200) {
      return response.data;
    } else {
      throw new Error(`API 错误: ${response.statusCode}`);
    }
  } catch (error) {
    console.error('API 调用失败:', error);
    // 显示用户友好的错误信息
    uni.showToast({
      title: '网络请求失败',
      icon: 'none'
    });
    throw error;
  }
}
```

### 6. 图表组件使用规范

#### uCharts 配置
```javascript
// 雷达图配置
const radarChartOpts = {
  pixelRatio: uni.getSystemInfoSync().pixelRatio, // 高清修复
  legend: { show: false },
  extra: {
    radar: {
      max: 100,
      labelShow: true,
      gridCount: 5,
      gridColor: '#f1f3f5', // 使用统一的浅色网格
      labelText: {
        fontSize: 13,
        fontWeight: 600,
        color: '#343a40'
      }
    }
  },
  padding: [5, 5, 5, 5]
};

// 数据格式
const radarChartUChartsData = {
  categories: ['逻辑', '创造', '专注', '韧性', '规划', '效率'],
  series: [{
    name: "能力均值",
    data: [85, 70, 90, 60, 75, 80],
    color: "#7B61FF" // 主题紫色
  }]
};
```

#### 图表类型支持
- `type="radar"`: 雷达图
- `type="line"`: 折线图
- `type="scatter"`: 散点图

### 7. CSS 与样式规范

#### 主题变量
项目使用 CSS 变量定义主题色：

```css
:root {
  --primary-var: #7B61FF; /* 主题紫色 */
  --text-var: #343a40;    /* 主要文字色 */
}

/* 组件中使用 */
.analysis-card-title {
  color: var(--text-var);
}

.time-period-btn.active {
  background-color: var(--primary-var);
}
```

#### 响应式设计
使用媒体查询适配不同屏幕：

```css
/* 移动端适配 */
@media (max-width: 768px) {
  .dashboard-main-layout {
    flex-direction: column;
  }

  .main-dashboard-chart {
    max-width: 350px;
    width: 100%;
  }
}

@media (max-width: 480px) {
  .dual-cards {
    flex-direction: column;
  }

  .dashboard-content {
    padding: 15px;
  }
}
```

### 8. 事件通信

#### 自定义事件
```javascript
// 发布事件
uni.$emit('pomodoroCompleted', { duration: 25, task: '学习Vue' });

// 订阅事件
uni.$on('pomodoroCompleted', (data) => {
  console.log('番茄钟完成:', data);
  // 更新状态等操作
});

// 取消订阅（在组件销毁时）
onUnmounted(() => {
  uni.$off('pomodoroCompleted');
});
```

#### 页面传参
```javascript
// 传递参数
uni.navigateTo({
  url: `/pages/SkillTimeline?skillName=${encodeURIComponent(skill.tag)}`
});

// 接收参数
onLoad(options) {
  const skillName = options.skillName;
  // 使用参数
}
```

### 9. 开发环境与构建

#### 环境区分
```bash
# 开发环境
npm run dev:h5

# 生产环境构建
npm run build:production:h5
```

#### 构建输出
生产构建输出到 `unpackage/dist/build/h5/`，部署时将此目录内容复制到 Web 服务器。

### 10. 代码质量与提交规范

#### 命名约定
- **Store 状态**: 使用名词 (`notes`, `settings`)
- **计算属性**: 使用名词或形容词 (`formattedTime`, `isRunning`)
- **方法**: 使用动词短语 (`loadNotes`, `startTimer`)
- **组件数据**: 使用描述性名称 (`currentQuestionIndex`, `dragOffset`)

#### Git 提交信息
使用约定式提交格式：

```
feat: 添加新的图表组件
fix: 修复登录状态同步问题
docs: 更新开发文档
style: 调整UI样式格式
refactor: 重构计时器逻辑
test: 添加组件测试
chore: 更新依赖包
```

#### 提交示例
```bash
git commit -m "feat: 实现知识图谱节点连接功能

- 添加节点右键菜单
- 实现节点拖拽连接
- 优化连接线可视化

Closes #123"
```

### 11. 常见问题排查

#### 图表不显示
1. 检查 `uni_modules/qiun-data-charts` 是否正确安装
2. 确认使用 easycom 机制，无手动导入
3. 验证数据格式符合 uCharts 要求
4. 检查容器高度是否设置

#### API 调用失败
1. 确认 `store/config.js` 中的环境配置
2. 检查网络连接和跨域设置
3. 验证请求参数格式
4. 查看浏览器开发者工具 Network 面板

#### 状态不更新
1. 确认使用 `reactive` 或 `ref` 包装响应式数据
2. 检查 Pinia store 是否正确导入和使用
3. 验证组件是否正确订阅状态变化

### 12. 性能优化建议

1. **组件懒加载**: 对大组件使用异步导入
2. **图片优化**: 使用适当尺寸和格式的图片
3. **代码分割**: 利用 Vite 的自动代码分割
4. **本地缓存**: 合理使用 uni.setStorageSync 减少网络请求
5. **防抖节流**: 对频繁触发的事件使用防抖节流

