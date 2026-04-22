### 15. 缓存清理规范

#### 清理原则
1. **缓存优先原则**: 遇到构建环境问题时，优先清理 Vite 缓存，避免检查依赖
2. **最小化操作**: 只清理必要的缓存目录，不执行无关操作
3. **PowerShell专用**: 必须使用正确的 PowerShell 语法，禁止使用 Linux 命令

#### 标准清理操作

##### Vite 缓存清理
```powershell
# 检查 Vite 缓存目录是否存在
Test-Path node_modules\.vite

# 如果存在则删除（单行命令）
Remove-Item -Recurse -Force node_modules\.vite -ErrorAction SilentlyContinue
```

##### 完整清理脚本（保存为 clean-vite-cache.ps1）
```powershell
# clean-vite-cache.ps1
Write-Host "清理 Vite 缓存..." -ForegroundColor Cyan

# 清理 Vite 缓存
$viteCache = "node_modules\.vite"
if (Test-Path $viteCache) {
    Remove-Item -Recurse -Force $viteCache -ErrorAction SilentlyContinue
    Write-Host "✅ Vite 缓存已清理: $viteCache" -ForegroundColor Green
} else {
    Write-Host "ℹ️ Vite 缓存目录不存在: $viteCache" -ForegroundColor Yellow
}

# 清理构建输出
$unpackageDist = "unpackage\dist"
if (Test-Path $unpackageDist) {
    Remove-Item -Recurse -Force $unpackageDist -ErrorAction SilentlyContinue
    Write-Host "✅ 构建输出已清理: $unpackageDist" -ForegroundColor Green
}

Write-Host "缓存清理完成！" -ForegroundColor Cyan
```

#### 清理流程
1. **单行快速清理**:
   ```powershell
   Remove-Item -Recurse -Force node_modules\.vite -ErrorAction SilentlyContinue
   ```

2. **检查后清理**:
   ```powershell
   if (Test-Path node_modules\.vite) { Remove-Item -Recurse -Force node_modules\.vite -ErrorAction SilentlyContinue }
   ```

3. **重启开发服务器**:
   ```bash
   npm run dev:h5
   ```

#### 禁止操作
- ❌ 禁止在清理缓存前后检查依赖状态
- ❌ 禁止运行 `npm ls`、`npm outdated` 等包检查命令
- ❌ 禁止使用 Linux 语法（`rm -rf`、`ls -la` 等）
- ❌ 禁止验证包是否安装（除非明确需要）

#### 缓存清理铁律
1. **只清理，不检查**: 清理缓存时不附带任何依赖检查操作
2. **一次清理，直接重启**: 清理后立即重启开发服务器测试
3. **记录操作**: 如果清理解决或未解决问题，都需记录到 DEVELOPMENT.md
4. **问题持续再排查**: 如果清理后问题依然存在，再按规范流程排查

---

