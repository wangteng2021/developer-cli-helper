# Developer CLI Productivity Helper

Claude Code Skill - 开发者命令行效率提升工具

---

## 功能概览

| 模块 | 功能数 | 描述 |
|------|--------|------|
| Git 工作流自动化 | 4 | 快速提交、分支管理、rebase、hooks |
| 文件批量处理 | 4 | 重命名、替换、分类、去重 |
| 日志分析工具 | 4 | 查看、聚合、搜索、统计 |
| API 测试/调试 | 4 | 请求构建、转换、响应处理、调试脚本 |
| 代码格式化与质量 | 4 | 格式化、Lint、自动修复、代码统计 |
| 数据库操作 | 3 | SQL执行、Schema检查、数据操作 |
| 容器操作 | 3 | Docker辅助、Compose、镜像管理 |
| 系统监控 | 3 | 资源监控、网络监控、服务状态 |
| 环境管理 | 2 | 环境变量、多环境切换 |
| 脚本生成 | 3 | 脚手架、CI/CD、部署脚本 |
| **总计** | **34** | **覆盖开发全流程** |

---

## 详细功能说明

### 一、Git 工作流自动化 ⭐⭐⭐⭐⭐

**核心功能**:
- `快速提交` - 智能分析变更，自动生成符合 conventional commits 规范的 commit message
- `分支管理` - 快速创建/切换/删除分支，列出最近使用的分支
- `交互式 rebase` - 压缩 commit、修改历史
- `Git Hooks` - 自动检测项目类型并配置 pre-commit hooks (lint/test)

**使用场景**:
```bash
# 简化提交流程
git add . && commit "feat: add user login"

# 快速创建功能分支
git checkout -b feature/payment

# 清理已合并分支
git branch -d $(git branch --merged)
```

---

### 二、文件批量处理 ⭐⭐⭐⭐

**核心功能**:
- `批量重命名` - 按模式批量重命名文件，支持正则
- `批量替换` - 跨文件内容替换，支持正则
- `文件分类` - 按扩展名/大小分类整理
- `文件去重` - 查找重复文件（按内容/名称）

**使用场景**:
```bash
# 重命名 test 文件
find . -name "*.test.js" -exec rename 's/.test//' {} \;

# 跨文件替换
sed -i '' 's/old/new/g' $(grep -rl "old" .)

# 查找重复文件
fdupes -r .
```

---

### 三、日志分析工具 ⭐⭐⭐⭐⭐

**核心功能**:
- `日志查看` - 带颜色高亮显示，自动识别 ERROR/WARN/INFO
- `错误聚合` - 提取所有错误，按类型统计
- `日志搜索` - 时间范围搜索、复杂条件搜索
- `日志统计` - 错误趋势、请求时间统计

**使用场景**:
```bash
# 实时跟踪错误
tail -f app.log | grep --line-buffered "ERROR"

# 提取并统计错误类型
grep -oP "Error:\K[^}]+" app.log | sort | uniq -c

# JSON 日志格式化
cat log.json | jq .
```

---

### 四、API 测试/调试 ⭐⭐⭐⭐

**核心功能**:
- `请求构建` - 自动生成 curl 命令，支持各种 HTTP 方法
- `请求转换` - 将浏览器 cURL 转换为 fetch/axios 代码
- `响应处理` - JSON 格式化、字段提取、结果保存
- `调试脚本` - 健康检查、批量端点测试

**使用场景**:
```bash
# 构建 POST 请求
curl -X POST "https://api.example.com/users" \
  -H "Content-Type: application/json" \
  -d '{"name": "test"}'

# 健康检查
curl -s -o /dev/null -w "%{http_code}" https://api.example.com/health

# 提取响应字段
curl ... | jq '.data[0].id'
```

---

### 五、代码格式化与质量 ⭐⭐⭐⭐⭐

