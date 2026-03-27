# Developer CLI Productivity Helper

## 概述

全面提升开发者命令行效率的 Claude Code Skill，整合常用开发 CLI 任务：Git 工作流、文件操作、日志分析、API 测试、代码质量检查等。

## 激活条件

当用户提及以下关键词时自动激活：
- CLI 工具
- 命令行
- git 简化
- 批量处理
- 日志分析
- API 测试
- 格式化
- 脚本
- bash
- shell
- 文件操作

## 功能模块

### 一、Git 工作流自动化

#### 1. 快速提交
```bash
# 智能分析变更，生成合适的 commit message
git add . && git commit -m "feat: add user login feature"
```

#### 2. 分支管理
```bash
# 创建并切换分支
git checkout -b feature/xxx

# 删除已合并分支
git branch -d $(git branch --merged | grep -v '*')

# 列出最近分支
git for-each-ref --sort=-committerdate refs/heads/ --format='%(committerdate:short) %(refname:short)'
```

#### 3. 交互式 rebase
```bash
# 压缩最近 N 个 commit
git rebase -i HEAD~3

# 修改 commit message
git commit --amend
```

#### 4. Git Hooks 管理
```bash
# 安装预配置的 hooks (lint, test, commitlint)
# 自动检测项目类型并配置合适的 hooks
```

### 二、文件批量处理

#### 1. 批量重命名
```bash
# 按模式重命名
# 示例: file_001.js -> component/001.js

# 递归重命名
find . -name "*.test.js" -exec rename 's/.test//' {} \;
```

#### 2. 批量替换
```bash
# 跨文件内容替换
# 示例: 替换所有 console.log 为 logger.info

# 正则替换
sed -i '' 's/old/new/g' $(grep -rl "old" .)
```

#### 3. 文件分类整理
```bash
# 按扩展名分类
# 示例: 移动所有图片到 assets/images

# 按大小分类
find . -type f -size +1M -exec ls -lh {} \;
```

#### 4. 文件去重
```bash
# 查找重复文件 (按内容)
fdupes -r .

# 按大小和名称查找
find . -type f -printf '%s %p\n' | sort | uniq -D
```

### 三、日志分析工具

#### 1. 日志查看
```bash
# 带颜色高亮的日志查看
# 自动识别 ERROR/WARN/INFO 级别

# 实时跟踪日志
tail -f app.log | grep --line-buffered "ERROR"

# 格式化 JSON 日志
cat log.json | jq .
```

#### 2. 错误聚合
```bash
# 提取所有错误
grep -r "ERROR" . --include="*.log" | cut -d: -f2- | sort | uniq -c

# 统计错误类型
grep -oP "Error:\K[^}]+" app.log | sort | uniq -c
```

#### 3. 日志搜索
```bash
# 时间范围搜索
sed -n '/2024-01-15 10:00/,/2024-01-15 11:00/p' app.log

# 复杂条件搜索
grep -E "(ERROR|WARN).*timeout" app.log
```

#### 4. 日志统计
```bash
# 错误趋势
awk '/ERROR/{count++} END{print count}' *.log

# 请求时间统计
awk '/Request/{sum+=$NF; count++} END{print "avg:", sum/count}' app.log
```

### 四、API 测试/调试

#### 1. 请求构建
```bash
# 构建 GET 请求
curl -X GET "https://api.example.com/users" \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json"

# 构建 POST 请求 (带 body)
curl -X POST "https://api.example.com/users" \
  -H "Content-Type: application/json" \
  -d '{"name": "test", "email": "test@example.com"}'
```

#### 2. 请求转换
```bash
# 将浏览器 cURL 转换为简洁格式
# 自动提取 URL、headers、body

# 生成 fetch/axios 代码
curl2js "https://api.example.com/users"
```

#### 3. 响应处理
```bash
# 格式化 JSON 响应
curl ... | jq .

# 提取特定字段
curl ... | jq '.data[0].id'

# 保存响应
curl ... -o response.json
```

#### 4. API 调试脚本
```bash
# 健康检查
curl -s -o /dev/null -w "%{http_code}" https://api.example.com/health

# 批量测试端点
# 自动测试项目中的 API 端点
```

### 五、代码格式化与质量

#### 1. 格式化
```bash
# 根据文件类型自动选择格式化工具
# JS/TS: prettier
# Python: black
# Go: gofmt
# Rust: rustfmt

# 格式化 staged 文件
npx prettier --write $(git diff --cached --name-only)
```

#### 2. Lint 检查
```bash
# 自动检测项目类型并运行 lint
# ESLint, Pylint, Golint, Clippy

# 检查 staged 文件
npx eslint $(git diff --cached --name-only --diff-filter=ACM)
```

#### 3. 自动修复
```bash
# 自动修复可自动解决的问题
# prettier --write
# eslint --fix

# 修复 import 顺序
# 自动排序 import
```

