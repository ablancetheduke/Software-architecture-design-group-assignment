# PDPTool 答辩讲稿

## Slide 1: 封面
各位老师好，我今天汇报的项目是 **PDPTool——大学生个人发展规划工具**。这是一个面向大学生的个人发展管理平台，提供桌面版和Web版双入口，集成AI智能分析和简历可视化导出功能。

---

## Slide 2: 目录
本次汇报按照软件工程课程设计的评分标准，分为十个部分：从需求分析、架构设计、设计模式，到详细设计、基础功能、创新拓展，再到运行效果、技术困难与方案、安全稳定性，最后是过程管理规范。

---

## Slide 3: 需求分析 幕封
首先进入需求分析。我们的核心问题是：大学生在学分管理、简历制作、实习追踪方面存在哪些真实痛点？

---

## Slide 4: 核心痛点
第一个痛点——**修了多少学分不知道**。必修课、选修课、通识课各类别学分要求不同，学生很难手工统计自己各模块还差多少。

第二个痛点——**培养方案看不懂**。40多页的PDF，课程代码和模块划分复杂，不知道哪门课对应哪个毕业要求。

第三个痛点——**简历数据散落**。成绩在教务系统、项目在GitHub、证书在文件夹里，写简历时到处翻找。

第四个痛点——**GPA趋势不透明**。教务系统只显示一个总数字，看不到每学期的变化趋势，无法做成绩分析。

---

## Slide 5: 解决方案
针对这些痛点，我们设计了四个核心解决方案：分类学分仪表盘、培养方案智能匹配、简历一键导出、GPA多维度分析。每项都精准对应一个痛点。

---

## Slide 6: 架构设计 幕封
接下来是系统架构设计。

---

## Slide 7: 系统整体架构
我们的架构采用六层分层设计。从上到下依次是：双入口层（桌面端+Web端）、视图层、业务逻辑层、数据访问层、持久层。核心理念是「一份核心逻辑(src/)，两个入口」。services/和database/目录完全零GUI依赖，桌面版和Web版各自只写薄薄的视图/路由层，所有业务逻辑复用。

依赖方向严格向下：views → services → repositories → database，下层不依赖上层。

---

## Slide 8: 数据存储设计
数据库方面，我们选择了SQLite。为什么不用MySQL？因为这是桌面应用——SQLite零配置、单文件、无需额外服务器，完美匹配场景。数据库文件pdptool.db就在项目根目录。

七张核心表：student（学生信息）、courses（课程成绩）、experiences（经历）、achievements（荣誉）、roles（组织角色）、internship_applications（实习追踪）、curriculum_plan_chunks（培养方案知识库）。

每张表使用自增整数主键。courses表的关键字段包括name（课程名）、code（课程代码）、credit（学分）、grade（百分制成绩）、semester（学期）、category（分类：必修/选修/通识）。

迁移机制通过_schema_version表实现，当前版本v4，按版本号递增执行，已执行的迁移永不重复。

---

## Slide 9: 技术栈
桌面GUI用PySide6，Web服务用FastAPI+Jinja2，数据库用Python内置的SQLite3，AI引擎用DeepSeek的OpenAI兼容API，可视化用Matplotlib，简历导出支持HTML/Markdown/JSON/PDF四种格式。

---

## Slide 10: 设计模式 幕封
接下来讲我们如何应用设计模式来保证代码的可维护性和可扩展性。

---

## Slide 11: Strategy策略模式
GPA计算是策略模式的典型应用场景。GPA有多种算法：标准4.0绩点制、加权平均分、算术平均分。我们定义了GpaStrategy抽象基类（含grade_to_point和description两个抽象方法），然后实现Standard40Strategy、WeightedAverageStrategy、ArithmeticAverageStrategy三个具体策略。GpaCalculator作为上下文，提供set_strategy()方法在运行时切换算法。

这样新增一种算法只需新增一个策略类，完全符合开闭原则——对扩展开放，对修改封闭。

---

## Slide 12: Repository + Singleton + MVC + Observer
Repository模式：8个仓库类继承BaseRepository，每个仓库类封装一张表的CRUD操作。这使得数据访问逻辑集中管理，业务层不需要直接写SQL。

