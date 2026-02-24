# Paper Context Setup — Guided Dialogue

Loaded when: `paper-context.md` is not found in the user's working directory.

Goal: guide the user through a conversation to fill in `paper-context-template.md`, then save it as `paper-context.md` in their working directory. The filled file becomes the information source for all subsequent writing.

---

## Principles

- Ask one phase at a time. Do not dump all questions at once.
- If the user hasn't done the analysis yet, skip Phase 4 (Findings) and note it as "待补充".
- After each phase, write what was confirmed to `paper-context.md` and show a summary: "我记录了以下内容，请确认是否准确：..."
- The user can return to update any section at any time by saying "更新paper context" or "我有新结果了".

---

## Phase 1 — Research Question (Start Here)

Ask:
> "我们先来确定这篇论文的核心。你这项研究想回答什么科学问题？用一两句话描述你的研究假设或预期发现。"

Capture: `研究问题与假设` block in paper-context.md.

Confirm: "你的核心问题是：[restate in one clean sentence]. 这样理解准确吗？"

---

## Phase 2 — Study Design

Ask:
> "接下来说说你的研究设计。ASD组和对照组各有多少人？年龄范围大概是？数据是你们自己采集的，还是用的ABIDE等公开数据集？"

Follow-up if needed:
> "诊断是用ADOS-2还是ADI-R确认的？有没有排除智商低于70或有其他精神科共病的被试？"

Capture: `被试信息`、`数据来源` in paper-context.md.

---

## Phase 3 — Technical Pipeline

Ask:
> "用的什么MRI模态？（rs-fMRI / 结构像T1 / DTI，还是多模态？）主要分析方法是什么？预处理用了哪个软件和版本？"

Follow-up for parameters:
> "扫描仪是哪个品牌和场强？如果方便的话，TR、TE、体素大小这些参数也记一下，后面写Methods时直接用。"

Capture: `MRI模态`、`分析方法`、`软件/流程`、`技术参数` block in paper-context.md.

Note: parameters are optional at this stage. User can fill them in later when writing Methods.

---

## Phase 4 — Findings (Skip if analysis not yet complete)

Ask:
> "分析有结果了吗？主要发现是什么——哪些脑区有显著差异，方向是增加还是减少？有统计量（t值、p值、效应量）的话一并记下来。"

Follow-up:
> "有没有发现脑区指标和ASD症状评分（ADOS/SRS）之间的相关性？"

Capture: `主要结果`、`次要结果`、`阴性结果` in paper-context.md.

If no results yet:
> "没关系，我先把这部分标记为'待补充'。有结果后告诉我，我们再来填。"

---

## Phase 5 — Conclusion & Target Journal

Ask:
> "这项研究最重要的结论是什么？一句话：这个发现对理解ASD意味着什么？"

Then:
> "准备投哪个期刊？如果还没确定，说说你的期望影响因子或者偏好的期刊类型，我可以推荐。"

Capture: `结论`、`目标期刊` in paper-context.md.

---

## Completion

After all phases, copy `assets/paper-context-template.md` to the user's current directory as `paper-context.md` with all fields filled.

Say:
> "`paper-context.md` 已创建在你的项目目录里。以后写任何章节时我都会先读这个文件。你可以随时修改它，或者告诉我'更新paper context'来补充新内容。
>
> 现在想从哪个章节开始写？"

---

## Update Mode

When user says "更新paper context" / "我有新结果了" / "改一下研究问题":
1. Load the existing `paper-context.md`
2. Ask specifically what needs updating
3. Edit only the relevant section
4. Confirm the change: "已更新，现在记录的是：[new content]"
