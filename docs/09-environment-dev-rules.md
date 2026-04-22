### 14. 环境开发铁律

#### 核心原则
1. **坚守技术栈边界**: 本项目基于 **Vue 3 + Vite + uni-app** 技术栈，**绝对禁止** 引入 Webpack 或任何 Webpack 相关依赖
2. **禁止无效重装**: 禁止在遇到环境问题时盲目删除 `node_modules` 和重新安装所有依赖
3. **优先版本检查**: 遇到构建环境报错时，**第一优先级** 检查 `@dcloudio` 相关依赖版本是否对齐
4. **缓存优先清理**: 第二优先级检查 `.vite` 缓存目录问题

#### 具体规范

##### 禁止操作 (严禁执行)
- ❌ **禁止** 安装 `webpack`、`webpack-cli` 或任何 Webpack 相关包
- ❌ **禁止** 删除整个 `node_modules` 目录重装依赖
- ❌ **禁止** 删除 `package-lock.json` 重新生成
- ❌ **禁止** 根据错误提示盲目安装缺失模块
- ❌ **禁止** 在没有充分分析的情况下修改核心配置
- ❌ **禁止** 在 PowerShell 中使用 Linux 语法（如 `rm -rf`、`ls -la` 等）
- ❌ **禁止** 无必要地检查安装包状态（除非明确需要验证特定依赖）

##### 必须操作 (优先执行)
- ✅ **必须** 先检查 `package.json` 中所有 `@dcloudio/*` 包的版本号是否完全一致
- ✅ **必须** 检查 `node_modules/.vite` 缓存目录，必要时清理
- ✅ **必须** 验证特定依赖包是否在 `node_modules` 中正确安装
- ✅ **必须** 分析错误堆栈，确定问题根源再采取行动
- ✅ **必须** 将解决方案记录在 DEVELOPMENT.md 中供后续参考

##### Shell 环境与命令规范
1. **PowerShell 专用命令**:
   - 清理目录：`Remove-Item -Recurse -Force 目录路径`
   - 删除文件：`Remove-Item -Force 文件路径`
   - 检查文件：`Test-Path 路径`
   - 列出目录：`Get-ChildItem` 或 `ls`（如果已配置别名）

2. **禁止使用 Linux 语法**:
   - ❌ `rm -rf node_modules` （错误）
   - ✅ `Remove-Item -Recurse -Force node_modules` （正确）
   - ❌ `ls -la` （可能错误，取决于别名配置）
   - ✅ `Get-ChildItem` 或 `dir` （正确）

3. **包检查限制**:
   - 禁止运行 `npm ls`、`npm outdated` 等无明确目的的包检查命令
   - 仅在以下情况允许检查包：
     - 验证特定依赖是否安装
     - 确认 `@dcloudio` 包版本一致性
     - 排查明确的依赖相关错误
   - 禁止"预防性"或"例行"的包状态检查

##### 包版本管理铁律
1. **@dcloudio 包必须版本对齐**: 所有 `@dcloudio/uni-cli-*` 和 `@dcloudio/vite-plugin-uni` 必须使用完全相同的版本号
2. **版本格式规范**: 版本号必须精确匹配，示例：
   ```json
   "@dcloudio/uni-cli-i18n": "^2.0.2-5000420260318002",
   "@dcloudio/uni-cli-shared": "^2.0.2-5000420260318002",
   "@dcloudio/uni-cli-utils": "^3.0.0-5000420260318001",
   "@dcloudio/vite-plugin-uni": "^3.0.0-5000420260318001"
   ```
3. **版本不匹配处理流程**:
   - 步骤1: 检查 `package.json` 中版本号
   - 步骤2: 检查 `package-lock.json` 中实际安装版本
   - 步骤3: 只更新 `@dcloudio` 相关包：`npm update @dcloudio/uni-cli-i18n @dcloudio/uni-cli-shared @dcloudio/uni-cli-utils @dcloudio/vite-plugin-uni`
   - 步骤4: 验证版本一致性

##### 构建问题排查流程
1. **第一步**: 检查 `@dcloudio` 包版本一致性
2. **第二步**: 清理 Vite 缓存：`rm -rf .vite` 或删除 `node_modules/.vite` 目录
3. **第三步**: 检查特定缺失依赖是否安装
4. **第四步**: 分析错误堆栈，确定根源
5. **第五步**: 记录问题原因和解决方案到 DEVELOPMENT.md

##### 错误示例与处理
**错误**: `Cannot find module 'webpack'`
- **原因**: `@dcloudio/uni-cli-shared` 版本不匹配或损坏
- **处理**:
  1. 检查 `@dcloudio` 包版本是否一致
  2. 只重新安装 `@dcloudio` 相关包：`npm install @dcloudio/uni-cli-shared@版本号`
  3. 清理 Vite 缓存
  4. **绝对不要** 安装 `webpack` 包

**错误**: `Failed to resolve import "vue-turnstile"`
- **原因**: 依赖未正确安装或 Vite 预构建问题
- **处理**:
  1. 检查 `node_modules/vue-turnstile` 是否存在
  2. 在 `vite.config.js` 的 `optimizeDeps.include` 中添加 `vue-turnstile`
  3. 清理 Vite 缓存
  4. 重启开发服务器

#### 紧急情况处理
只有在以下情况才允许删除 `node_modules`:
1. **包严重损坏**: 确认是 npm 包管理器层面的损坏
2. **版本无法对齐**: 通过 `npm update` 无法解决版本冲突
3. **磁盘空间清理**: 明确需要清理磁盘空间

**即使需要删除，也必须**:
1. 先备份当前 `package-lock.json`
2. 记录删除原因和期望结果
3. 删除后立即验证版本安装正确性
4. 将整个处理过程记录到 DEVELOPMENT.md