Singleton模式：DatabaseConnection使用双重检查锁定实现线程安全的单例，全应用共享一个sqlite3连接，避免文件锁冲突。

MVC模式：Model是models/目录的dataclass纯数据类，View是views/目录的QWidget子类，Controller是services/目录的纯逻辑层。

Observer模式：通过PySide6的Signal/Slot机制，CourseView修改数据后自动emit data_changed信号，GpaView、DashboardView、ResumeView自动刷新。ExperienceView和AchievementView同理。

---

## Slide 13: 详细设计 幕封
进入详细设计部分。

---

## Slide 14: 核心模块数据流
数据从输入到输出单向流动：用户数据输入（CSV/表单）→持久化（Repository→SQLite）→业务计算（GPA/学分审计/Insight分析）→AI增强（DeepSeek+RAG）→结果输出（仪表盘/简历/备份）。

AI层可选——未配置API Key时自动降级为本地分析，不影响核心功能使用。

---

## Slide 15: 学分审计算法
这是本项目的核心算法。CurriculumAuditor实现三层匹配策略：

第一层：解析培养方案Markdown文件，用正则提取模块、课程代码和学分要求。

第二层：将学生课程按代码建立dict，实现O(1)查找。

第三层：逐模块匹配——代码精确匹配优先（BDT220==BDT220），失败则名称模糊匹配（normalize函数去除空格/括号/标点后子串包含判断），再失败则关键词兜底（如"马克思"→政治理论类）。

最后用used_course_ids Set确保去重——每门课只计一次分。

核心挑战：培养方案的"程序设计基础"和教务系统的"Python程序设计"名称不一致。解决方案是_normalize_name函数：去掉所有空格括号标点→转小写→子串匹配。

---

## Slide 16: 基础功能 幕封
基础功能部分。

---

## Slide 17: 功能矩阵
七大基础功能：课程管理（CSV导入、手动添加、搜索过滤）、GPA分析（三种算法实时切换、学期趋势图）、学分审计（13个分类逐一匹配、进度条展示）、简历工作台（可视化编辑、四种格式导出）、学生画像、经历管理、荣誉奖项管理。

---

## Slide 18: CSV导入案例
重点展示数据导入方式。支持两种：CSV文件上传和直接粘贴表格内容。CSV列名为中文（课程名、代码、学分、学期、成绩、类别），也兼容英文表头。

智能列映射：按表头名称动态识别列位置，不强制列顺序。Tab/逗号/空格分隔自动检测。

**已知争议**：当前import_batch()直接INSERT没有去重逻辑，重复导入同一CSV会产生重复记录。这里我诚实地说——这是一个已知问题。解决方案我已设计了三种：方案一是导入前按name+semester查重跳过；方案二是数据库加UNIQUE约束；方案三是弹窗让用户选择覆盖/跳过/保留两者。推荐方案一+三的组合。

---

## Slide 19: 简历导出链路
四步流程：录入数据→打开简历工作台→可视化编辑→导出。compute_default_options()自动聚合最佳数据：成绩最高的8门课作为核心课程、按exp_type分类填实习/项目、荣誉自动进入竞赛获奖区。

四种导出格式：HTML（浏览器查看）、Markdown（GitHub Pages）、JSON（API集成）、PDF（正式投递，桌面端QPrinter，Web端降级为HTML下载）。

---

## Slide 20: 创新拓展 幕封
创新拓展功能是我们区别于同类工具的核心竞争力。

---

## Slide 21: AI智能助手
这是我们最核心的创新功能。将培养方案切分为结构化chunks存入数据库，用户提问时按专业+年级检索相关片段，与学生数据一起注入System Prompt传给DeepSeek API。这就是RAG（检索增强生成）——AI可以精确回答"我还差多少学分""某模块还需要修什么"。

System Prompt精心设计了五个行为域（学分审计/GPA分析/简历优化/实习策略/技能提升），各自独立的行为准则。严厉禁止行为也明确写入了Prompt：不编造课程代码、不推荐不存在的课程——数据不足时直接告诉用户去哪补充。

API Key管理采用零硬编码设计：优先读取环境变量→配置文件→空字符串降级提示。代码可安全公开分享。

---

