# Mizuka Blog Manager

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.7%2B-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/Flask-2.0%2B-green.svg" alt="Flask Version">
  <img src="https://img.shields.io/badge/Bootstrap-5.0-purple.svg" alt="Bootstrap Version">
  <img src="https://img.shields.io/badge/License-GPLv3-blue.svg" alt="License">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen.svg" alt="Status">
</div>

## 📖 简介

Mizuka Blog Manager 是一个基于 Flask 的轻量级博客管理系统，专为 Mizuka 博客系统设计。它提供了直观的 Web 界面，让用户可以轻松创建、编辑和管理博客文章，支持 Markdown 格式、标签分类、批量操作等功能。

## ✨ 主要特性

- 📝 **文章管理** - 创建、编辑、删除博客文章，支持 Markdown 格式
- 🏷️ **标签系统** - 灵活的标签管理，支持快速添加已有标签
- 📂 **分类管理** - 文章分类组织，便于内容归档
- 🔄 **批量操作** - 批量修改文章状态、分类和标签
- 📱 **响应式设计** - 适配各种设备屏幕尺寸
- 🌙 **深色模式** - 支持明暗主题切换
- ⚡ **高性能** - 基于 Flask 的轻量级架构，响应迅速
- 🔍 **搜索筛选** - 快速查找和筛选文章
- 👀 **实时预览** - Markdown 内容实时预览
- 📊 **统计信息** - 文章、标签、分类数据统计

## 🚀 快速开始

### 环境要求

- Python 3.7 或更高版本
- 现代浏览器（Chrome、Firefox、Safari、Edge 等）

### 安装步骤

1. **克隆仓库**
   ```bash
   git clone https://github.com/yourusername/mizuka-blog-manager.git
   cd mizuka-blog-manager
   ```

2. **安装依赖**
   ```bash
   pip install -r requirements.txt
   ```
   或手动安装：
   ```bash
   pip install flask pyyaml markdown
   ```

3. **运行应用**
   ```bash
   python app_flask.py
   ```

4. **访问应用**
   
   打开浏览器访问：http://localhost:9999

   **⚠️ 首次使用重要提示：**
   - 启动后请先点击右上角"设置"按钮
   - 在"路径配置"中设置您的文章目录路径
   - 保存设置后方可正常使用所有功能

   或者使用启动脚本（Windows）：
   ```bash
   start.bat
   ```

## 📸 功能预览

### 主界面
<div align="center">
  <img src="https://siyuan-roxy.oss-cn-chengdu.aliyuncs.com/20251114070217.png" alt="主界面预览">
</div>


### 文章编辑器
<div align="center">
  <img src="https://siyuan-roxy.oss-cn-chengdu.aliyuncs.com/20251114070316.png" alt="文章编辑器预览">
</div>


### 文章管理
<div align="center">
  <img src="https://siyuan-roxy.oss-cn-chengdu.aliyuncs.com/20251114070347.png" alt="文章管理预览">
</div>


## 📁 项目结构

```
mizuka-blog-manager/
├── app_flask.py                 # 主应用文件
├── app.py                       # 原始应用文件
├── start.bat                    # Windows 启动脚本
├── README.md                    # 项目文档
├── requirements.txt             # 依赖列表（待添加）
├── mizuka_taxonomy.json         # 标签分类数据
├── src/                         # 源目录
│   └── content/                 # 内容目录
│       └── posts/               # 文章存储目录
├── templates/                   # HTML 模板
│   ├── base.html                # 基础布局模板
│   ├── index.html               # 首页模板
│   ├── edit_post.html           # 文章编辑模板
│   ├── manage_posts.html        # 文章管理模板
│   ├── batch_operations.html    # 批量操作模板
│   ├── settings.html            # 设置页面模板
│   └── taxonomy_management.html # 标签分类管理模板
└── static/                      # 静态资源
    ├── css/
    │   └── style.css            # 主样式文件
    └── js/
        └── main.js              # 主 JavaScript 文件
```

## 🛠️ 技术栈

- **后端框架**: Flask
- **前端框架**: Bootstrap 5
- **模板引擎**: Jinja2
- **数据处理**: PyYAML
- **Markdown 解析**: Python-Markdown, marked.js
- **图标库**: Bootstrap Icons

## 📖 使用指南

### ⚠️ 首次使用必读

**重要：首次使用前必须配置文章目录路径！**

