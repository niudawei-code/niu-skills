# resume-jd-optimizer

简历与 JD 匹配优化工具。帮你分析简历和岗位描述的匹配度，在不编造经历的前提下优化表达。

## 安装

### 方法 1：克隆整个仓库

```bash
git clone https://github.com/yourname/niu-skills.git
```

然后复制 `resume/resume-jd-optimizer/` 目录到你的 skills 文件夹。

### 方法 2：只下载本 skill

```bash
# 进入你的 skills 目录
cd ~/.agents/skills/

# 克隆后只保留 resume-jd-optimizer
 git clone --depth 1 https://github.com/yourname/niu-skills.git temp-niu \
&& cp -r temp-niu/resume/resume-jd-optimizer ./ \
&& rm -rf temp-niu
```

## 使用步骤

**第 1 步：触发 skill**

在对话中说：
- "帮我优化简历"
- "看看这个岗位匹配度"
- "根据 JD 改一下简历"

**第 2 步：上传简历**

按提示上传你的简历，支持 PDF 或 Word 格式。

**第 3 步：上传 JD 截图**

上传岗位描述（JD）的截图。可以上传多张，会合并分析。

**第 4 步：查看分析报告**

会输出：
- 匹配分数（0-100）
- 优势项 / 缺口项 / 风险项
- 逐项优化建议

**第 5 步：确认优化方案**

逐条审阅修改建议，确认没问题后说"可以改"。

**第 6 步：下载优化后的简历**

会生成一个新文件，例如 `简历_optimized.pdf`，不覆盖原文件。

## 注意事项

- **不编造**：不会虚构你的经历、项目、数据
- **不覆盖原文件**：优化版是单独的新文件
- **格式保持一致**：Word 输出 Word，PDF 输出 PDF
- **需确认才改写**：先看方案，你同意后才动手

## 文件说明

| 文件 | 说明 |
|------|------|
| `SKILL.md` | skill 的核心指令和规则 |
| `README.md` | 本文件，安装和使用说明 |