## Slide 22: 编程练习 + 实习追踪 + 萌宠交互
编程面试备战：Markdown题库 + AI讲解思路 + 代码审查 + 分层提示 + 题目生成。后台QThread防止UI卡死。

实习投递看板：从待投递到Offer的完整状态流转，截止日期提醒，面试笔记记录。

桌面萌宠交互：右下角浮动可爱角色，默认半隐藏，鼠标悬停弹出，点击呼出AI助手——这是一种创新的UX设计，降低用户使用AI功能的门槛。

双平台部署和综合发展评估（InsightAnalyzer四维度评分）也是重要的创新点。

---

## Slide 23: 运行效果 幕封
进入运行效果展示。

---

## Slide 24: 桌面端效果
四个核心页面：Dashboard（总览）、Courses（课程管理）、GPA（成绩分析）、Resume（简历工作台）。每个页面都有详细的功能描述。

---

## Slide 25: Web端路由与功能
Web端8个路由，与桌面端功能一一对应。共享同一套核心代码。部署方式灵活——本地运行或Render公网部署。

---

## Slide 26: 技术挑战 幕封
现在讲开发过程中遇到的核心困难和我们的思考过程。

---

## Slide 27: 困难一：课程名称模糊匹配
这个问题前面提到过。解决方案是三层匹配策略+_normalize_name函数。核心代码已在PPT中展示。

---

## Slide 28: 困难二&三：双平台复用 + 无头PDF导出
双平台复用问题：PySide6和FastAPI有完全不同的UI框架。解决方案是严格分层——services/和database/零GUI依赖。

无头PDF导出问题：云平台没有桌面环境，QPrinter初始化会失败。解决方案是try/except降级——成功则返回PDF，失败则返回HTML。这不是最终方案，但体现了"先保证能跑，再逐步优化"的工程思维。

核心经验：接口隔离大于代码共享——一层依赖越少，复用范围越广。降级策略大于完美方案。

---

## Slide 29: 安全与稳定性 幕封
安全与稳定性保障。

---

## Slide 30: 安全防护体系
四大安全领域：
- API密钥安全：零硬编码，环境变量>配置文件>降级提示
- 输入验证：表单校验、CSV容错、HTML转义防XSS、SQL参数化防注入
- 错误处理：timeout限制、HTTPError捕获、自动重试、启动不阻塞
- 数据安全：参数化查询、with语句文件管理、异常默认值、迁移版本化

---

## Slide 31: 六道防线
六道防线覆盖了从数据层到UI层的全栈保护。特别说明：
- 防线5（端口冲突自愈）：这是一个很小的细节，但体现了工程素养——用户体验不能因为"端口被占用"这种小事而中断
- 防线6（动画内存管理）：Python的GC会回收没有引用持有者的对象，如果不把QVariantAnimation保存在MainWindow属性上，动画会在执行到一半时被回收

---

## Slide 32: API密钥替换指南
这是面向用户的实际操作指南。两种方式：
1. 环境变量（生产环境推荐）
2. pdptool_config.json（桌面端便捷）

都有完整的代码示例。配置文件已加入.gitignore，不会被提交。

---

## Slide 33: 过程管理规范 幕封
项目过程管理。

---

## Slide 34: 项目管理实践
Git版本管理：完整提交历史、中文commit message、正确的.gitignore配置。

测试体系：7个测试文件覆盖所有核心模块。

文档注释：每个.py文件有docstring、关键方法有文档说明。

部署发布：requirements分离、Render一键部署、启动信息打印。

卓越实践：类型注解、dataclass、上下文管理器、单例模式、import分组排序。

---

## Slide 35: 项目价值总结与评分对照
代码量约5000行、7张数据表、10+功能页面、2个运行入口、4种设计模式、4种导出格式。

评分对照表展示了我们在每个评分维度上的达成情况。架构设计25分、设计模式10分、系统实现20分、详细设计20分——我们在这四个核心维度上都做了充分准备。

---

## Slide 36: 致谢
感谢各位老师的聆听！PDPTool——让大学生的发展规划更清晰。欢迎提问。

技术栈：Python · PySide6 · FastAPI · SQLite · DeepSeek AI · Jinja2 · Matplotlib
GitHub：ablancetheduke/PDPTool-python
