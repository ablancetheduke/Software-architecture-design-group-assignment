# PDPTool PythonAnywhere 部署指南

部署后任何人打开浏览器访问 `https://你的用户名.pythonanywhere.com` 就能用。
不需要下载、不需要安装。

## 第一步：注册 PythonAnywhere

1. 打开 https://www.pythonanywhere.com
2. 点右上角 "Pricing & signup" → 创建免费账号
3. 用户名决定你的网址：用户名 `pdptool` → 网址 `pdptool.pythonanywhere.com`

## 第二步：上传代码

在 PythonAnywhere 的 **Bash** 终端里：

```bash
# 克隆项目（把 URL 换成你的 GitHub 仓库地址，或者直接上传 ZIP）
git clone https://github.com/你的用户名/PDPTool-python.git

# 进入目录
cd PDPTool-python
```

如果没有 GitHub 仓库，在 PythonAnywhere 的 **Files** 页面直接上传项目 ZIP，然后解压。

## 第三步：安装依赖

在 Bash 终端里：

```bash
cd ~/PDPTool-python
pip install --user -r requirements_web.txt
```

**注意**：用 `requirements_web.txt` 而不是 `requirements.txt`。后者包含 PySide6（桌面 GUI），服务器上用不了。

## 第四步：创建 Web App

1. 点顶部 **"Web"** 标签
2. 点 **"Add a new web app"** → 选 **"Manual configuration"**（不要选 Flask/Django）
3. Python 版本选 **3.10**

## 第五步：编辑 WSGI 配置

在 Web 页面找到 **"Code"** 区域，点 WSGI configuration file 的链接，**把内容全部替换成**：

```python
import sys
import os

# 改成你的实际路径
project_home = '/home/你的用户名/PDPTool-python'
if project_home not in sys.path:
    sys.path.insert(0, project_home)

# 解决中文编码问题
os.environ['PYTHONIOENCODING'] = 'utf-8'

# 导入 FastAPI 应用
from web_app import app as application
```

## 第六步：设置环境变量

在 Web 页面的 **"Environment variables"** 区域添加：

```
DEEPSEEK_API_KEY = sk-xxxxxxxxxxxxxxxx
```

把 `sk-xxx` 换成你的真实 DeepSeek API Key。

## 第七步：启用

点顶部大绿色 **"Reload"** 按钮。

浏览器打开 `https://你的用户名.pythonanywhere.com`，搞定！

## 常见问题

**Q: 显示 "Something went wrong"？**
A: 点 Web 页面的 "Error log" 查看具体报错。一般是依赖没装全或者路径写错了。

**Q: AI 不能用？**
A: 检查环境变量 `DEEPSEEK_API_KEY` 是否设置正确。

**Q: PySide6 报错？**
A: 服务器上不需要 PySide6。确保你用 `requirements_web.txt` 安装依赖，不是 `requirements.txt`。

**Q: 三个月后怎么办？**
A: PythonAnywhere 免费账户每 3 个月需要登录确认一次，登录后点一下就行，数据不会丢。

**Q: 数据放哪里？**
A: 所有数据存在服务器的 `pdptool.db` 文件中。多个人访问看到的是同一份数据。如果需要每人独立数据，后续可以加登录功能。
