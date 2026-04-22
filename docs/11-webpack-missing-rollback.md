### 16. webpack缺失错误与单文件回滚经验教训

#### 问题背景
2026年4月1日，项目出现 `Cannot find module 'webpack'` 错误，堆栈指向 `@dcloudio/uni-cli-shared/lib/util.js:7:17`。

#### 错误现象
```
12:52:52.865 error when starting dev server:
12:52:52.865 Error: Cannot find module 'webpack'
12:52:52.865 Require stack:
12:52:52.865 - E:\code\HBuilderProjects\object-2025\Crystal\node_modules\@dcloudio\uni-cli-shared\lib\util.js
12:52:52.865 - E:\code\HBuilderProjects\object-2025\Crystal\node_modules\@dcloudio\uni-cli-shared\lib\manifest.js
12:52:52.865 - E:\code\HBuilderProjects\object-2025\Crystal\node_modules\@dcloudio\uni-cli-shared\lib\index.js
12:52:52.865 - E:\code\HBuilderProjects\object-2025\Crystal\node_modules\@dcloudio\vite-plugin-uni\dist\config\index.js
12:52:52.865 - E:\code\HBuilderProjects\object-2025\Crystal\node_modules\@dcloudio\vite-plugin-uni\dist\index.js
12:52:52.865 - E:\code\HBuilderProjects\object-2025\Crystal\vite.config.js
12:52:52.865 - E:\HBuilderX\HBuilderX\plugins\uniapp-cli-vite\node_modules\vite\dist\node\chunks\dep-whKeNLxG.js
```

#### 根本原因
1. **@dcloudio包版本不一致**: `@dcloudio/uni-cli-shared` 版本与 `@dcloudio/vite-plugin-uni` 等其它包不匹配
2. **错误的依赖链**: 版本不匹配导致 `@dcloudio/uni-cli-shared` 尝试引入 webpack 依赖
3. **坚守技术栈边界**: 项目基于 Vue 3 + Vite + uni-app，**绝对不需要** Webpack

#### 错误的解决方案尝试
1. ❌ 安装 webpack 依赖 - 违反技术栈边界原则
2. ❌ 删除整个 node_modules 重装 - 违反环境开发铁律
3. ❌ 版本不一致时盲目同步最新版本 - 可能导致连锁问题

#### 正确的处理流程：单文件回滚

##### 第一步：优先写入 DEVELOPMENT.md
**最高优先级**是先将问题和解决方案记录到 DEVELOPMENT.md 中，建立知识积累。

##### 第二步：查找可回滚版本
1. **检查 git 历史**:
   ```bash
   git log --oneline -- package.json
   ```
2. **寻找不含 webpack 的最近提交**:
   - 查看每个提交的 package.json 变更
   - 确认 @dcloudio 包版本对齐

##### 第三步：执行单文件回滚
**只回滚 package.json 文件**，不涉及其他文件：
```bash
# 回滚到上一个已知可用的 package.json 版本
git checkout <commit-hash> -- package.json

# 验证回滚后的 package.json
cat package.json
```

##### 第四步：验证与重启
1. **验证版本一致性**: 检查回滚后的 @dcloudio 包版本是否对齐
2. **清理缓存**: 清理 Vite 缓存目录
3. **重启服务器**: 测试开发服务器能否正常启动

#### 紧急情况处理铁律
1. **禁止动 package**: 在未记录问题和分析原因前，绝对不修改 package.json
2. **只允许单文件回滚**: 仅回滚出问题的单个文件，避免连锁影响
3. **先写文档后回滚**: 优先在 DEVELOPMENT.md 中记录，再进行回滚操作
4. **版本不一致不是最佳方案**: 版本不一致并同步不是最佳解决方案，是穷途末路

#### 经验总结
1. **问题记录优先**: 遇到环境问题，第一反应是记录到 DEVELOPMENT.md
2. **最小化回滚**: 只回滚必要的单个文件，避免大面积影响
3. **坚守技术栈**: 绝不引入 Webpack 相关依赖到 Vite 项目中
4. **版本管理严谨**: 严格保持 @dcloudio 包版本一致性

