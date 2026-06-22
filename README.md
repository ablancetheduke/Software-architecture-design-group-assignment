# PDPTool - 个人发展规划工具

PDPTool 是一个面向大学生的桌面应用，用来集中管理课程成绩、培养方案进度、经历荣誉、简历内容、实习投递和编程练习。应用使用 PySide6 构建界面，SQLite 本地保存数据，AI 相关功能通过 DeepSeek API 调用。

## 运行方式

建议使用 Python 3.10 或更高版本。

```bash
pip install -r requirements.txt
python main.py
D:/python/python.exe main.py 
```

程序启动时会初始化本地数据库 `pdptool.db`。如果该文件不存在，会自动创建表结构并导入默认培养方案数据。

AI 助手、简历 STAR 改写、编程题讲解等功能需要 DeepSeek API Key。可以任选一种方式配置：

- 在应用内的 AI 助手面板中保存 API Key
- 设置环境变量 `DEEPSEEK_API_KEY`

可选环境变量：

```bash
DEEPSEEK_API_KEY=你的key
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-chat
```

## 主要功能

- 课程管理：课程增删改查、CSV 导入导出、学期和类别筛选、课程搜索
- GPA 分析：标准 4.0 绩点、加权平均、算术平均、学期趋势
- 培养方案审计：读取 `training_plans/` 中的培养方案，匹配已修课程和学分缺口
- 经历管理：项目、科研、竞赛、实习和其他经历的分类管理
- 荣誉奖项：奖项、证书、奖学金等记录管理
- 简历工作台：选择展示课程，生成 HTML 和 Markdown 简历，支持 AI STAR 改写经历
- 实习追踪：记录公司、岗位、状态、截止日期和准备情况，提示临期事项
- AI 顾问：结合个人数据、课程、经历、培养方案和投递记录回答发展规划问题
- 编程练习：本地算法题库、AI 讲解、提示、代码评审和随机出题

## 项目结构

```text
PDPTool-python/
├── main.py                    # 应用入口
├── requirements.txt           # Python 依赖
├── pdptool.db                 # 本地 SQLite 数据库，运行后生成或更新
├── pdptool_config.json        # 本地配置，例如 DeepSeek API Key
├── grades.csv                 # 示例成绩数据
├── training_plans/            # 培养方案 Markdown
├── coding_problems/           # 编程练习题目 Markdown
├── assets/                    # 图片资源
├── tests/                     # pytest 测试
└── src/
    ├── models/                # 数据模型和简单转换
    ├── database/              # SQLite 连接、迁移、仓储
    ├── services/              # 业务逻辑、AI 调用、导入导出、GPA、简历生成
    ├── views/                 # PySide6 界面、弹窗、组件
    └── utils/                 # 常量、主题样式、Markdown 渲染
```

### 分层职责

- `models/`：定义课程、经历、荣誉、学生信息、实习投递等数据结构。
- `database/`：负责数据库连接、建表迁移和各表 CRUD。
- `services/`：负责非 UI 业务逻辑，例如成绩计算、培养方案审计、简历生成、AI 请求、数据导入导出。
- `views/`：负责界面布局、用户操作、弹窗提示和信号连接。
- `utils/`：放通用常量、主题样式和轻量工具函数。

## 常用数据文件

- `pdptool.db`：主数据库。删除后重新运行会重新初始化，但已有数据会丢失。
- `pdptool_config.json`：本地配置文件，可能包含 API Key，不建议提交到公开仓库。
- `training_plans/*.md`：培养方案来源文件。
- `coding_problems/*.md`：编程练习题库，每个文件是一道题。
- `grades.csv`：课程导入示例。

## 测试与检查

```bash
python -m compileall -q src
python -m pytest tests -q
```

当前测试主要覆盖模型、GPA、数据导入导出、培养方案审计、发展分析和实习投递逻辑。界面交互仍建议手动打开应用检查。

## 打包

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name PDPTool main.py
```

打包后如果需要默认题库、图片、培养方案等资源，需要确认 `assets/`、`coding_problems/`、`training_plans/` 等目录被一起包含。

## 维护建议

- 不要把 UI 逻辑、数据库读写和业务计算混在同一个函数里。
- 新增功能时优先放到现有服务或模型中，只有重复明显时再抽公共抽象。
- 修改课程成绩逻辑时注意通过制课程：通过制用 `Course.is_pass_fail` 判断，不应只看分数是否等于 60。
- AI 功能失败时应给出可读错误，不应阻塞主界面。
- 提交前建议清理 `__pycache__/`、临时预览文件和本地数据库备份。