1. 启动应用后，点击右上角的"设置"按钮
2. 在"路径配置"页面中，设置正确的文章目录路径
3. 点击"保存设置"按钮保存配置
4. 配置完成后，您才能正常使用文章管理功能

### 创建文章

1. 点击"创建文章"按钮
2. 填写文章标题、摘要等基本信息
3. 选择分类和标签（可点击已有标签快速添加）
4. 设置发布选项（草稿/发布、置顶等）
5. 编写文章内容（支持 Markdown 格式）
6. 使用预览功能查看渲染效果
7. 点击"保存草稿"或"发布文章"

### 管理文章

1. 在"文章管理"页面查看所有文章
2. 使用搜索和筛选功能查找特定文章
3. 编辑或删除现有文章
4. 使用批量操作处理多篇文章

### 标签与分类管理

1. 在"标签分类管理"页面查看统计信息
2. 手动添加新标签或分类
3. 删除不需要的标签或分类
4. 重新同步数据

## ⚙️ 配置说明

应用配置在 `app_flask.py` 文件中的 `Config` 类中定义：

```python
class Config:
    SECRET_KEY = 'your-secret-key'  # 更改为安全的密钥
    POSTS_DIR = 'src/content/posts'  # 文章存储目录
    DEBUG = False                    # 调试模式
```

## 🔄 性能优势

与 Streamlit 版本相比，Flask 版本具有以下优势：

1. **更低的资源占用** - 轻量级框架，启动和运行资源消耗更少
2. **更快的响应速度** - 原生 HTML/CSS/JS 渲染，无需额外组件加载
3. **更好的并发处理** - 可以处理更多并发请求
4. **更灵活的部署选项** - 可轻松部署到各种 Web 服务器
5. **更丰富的交互体验** - 支持更复杂的前端交互

## 🤝 贡献指南

我们欢迎各种形式的贡献！如果您想参与项目开发：

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 发起 Pull Request

## 📝 更新日志

### v1.1.0 (最新)
- ✨ 添加 Markdown 实时预览功能
- ✨ 实现标签快速选择功能
- 🐛 修复文章编辑器界面问题
- 🐛 修复批量操作中的数据处理错误
- 🔧 优化界面响应速度

### v1.0.0
- 🎉 初始版本发布
- ✨ 完整的文章管理功能
- ✨ 标签和分类管理
- ✨ 批量操作功能
- ✨ 响应式设计
- ✨ 深色模式支持

## ❓ 常见问题

<details>
<summary><strong>Q: 如何更改端口号？</strong></summary>

A: 修改 `app_flask.py` 文件最后一行的端口号：
```python
if __name__ == '__main__':
    app.run(debug=Config.DEBUG, host='0.0.0.0', port=9999)  # 更改9999为其他端口
```
</details>

<details>
<summary><strong>Q: 首次使用时为什么无法创建文章？</strong></summary>

A: 这是因为您尚未配置文章目录路径。请按照以下步骤操作：
1. 点击右上角的"设置"按钮
2. 在"路径配置"页面中设置正确的文章目录路径
3. 点击"保存设置"按钮保存配置
4. 配置完成后即可正常使用所有功能
</details>

<details>
<summary><strong>Q: 如何备份数据？</strong></summary>

A: 备份整个 `src/content/posts` 目录，其中包含所有文章和元数据。
</details>

<details>
<summary><strong>Q: 如何自定义样式？</strong></summary>

A: 修改 `static/css/style.css` 文件中的样式。
</details>

## 📄 许可证

本项目采用 [GPLv3 许可证](LICENSE)。

### 许可证合规性

我们重视开源许可证的合规性，项目中使用的所有第三方库均为与GPLv3兼容的开源许可证：

- **MIT License**：Bootstrap, Bootstrap Icons, marked.js, PyYAML
- **BSD 3-Clause License**：Flask, Markdown

详细的许可证合规性声明请参阅 [LICENSE_COMPLIANCE.md](LICENSE_COMPLIANCE.md)。


## 🙏 致谢

感谢以下开源项目：
- [Flask](https://flask.palletsprojects.com/) - Web 框架
- [Bootstrap](https://getbootstrap.com/) - UI 框架
- [marked.js](https://marked.js.org/) - Markdown 解析器

---

<div align="center">
  <p>如果这个项目对您有帮助，请给我们一个 ⭐️</p>
</div>