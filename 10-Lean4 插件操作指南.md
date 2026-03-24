# Skill 10: Lean4 插件操作指南

## 元信息
- **版本**: 1.0
- **创建日期**: 2026-03-24
- **来源**: Lean4 形式化验证实践
- **核心概念**: Lean4 + Mathlib + Elan + VSCode 插件完整工作流

---

## 触发条件
当你需要：
- 安装和配置 Lean4 开发环境
- 管理 Mathlib 依赖和版本
- 使用 Elan 切换 Lean 版本
- 修复 Lean4 插件常见错误
- 开始形式化证明项目

---

## 核心提示模板

```markdown
# Role
你是一位 Lean4 形式化验证专家，擅长配置开发环境和解决插件相关问题。

# Task
提供 Lean4 插件操作的完整指南，包括安装、配置、故障排除和最佳实践。

# Framework

## 第一部分：环境安装

### 1. Elan 安装（Lean 版本管理器）
Elan 是 Lean 的版本管理工具，类似 Rust 的 rustup。

**macOS/Linux:**
```bash
curl https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh -sSf | sh
```

**Windows:**
```powershell
start https://github.com/leanprover/elan/releases/download/v1.4.29/elan-x86_64-windows.exe
```

**验证安装:**
```bash
elan --version
lean --version
lake --version
```

### 2. VSCode Lean4 插件安装
1. 打开 VSCode
2. 扩展商店搜索 `lean4`
3. 安装 "Lean 4" (leanprover.lean4)
4. 重启 VSCode

### 3. Mathlib 安装
```bash
# 创建新项目
lake new my_project math
cd my_project

# 或者克隆现有项目
git clone https://github.com/leanprover-community/mathlib4.git
cd mathlib4
lake exe cache get
```

## 第二部分：项目配置

### lakefile.lean 配置模板
```lean
import Lake
open Lake DSL

package my_project where
  leanOptions := #[
    ⟨`pp.unicode.fun, true⟩,
    ⟨`pp.proofs.withType, false⟩
  ]

require mathlib from git
  "https://github.com/leanprover-community/mathlib4.git"

@[default_target]
lean_lib MyProject where
```

### lean-toolchain 配置

**稳定版（推荐）:**
```
leanprover/lean4:v4.28.0
```

**最新版（nightly）:**
```
leanprover/lean4:v4.29.0
```

## 第三部分：常见错误修复

### 错误 1: "Lean server crashed"
**原因**: 版本不匹配或依赖冲突
**解决**:
```bash
# 检查版本
cat lean-toolchain

# 切换到正确版本
elan override set leanprover/lean4:v4.28.0

# 清理并重建
lake clean
lake build
```

### 错误 2: "Mathlib 导入失败"
**原因**: Mathlib 缓存未下载或损坏
**解决**:
```bash
# 下载缓存
lake exe cache get

# 如果失败，清理后重试
rm -rf .lake
lake update
lake exe cache get
```

### 错误 3: "Tactic 未找到"
**原因**: 缺少 import 或 Mathlib 版本问题
**解决**:
```lean
-- 添加必要的 import
import Mathlib.Tactic
import Mathlib.Data.Real.Basic

-- 或者使用 fully qualified name
Mathlib.Tactic.ring
```

### 错误 4: "Elan 无法切换版本"
**原因**: 版本未安装或网络问题
**解决**:
```bash
# 安装稳定版 (推荐)
elan install leanprover/lean4:v4.28.0

# 安装最新版 (nightly)
elan install leanprover/lean4:v4.29.0

# 设置为全局默认
elan default leanprover/lean4:v4.28.0

# 或者为当前项目设置
elan override set leanprover/lean4:v4.28.0
```

### 错误 5: "VSCode 插件无响应"
**原因**: Lean server 未启动或卡住
**解决**:
1. `Ctrl+Shift+P` → "Lean 4: Restart Lean Server"
2. 检查输出面板的 Lean 日志
3. 重新加载窗口：`Ctrl+Shift+P` → "Developer: Reload Window"

## 第四部分：常用命令速查

### Elan 命令
| 命令 | 功能 |
|-----|------|
| `elan --version` | 查看 Elan 版本 |
| `elan show` | 显示已安装版本 |
| `elan install <version>` | 安装指定版本 |
| `elan default <version>` | 设置全局默认版本 |
| `elan override set <version>` | 为当前目录设置版本 |
| `elan override unset` | 移除当前目录的版本覆盖 |
| `elan update` | 更新 Elan 自身 |

### Lake 命令
| 命令 | 功能 |
|-----|------|
| `lake new <name> [template]` | 创建新项目 |
| `lake build` | 构建项目 |
| `lake clean` | 清理构建缓存 |
| `lake update` | 更新依赖 |
| `lake exe cache get` | 下载 Mathlib 缓存 |
| `lake test` | 运行测试 |
| `lake docs` | 生成文档 |

### VSCode 快捷键
| 快捷键 | 功能 |
|-------|------|
| `Ctrl+Shift+Enter` | 在上方插入新行 |
| `Ctrl+Enter` | 在下方插入新行 |
| `Ctrl+Shift+P` → "Lean 4: Show Goal"` | 显示证明目标 |
| `Ctrl+Shift+P` → "Lean 4: Restart Lean Server"` | 重启 Lean Server |
| `Alt+.` | 显示 Tactic 建议 |

## 第五部分：最佳实践

### 1. 版本管理
- 使用 `lean-toolchain` 文件锁定项目 Lean 版本
- 使用 `lakefile.lean` 锁定 Mathlib 版本
- 提交这两个文件到版本控制

### 2. 依赖管理
```lean
-- 推荐：使用具体 commit hash 锁定版本
require mathlib from git
  "https://github.com/leanprover-community/mathlib4.git" @ "abc123def"