**核心功能**:
- `格式化` - 根据文件类型自动选择格式化工具 (Prettier/Black/Gofmt)
- `Lint 检查` - 自动检测并运行项目对应的 linter
- `自动修复` - 自动修复可自动解决的问题
- `代码统计` - 统计代码行数、复杂度

**使用场景**:
```bash
# 格式化 staged 文件
npx prettier --write $(git diff --cached --name-only)

# Lint 检查
npx eslint $(git diff --cached --name-only)

# 代码统计
cloc .
```

---

### 六、数据库操作 ⭐⭐⭐

**核心功能**:
- `SQL 执行` - 执行 SQL 命令或 SQL 文件
- `Schema 检查` - 查看表结构、索引
- `数据操作` - 导入 CSV、导出数据

**使用场景**:
```bash
# 执行 SQL
psql -d mydb -c "SELECT * FROM users"

# 导出结果
psql -d mydb -c "COPY users TO STDOUT CSV HEADER" > users.csv

# 查看表结构
\d users
```

---

### 七、容器操作 ⭐⭐⭐

**核心功能**:
- `Docker 辅助` - 进入容器、查看日志、清理资源
- `Docker Compose` - 服务状态、日志、重启、构建
- `镜像管理` - 列出镜像、清理、推送

**使用场景**:
```bash
# 进入容器
docker exec -it container_name /bin/bash

# 查看日志
docker logs -f --tail=100 container_name

# 清理资源
docker system prune -af
```

---

### 八、系统监控 ⭐⭐⭐

**核心功能**:
- `资源监控` - CPU/内存/磁盘使用情况
- `网络监控` - 端口占用、API 响应时间
- `服务状态` - 检查服务是否运行、端口扫描

**使用场景**:
```bash
# 查看端口占用
lsof -i :3000

# API 响应时间
curl -w "@curl-format.txt" -o /dev/null -s http://api.example.com

# 检查进程
pgrep -f "node server.js"
```

---

### 九、环境管理 ⭐⭐⭐

**核心功能**:
- `环境变量` - 加载 .env、显示/设置环境变量
- `多环境切换` - 快速切换 dev/staging/prod 环境

**使用场景**:
```bash
# 加载 .env
export $(cat .env | xargs)

# 切换环境
source ./env/dev.sh
```

---

### 十、常用脚本生成 ⭐⭐⭐⭐

**核心功能**:
- `脚手架生成` - 生成组件、Hook、Service 模板
- `CI/CD 脚本` - 生成 GitHub Actions、GitLab CI 配置
- `部署脚本` - 生成包含回滚逻辑的部署脚本

**使用场景**:
```bash
# 生成组件模板
generate component MyComponent

# 生成 GitHub Actions
generate workflow deploy
```

---

## 激活方式

**关键词触发**:
- CLI 工具、命令行
- git 简化、提交、分支
- 批量处理、文件操作
- 日志分析、错误查看
- API 测试、curl
- 格式化、lint

**使用示例**:
```
/cli 提交当前修改
/cli 分析最近错误日志
/cli 测试用户登录接口
/cli 格式化所有文件
```

---

## 与现有 Skills 的区别

| 现有 CLI Skills | 本 Skill |
|-----------------|----------|
| 只介绍 CLI 命令 | 直接执行操作 |
| 偏文档说明 | 实际工具集成 |
| 功能分散 | 统一入口 |
| 无批量操作 | 支持批量处理 |

---

## 技术栈支持

- **Git**: Git, GitHub CLI
- **前端**: npm, yarn, pnpm, ESLint, Prettier
- **后端**: Python (pip, black, pylint), Go (gofmt, golint), Node.js
- **数据库**: PostgreSQL, MySQL, SQLite
- **容器**: Docker, Docker Compose
- **系统**: macOS, Linux

---

## 适用开发者

- 前端/后端全栈工程师
- DevOps 工程师
- 全栈开发者
- 需要提升命令行效率的任何人

---

## License

MIT