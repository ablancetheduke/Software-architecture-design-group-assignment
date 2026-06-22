# PDPTool PythonAnywhere 部署指南

部署后的公网地址：**https://ablance.pythonanywhere.com**

任何人打开浏览器就能用，不需要下载安装。

---

## 第一步：在 PythonAnywhere 上传代码

1. 登录 https://www.pythonanywhere.com（用户名 `ablance`）
2. 点顶部 **"Consoles"** → 点 **"Bash"** 打开终端
3. 在终端里输入：

```bash
# 从 GitHub 克隆你的项目
git clone https://github.com/ablancetheduke/Software-architecture-design-group-assignment.git

# 进入项目目录
cd Software-architecture-design-group-assignment
```

> 如果 GitHub 克隆失败（网络问题），在 **Files** 页面上传项目 ZIP 文件，然后在 Bash 里 `unzip` 解压。

---

## 第二步：安装依赖

在 Bash 终端里：

```bash
cd ~/Software-architecture-design-group-assignment
pip install --user -r requirements_web.txt
```

**注意**：用的是 `requirements_web.txt`，**不是** `requirements.txt`。后者含 PySide6，服务器用不了。

---

## 第三步：创建 Web App

1. 点顶部 **"Web"** 标签
2. 点 **"Add a new web app"**
3. 选 **"Manual configuration"**（不要选 Flask/Django）
4. Python 版本选 **3.10**

---

## 第四步：配置 WSGI

在 Web 页面 **"Code"** 区域，点 **WSGI configuration file** 的链接，**把里面所有内容删掉，替换成**：

```python
import sys
import os

project_home = '/home/ablance/Software-architecture-design-group-assignment'
if project_home not in sys.path:
    sys.path.insert(0, project_home)

os.environ['PYTHONIOENCODING'] = 'utf-8'

from web_app import app as application
```

---

## 第五步：设置 API Key

在 Web 页面的 **"Environment variables"** 输入框填：

```
DEEPSEEK_API_KEY = sk-你的DeepSeek密钥
```

---

## 第六步：启动

点顶部大绿色 **"Reload"** 按钮。

然后浏览器打开：**https://ablance.pythonanywhere.com**

---

## 如果报错

1. 点 Web 页面的 **"Error log"** 看具体错误
2. 常见问题：依赖没装全 → 回到第二步重新 `pip install`
3. 路径写错 → 检查 WSGI 里的 `/home/ablance/` 是否正确

---

## 注意

- 免费账户每 3 个月需登录 PythonAnywhere 确认一次，数据不会丢
- 所有人的数据存在服务器的 `pdptool.db` 里，共享同一份
- PDF 导出在服务器上会降级为 HTML（PySide6 不可用）
- 需要 GitHub 更新代码时，在 Bash 里 `git pull` 然后点 Reload