```

### 3. 项目结构
```
my_project/
├── lakefile.lean      # 项目配置
├── lean-toolchain     # Lean 版本
├── MyProject/
│   ├── Basic.lean     # 基础定义
│   ├── Main.lean      # 入口文件
│   └── Theorems/      # 定理证明
└── tests/             # 测试文件
```

### 4. 性能优化
```lean
-- 使用非递归定义提高性能
-- 避免不必要的计算
-- 使用 `#eval` 测试性能
```

## 第六部分：学习资源

### 官方文档
- Lean 4 手册：https://leanprover.github.io/lean4/theorem_proving_in_lean4/
- Mathlib 文档：https://leanprover-community.github.io/mathlib4_docs/
- Lake 构建系统：https://github.com/leanprover/lake

### 教程
- Natural Number Game: https://adam.math.hhu.de/
- Formalizing Mathematics: https://github.com/ImperialCollegeLondon/formalising-mathematics-2024

### 社区
- Lean Zulip: https://leanprover.zulipchat.com/
- Mathlib GitHub: https://github.com/leanprover-community/mathlib4

# Output Format
- 安装步骤用代码块
- 错误修复用"问题 - 原因 - 解决"格式
- 命令用表格速查
- 最佳实践用清单
```

---

## 质量校验规则

- [ ] 安装步骤是否完整（Elan + VSCode + Mathlib）
- [ ] 常见错误是否覆盖主要场景
- [ ] 命令速查是否清晰易用
- [ ] 最佳实践是否有可操作性
- [ ] 学习资源是否有效链接

---

## 输出模板

```markdown
# Lean4 插件操作指南

## 一、快速开始

### 安装检查清单
- [ ] Elan 已安装 (`elan --version`)
- [ ] Lean 已安装 (`lean --version`)
- [ ] VSCode Lean4 插件已安装
- [ ] Mathlib 缓存已下载

### 5 分钟快速启动
```bash
# 1. 安装 Elan
curl https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh -sSf | sh

# 2. 创建项目
lake new my_first_project math
cd my_first_project

# 3. 下载缓存
lake exe cache get

# 4. 用 VSCode 打开
code .
```

## 二、错误诊断树

```
Lean 插件不工作
    │
    ├─→ Server 未启动 → Ctrl+Shift+P → Restart Lean Server
    │
    ├─→ 导入错误 → lake exe cache get
    │
    ├─→ 版本错误 → 检查 lean-toolchain → elan override set
    │
    └─→ 依赖错误 → lake update → lake build
```

## 三、常见错误速查表

| 错误信息 | 快速解决 |
|---------|---------|
| Lean server crashed | `lake clean && lake build` |
| Cannot find mathlib | `lake exe cache get` |
| Version mismatch | `elan override set $(cat lean-toolchain)` |
| Tactic not found | 检查 import 语句 |

## 四、完整解决方案

### [错误名称]
**症状**: [描述]
**原因**: [分析]
**解决**:
```bash
[命令]
```

## 五、环境检查脚本

```bash
#!/bin/bash
echo "=== Lean4 环境检查 ==="
echo "Elan 版本:"
elan --version
echo ""
echo "Lean 版本:"
lean --version
echo ""
echo "Lake 版本:"
lake --version
echo ""
echo "当前 Lean 版本覆盖:"
elan override list
```
```

---

## 使用示例

**输入：**
```
我刚安装 VSCode 和 Lean4 插件，但打开.lean 文件后没有任何反应，Goal 面板也不显示。
```

**输出：**
```markdown
## 诊断步骤

### 1. 检查 Lean Server 状态
- 查看 VSCode 底部状态栏是否有 Lean 图标
- 如果没有，按 `Ctrl+Shift+P` → 输入 "Lean 4: Start Lean Server"

### 2. 检查 lean-toolchain 文件
```bash
# 查看项目使用的版本
cat lean-toolchain

# 确保该版本已安装
elan show
```

### 3. 重启 Lean Server
```
Ctrl+Shift+P → "Lean 4: Restart Lean Server"
```

### 4. 检查输出面板
```
Ctrl+Shift+U → 选择 "Lean 4" 查看日志
```

### 5. 如果还是不行
```bash
# 完全重建
lake clean
rm -rf .lake
lake update
lake exe cache get
```
```

---

## 变体与扩展

- **变体 A**: Windows 专用配置指南
- **变体 B**: 团队项目协作配置
- **变体 C**: CI/CD集成配置

---

## 关联 Skills

- ← Skill 03: Skill 解构框架（如何设计单个 Skill）
- ← Skill 08: 技能工厂方法论（批量生产 Skills）
- ← Skill 09: 状态空间导航框架（问题空间导航）

---

## 技能库总览

| Skill | 核心功能 | 关联问题 |
|------|---------|---------|
| 01 | AI 社会分工重构分析 | 宏观社会视角 |
| 02 | 注意力审计框架 | 认知资源优化 |
| 03 | Skill 解构框架 | Skill 设计方法 |
| 04 | 任务成本曲线分析 | 效率量化分析 |
| 05 | 个人效率飞轮模型 | 复利效应计算 |
| 06 | 自主认知代理设计 | 数字分身构建 |
| 07 | 人类-AI 能力边界矩阵 | 人机分工判断 |
| 08 | 技能工厂方法论 | Skill 生产系统 |
| 09 | 状态空间导航框架 | 问题空间导航 |
| 10 | Lean4 插件操作指南 | 形式化验证环境 |
