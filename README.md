# GitScope - GitHub 项目监控仪表盘

一个功能强大的 GitHub 项目监控仪表盘，用于实时追踪指定仓库的关键指标，提供数据可视化分析。

## 功能特性

### 核心功能
- 📊 **热门项目列表**：展示 Star > 1000 的热门仓库
- 🔍 **搜索过滤**：按仓库名称搜索
- 📈 **项目详情**：完整的仓库分析（Star 趋势、贡献者、语言分布等）
- ⭐ **收藏功能**：本地存储持久化收藏的项目
- 📊 **对比分析**：多仓库多维度对比（雷达图 + 柱状图）
- 🔑 **Token 设置**：可选 GitHub Token 提升 API 速率限制
- 📡 **速率限制显示**：实时显示 API 请求剩余次数

### 数据可视化
- Star 增长趋势图（折线图）
- 提交频率图（柱状图）
- 贡献者排行榜（Top 10）
- 语言构成饼图
- Issue 统计
- 雷达图多维度对比

### UI 设计
- 🎨 深色 GitHub 风格主题
- 📱 响应式设计
- ✨ 流畅的动画效果
- 💫 优雅的错误处理

## 技术栈

- **前端框架**：纯 HTML + CSS + JavaScript
- **图表库**：Chart.js（CDN 引入）
- **数据源**：GitHub REST API
- **存储**：localStorage
- **部署**：纯静态文件

## 快速开始

### 方式一：直接打开
1. 下载 `index.html` 文件
2. 在浏览器中直接打开即可使用

### 方式二：本地服务器
```bash
# 使用 Python
python3 -m http.server 8000

# 或使用 Node.js
npx serve .

# 然后在浏览器中访问
http://localhost:8000/index.html
```

## 使用说明

### 热门项目
- 浏览 Star > 1000 的热门仓库
- 使用搜索框过滤项目
- 点击星标收藏项目
- 点击"查看详情"查看完整分析

### 项目详情
- 在搜索框输入 `owner/repo` 格式的仓库名（例如：`vuejs/vue`）
- 查看仓库的完整信息和统计数据
- 浏览各种可视化图表

### 对比分析
- 输入 2-3 个仓库进行对比
- 查看雷达图和柱状图对比
- 浏览详细数据对比表格

### 我的收藏
- 查看和管理收藏的项目
- 快速跳转到项目详情
- 删除不再需要的收藏

### Token 设置
- 点击右上角的"🔑 Token设置"
- 输入 GitHub Personal Access Token（可选）
- Token 仅存储在本地浏览器中，不会上传到任何服务器
- 设置后 API 速率限制从 60次/小时提升到 5000次/小时

## GitHub API 速率限制

| 模式 | 速率限制 |
|------|---------|
| 未认证 | 60次/小时 |
| 已认证 | 5000次/小时 |

## 浏览器兼容性

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 项目结构

```
github-dashboard/
├── index.html          # 主页面（所有代码在一个文件中）
├── README.md           # 项目说明
└── LICENSE             # 开源许可证
```

## 开发

项目采用单文件架构，所有 HTML、CSS 和 JavaScript 都在 `index.html` 中，便于部署和使用。

### 主要模块
- `utils.js`：工具函数（数字格式化、时间处理等）
- `storage.js`：localStorage 封装
- `GitHubAPI`：GitHub API 请求封装
- `GitScopeApp`：主应用类

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License - 详见 LICENSE 文件

## 致谢

- GitHub REST API
- Chart.js
- GitHub Dark 设计风格

---

**GitScope** - 让 GitHub 项目监控更简单！ 🚀
