# SCI论文写作助手 (SCI Paper Writer)

一个专为 **MRI神经影像 / ASD研究** 方向定制的 Claude Code Skill，通过对话引导完成SCI论文的各章节写作。

## 功能

- **逐节写作**：Abstract、Introduction、Methods、Results、Discussion 独立加载，节省context
- **全局信息管理**：通过 `paper-context.md` 记录论文核心信息，所有章节写作共享
- **引导式建档**：首次使用时，通过对话逐步完善研究信息，生成 `paper-context.md`
- **领域专属**：针对 rs-fMRI、结构像、DTI 分析，内置 ASD 神经影像规范与checklist
- **投稿准备**：期刊推荐、Cover letter、审稿意见回复模板

## 安装

1. 克隆本仓库

```bash
git clone https://github.com/982923998/Writing-sci.git
```

2. 在 Claude Code 中安装 skill

```
/install-skill /path/to/Writing-sci/sci-paper-writer.skill
```

## 使用

在你的论文项目目录下启动 Claude Code：

```bash
cd ~/your-paper-project
claude
```

然后直接说：

> "开始写论文" → 引导创建 `paper-context.md`
>
> "帮我写摘要" / "帮我写引言" / "讨论怎么写" → 按章节写作
>
> "润色这段话" / "这句话用英文怎么说" → 中英翻译与润色
>
> "选什么期刊" / "帮我写cover letter" → 投稿准备

## 工作流

```
首次使用
  └─ 加载 context-setup.md → 对话建立 paper-context.md

每次写作
  ├─ 加载 paper-context.md（全局：研究问题/方法/发现/结论）
  └─ 加载对应章节指南（结构 + checklist + 写作骨架）
```

## Skill 结构

```
sci-paper-writer/
├── SKILL.md                          # 触发逻辑与工作流
├── references/
│   ├── context-setup.md              # 引导建立 paper-context 的对话流程
│   ├── section-abstract.md           # 摘要写作指南
│   ├── section-introduction.md       # 引言写作指南
│   ├── section-methods.md            # 方法写作指南
│   ├── section-results.md            # 结果写作指南
│   ├── section-discussion.md         # 讨论写作指南
│   └── submission-guide.md           # 期刊选择与投稿材料
└── assets/
    └── paper-context-template.md     # 全局信息模板
```

## 适用方向

- MRI模态：rs-fMRI、T1结构像、DTI/DWI
- 分析方法：功能连接、VBM、皮层厚度、图论分析、TBSS、机器学习分类
- 研究人群：ASD vs 典型发育对照组；支持 ABIDE/ABIDE-II 数据集
- 工具链：FSL、SPM12、FreeSurfer、fMRIPrep、AFNI、MATLAB、Python

## 推荐期刊

| 期刊 | 影响因子 | 定位 |
|---|---|---|
| Brain | ~14 | 临床神经科学，高影响力 |
| Molecular Autism | ~8 | ASD专属，开放获取 |
| NeuroImage | ~5.7 | 神经影像方法与发现 |
| Human Brain Mapping | ~4.8 | 功能/结构MRI |
| Autism Research | ~4.5 | ASD临床研究 |
| NeuroImage: Clinical | ~4.0 | 临床神经影像，开放获取 |

## License

MIT
