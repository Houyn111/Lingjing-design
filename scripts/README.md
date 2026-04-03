# 灵境Core - 自动化验证脚本

本目录包含用于验证灵境Core设计系统一致性的自动化脚本。

## 📁 脚本列表

### 1. validate-classnames.js (Node.js版本)

**功能**:
- 提取所有CSS文件中定义的类名
- 检查SKILL.md示例代码中使用的类名是否都存在于CSS文件中
- 输出详细的验证报告

**使用方法**:
```bash
# 在项目根目录运行
node scripts/validate-classnames.js
```

**要求**:
- Node.js v12.0.0 或更高版本

---

### 2. validate-classnames.sh (Bash版本)

**功能**: 与Node.js版本相同，但使用Bash实现

**使用方法**:
```bash
# 在项目根目录运行
bash scripts/validate-classnames.sh

# 或者赋予执行权限后直接运行
chmod +x scripts/validate-classnames.sh
./scripts/validate-classnames.sh
```

**要求**:
- Bash shell
- 标准Unix工具（grep, sed, awk, sort等）

---

## 📊 验证报告示例

### ✅ 通过示例

```
🚀 启动类名验证工具...

📂 扫描CSS文件中...
✅ 找到 456 个类名定义

📄 从SKILL.md提取了 45 个类名使用

🔍 开始验证类名...

======================================================================
📊 灵境Core - 类名验证报告
======================================================================

📈 统计信息:
   CSS文件中定义的类名: 456
   SKILL.md中使用的类名: 45

✅ 验证通过！所有类名都存在于CSS文件中。

📋 网站组件常用类名参考:
   ✓ .website-brand-logo
   ✓ .website-brand-text
   ✓ .website-btn-outline
   ✓ .website-btn-primary
   ...

======================================================================

✨ 验证完成，所有检查通过！
```

### ❌ 失败示例

```
🚀 启动类名验证工具...

📂 扫描CSS文件中...
✅ 找到 456 个类名定义

📄 从SKILL.md提取了 48 个类名使用

🔍 开始验证类名...

======================================================================
📊 灵境Core - 类名验证报告
======================================================================

📈 统计信息:
   CSS文件中定义的类名: 456
   SKILL.md中使用的类名: 48

❌ 发现 3 个错误

未定义的类名:
   ❌ .website-hero-subtitle
      建议: 使用 .website-hero-description
   ❌ .website-btn-secondary
      建议: 使用 .website-btn-outline
   ❌ .website-card-glass
      建议: 使用 .website-solution-card

======================================================================

⚠️  验证失败，请修复上述问题。
```

---

## 🔧 CI/CD集成

### GitHub Actions

在 `.github/workflows/validate.yml` 中添加：

```yaml
name: Validate Class Names

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Run validation
        run: node scripts/validate-classnames.js
```

### Git Pre-commit Hook

在 `.git/hooks/pre-commit` 中添加：

```bash
#!/bin/bash

# 运行类名验证
bash scripts/validate-classnames.sh

if [ $? -ne 0 ]; then
    echo ""
    echo "❌ 提交失败：类名验证未通过"
    echo "请修复上述问题后再提交"
    exit 1
fi
```

---

## 📝 常见问题

### Q1: 验证脚本报告类名不存在，但我确定它在CSS文件中

**A**: 检查以下几点：
1. 类名定义是否符合格式 `.class-name {`
2. 是否在CSS注释中而非实际定义
3. 是否使用了非标准的CSS语法

### Q2: 如何添加新的类名映射建议？

**A**: 编辑脚本中的 `commonErrors` 或 `SUGGESTIONS` 对象：

**Node.js版本** (validate-classnames.js):
```javascript
const commonErrors = {
  'old-class-name': 'new-class-name',
  // 添加更多映射...
};
```

**Bash版本** (validate-classnames.sh):
```bash
declare -A SUGGESTIONS=(
    ["old-class-name"]="new-class-name"
    # 添加更多映射...
)
```

### Q3: 验证脚本没有找到某些类名

**A**: 确保：
1. 类名定义在 `components/src/styles/*.css` 文件中
2. 类名定义使用标准格式 `.class-name {`
3. 运行脚本时在正确的目录

---

## 🚀 最佳实践

1. **每次修改SKILL.md后运行验证**
   ```bash
   node scripts/validate-classnames.js
   ```

2. **添加新组件时更新验证脚本**
   - 如果有常见的错误类名，添加到映射表中

3. **定期审查验证结果**
   - 确保CSS文件和文档保持同步

4. **在CI/CD中集成验证**
   - 防止错误的类名被合并到主分支

---

## 📚 相关文档

- [SKILL.md](../SKILL.md) - AI工具开发指南
- [CLASS_NAME_REFERENCE.md](../CLASS_NAME_REFERENCE.md) - 完整类名清单
- [README.md](../README.md) - 项目说明

---

## 📞 获取帮助

如果验证脚本遇到问题，请检查：
1. 是否在正确的目录运行脚本
2. 是否有必要的依赖（Node.js或Bash）
3. CSS文件和SKILL.md是否存在

---

**最后更新**: 2026-02-14 (v2.0.11)