#### 4. 代码统计
```bash
# 统计代码行数
wc -l $(find . -name "*.js" -not -path "*/node_modules/*")

# 按文件类型统计
cloc .

# 复杂度检查
# 统计函数长度、圈复杂度
```

### 六、数据库操作

#### 1. SQL 执行
```bash
# 连接数据库并执行 SQL
# 支持 PostgreSQL, MySQL, SQLite

# 执行 SQL 文件
psql -d dbname -f query.sql

# 导出结果
psql -d dbname -c "SELECT * FROM users" -o results.csv
```

#### 2. Schema 检查
```bash
# 查看表结构
\d users

# 列出所有表
\dt

# 查看索引
\d users INDEXES
```

#### 3. 数据操作
```bash
# 导入 CSV
COPY users FROM 'data.csv' DELIMITER ',' CSV HEADER;

# 导出数据
psql -d dbname -c "COPY users TO STDOUT CSV HEADER" > users.csv
```

### 七、容器操作

#### 1. Docker 辅助
```bash
# 快速进入容器
docker exec -it container_name /bin/bash

# 查看容器日志
docker logs -f --tail=100 container_name

# 清理未使用资源
docker system prune -af
```

#### 2. Docker Compose
```bash
# 查看服务状态
docker-compose ps

# 查看服务日志
docker-compose logs -f service_name

# 重启服务
docker-compose restart service_name

# 重新构建
docker-compose up -d --build
```

#### 3. 镜像管理
```bash
# 列出镜像
docker images

# 清理 dangling 镜像
docker image prune -f

# 推送镜像
docker tag app:latest registry/app:v1
docker push registry/app:v1
```

### 八、系统监控

#### 1. 资源监控
```bash
# CPU/内存/磁盘
htop
df -h
du -sh *

# 进程监控
ps aux | grep node
lsof -i :3000
```

#### 2. 网络监控
```bash
# 端口占用
netstat -tlnp | grep 3000
lsof -i :3000

# API 响应时间
curl -w "@curl-format.txt" -o /dev/null -s http://api.example.com
```

#### 3. 服务状态
```bash
# 检查服务是否运行
pgrep -f "node server.js"

# 端口扫描
nc -zv localhost 3000-3010
```

### 九、环境管理

#### 1. 环境变量
```bash
# 加载 .env 文件
export $(cat .env | xargs)

# 显示所有环境变量
env | grep NODE_

# 设置临时环境变量
NODE_ENV=production npm start
```

#### 2. 多环境切换
```bash
# 切换 dev/staging/prod
source ./env/dev.sh
source ./env/prod.sh
```

### 十、常用脚本生成

#### 1. 脚手架生成
```bash
# 生成 component 模板
# 生成 hook 模板
# 生成 service 模板

# 自定义模板
claude-code-templates generate component MyComponent
```

#### 2. CI/CD 脚本
```bash
# 生成 GitHub Actions workflow
# 生成 GitLab CI 配置
# 生成 Dockerfile
```

#### 3. 部署脚本
```bash
# 生成部署脚本
# 包含回滚逻辑
# 健康检查
```

---

## 使用示例

### 示例 1: Git 快速提交
```
用户: 提交当前修改
Skill: 分析变更文件，生成合适的 commit message
```

### 示例 2: 日志分析
```
用户: 查看最新的错误日志
Skill: 提取 ERROR 级别日志，格式化显示
```

### 示例 3: API 测试
```
用户: 测试用户登录接口
Skill: 构建请求，显示响应
```

### 示例 4: 批量重命名
```
用户: 把所有 .js.txt 重命名为 .js
Skill: 执行批量重命名操作
```

### 示例 5: 代码格式化
```
用户: 格式化所有文件
Skill: 检测文件类型，运行对应格式化工具
```

---

## 输出格式

根据用户需求，执行相应的 CLI 命令并输出结果。

### Git 操作示例
```
🔧 执行: git add . && git commit -m "feat: add login feature"

✓ 已提交: 3 个文件变更
commit hash: abc123
```

### 日志分析示例
```
📋 最近 5 条 ERROR:
[2024-01-15 10:23:15] ERROR: Connection timeout
[2024-01-15 10:24:30] ERROR: Database query failed
[2024-01-15 10:25:45] ERROR: API rate limit exceeded
[2024-01-15 10:26:00] WARN: Memory usage high
[2024-01-15 10:27:10] ERROR: Authentication failed
```

### API 测试示例
```
🌐 请求: POST https://api.example.com/login

Headers:
  Content-Type: application/json

Body:
{
  "email": "test@example.com",
  "password": "***"
}

📊 响应 (200 OK):
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "expiresIn": 3600
}
```

---

## 注意事项

1. 危险操作（如删除文件、强制修改）会先确认
2. 批量操作会先显示预览，确认后执行
3. 自动检测项目类型和工具链
4. 尊重现有配置，不强制覆盖

---

## 适用场景

- 日常开发效率提升
- 快速原型开发
- 代码审查辅助
- DevOps 任务
- 日志排查
- API 调试