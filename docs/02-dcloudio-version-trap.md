## 🚨 @latest 标签的致命陷阱与 HBuilderX 内置编译器

### 🔍 问题重现：2026年4月1日 @dcloudio 包版本灾难

#### 错误操作序列
1. 执行 `npm i -D @dcloudio/vite-plugin-uni@latest @dcloudio/uni-cli-shared@latest ...`
2. 安装看似成功，但实际引入 **Vue2 + Webpack** 老版本
3. 运行时报错：`Cannot find module 'webpack'`

#### 根本原因分析
1. **@latest 标签的欺骗性**: DCloud 在 npm 上的 `@latest` 标签默认指向 **Vue2 + Webpack** 的稳定版（2.0.x 系列）
2. **Vue3 + Vite 版本被隐藏**: 真正的 Vue3/Vite 版本全都挂着 `alpha` 或特定时间戳标签，需要精确指定
3. **HBuilderX 内置编译器被劫持**: 项目本地安装的 @dcloudio 包会"鸠占鹊巢"，覆盖 HBuilderX 自带的完美匹配的编译核心

#### 报错日志解密
```
E:\HBuilderX\HBuilderX\plugins\uniapp-cli-vite\...
```
**关键线索**: 错误堆栈第一行指向 HBuilderX 插件目录，证明 HBuilderX 在尝试使用**自己内置的编译核心**，却被本地错误的 @dcloudio 包干扰！

