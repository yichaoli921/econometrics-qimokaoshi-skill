# 📊 Econometrics Qimokao Skill · 高级计量经济学期末刷题

> **一句话**:在 Claude Code 里说一句"我要刷计量题",你的桌面上就会出现一个 110 题的选择题练习网页。

这是一个 [Claude Code Skill](https://docs.claude.com/en/docs/claude-code/skills),把"高级计量经济学(II)"期末复习题库打包成一个一键生成的网页刷题工具。

## ✨ 功能特性

- 📚 **110 道精选题**:覆盖高级计量经济学 12 个核心章节(面板数据、动态面板、门限回归、分位回归、空间面板、二项选择、Tobit、计数模型、生存分析、PSM/DID、RDD、分位回归等)
- 🎯 **三种刷题模式**:
  - **40 题**(模拟考试,标准 40 分制打分)
  - **20 题**(快速刷题,通勤路上刷一组)
  - **110 题**(全题库刷完,考前终极检验)
- ✅ **即时判分**:每题答完立即显示对错 + 详细解析
- 📊 **历史记录**:正确率走势图(Chart.js 折线图)+ 详细刷题表
- 💾 **本地存储**:历史记录保存在浏览器 localStorage,无需联网也能用
- 🎨 **美观 UI**:渐变色 + 动画 + 响应式设计,刷题不枯燥

## 🚀 安装

### 方式一:一键安装(推荐)

把仓库里的 `econometrics-quiz.skill` 文件拷到 Claude Code skills 目录即可:

**macOS / Linux**:
```bash
mkdir -p ~/.claude/skills/econometrics-qimokaoshi
unzip econometrics-quiz.skill -d ~/.claude/skills/
```

**Windows (PowerShell)**:
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills\econometrics-qimokaoshi"
Expand-Archive -Path econometrics-quiz.skill -DestinationPath "$env:USERPROFILE\.claude\skills\"
```

### 方式二:手动安装

```bash
git clone https://github.com/你的用户名/econometrics-qimokaoshi-skill.git
mkdir -p ~/.claude/skills/econometrics-qimokaoshi
cp -r econometrics-qimokaoshi-skill/SKILL.md ~/.claude/skills/econometrics-qimokaoshi/
cp -r econometrics-qimokaoshi-skill/assets ~/.claude/skills/econometrics-qimokaoshi/
```

## 📖 使用方法

安装后,在 Claude Code 对话中**说以下任何一句**:

- "我要刷计量题"
- "生成选择题练习网页"
- "在桌面生成选择题练习"
- "给我题库"
- "我要做计量经济学的练习"

Claude 会自动在 **`~/Desktop/选择题练习.html`** 生成可刷题的网页,你双击就能在浏览器里开始刷题。

### 浏览器兼容性

✅ Chrome / Edge / Safari / Firefox 任意现代浏览器
⚠️ 首次打开需要联网一次(加载 Chart.js CDN),之后可离线使用

## 📂 仓库结构

```
econometrics-qimokaoshi-skill/
├── README.md                  # 本文件
├── SKILL.md                   # Skill 描述文件(给 Claude 读)
├── assets/
│   └── quiz.html              # 题库模板(81KB,内嵌 110 道题)
└── econometrics-quiz.skill    # 打包好的安装文件(26KB,一键安装用)
```

## 📚 题库章节覆盖

| 章节 | 内容 | 题数 |
|---|---|---|
| 第 2 章 | 线性面板数据模型(FE / RE / Hausman 检验) | 10 |
| 第 3 章 | 动态面板模型(差分 GMM / 系统 GMM) | 10 |
| 第 4 章 | 面板门限及分位数模型 | 10 |
| 第 5 章 | 空间面板回归模型(SAR / SEM / SDM) | 10 |
| 第 6 章 | 二项选择模型(Logit / Probit) | 10 |
| 第 7 章 | 多项选择模型(MNL / 有序选择) | 10 |
| 第 8 章 | 截尾及截断模型(Tobit / Heckman) | 10 |
| 第 9 章 | 计数模型(泊松 / 负二项) | 10 |
| 第 10 章 | 生存分析(Cox / Weibull) | 10 |
| 第 11 章 | PSM 模型及 DID 模型 | 10 |
| 第 12 章 | RDD 模型与分位数回归 | 10 |

## 🤝 适用人群

- 🎓 经济、金融、统计、管理学专业的高年级本科生 / 研究生
- 📖 正在准备"高级计量经济学""Panel Data"等课程的期末考试 / 考研复试
- 🧪 想用选择题快速检验自己计量模型理解程度的自学者

## 🛠️ 自己动手改

如果想调整题库内容(增删题目、修改解析等):

1. 编辑 `assets/quiz.html`
2. 找到 `QUESTION_BANK` 数组(第 505 行附近)
3. 每题格式:
   ```javascript
   {chapter: "第X章 XXX", q: "题目", opts: ["A选项", "B选项", "C选项", "D选项"], ans: "A", exp: "解析"}
   ```
4. 改完重新打包:`python3 -m scripts.package_skill ./econometrics-qimokaoshi` (在 skill-creator 目录下)

## 🙏 致谢

题库来自《高级计量经济学(II)》期末复习资料选择题,涵盖该课程核心知识点。本 skill 把它从纸质/Word 文档转化为可在浏览器中交互刷题的网页,刷题数据本地存储,完全离线可用。

## 📄 License

MIT

---

**作者提示**:本 skill 鼓励独立思考,旨在辅助期末复习。请勿将刷题结果作为评价学习效果的唯一标准 —— 理解计量模型的经济学含义比记住公式更重要。