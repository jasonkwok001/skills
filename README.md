# skills

Agent skills distilled from books, videos and courses（仓颉蒸馏法 / RIA-TV++）。

每个 skill 都是从一部作品里蒸馏出的**可执行方法论**，不是书摘或读后感。

## 技能索引

| Skill | 一句话 | 来源 |
|---|---|---|
| [dsh-fullstack-assembler](skills/dsh-fullstack-assembler/) | 把 DeepSeek Harness 桌面端装配成满配 Agent：生图、生视频、控浏览器、控手机、高质量搜索、远程可看，全程零手写代码 | 《5项能力满配的DeepSeek Harness官方桌面端~》李君陌 · 小红书视频 16:16 |

## 目录约定

```
skills/<skill-slug>/
├── SKILL.md            # YAML frontmatter（name + description）+ RIA++ 六段
├── test-prompts.json   # 压力测试：should_trigger / should_not_trigger / ambiguous
└── references/         # 逐字原文、双平台差异、故障排查
```

## 安装

```bash
# 方式一：直接复制到本机 skills 目录
cp -r skills/<skill-slug> ~/.workbuddy/skills/

# 方式二：DSH / Claude Code 等支持 npx skills 的环境
npx skills add jasonkwok001/skills
```

## 质量红线

1. 每个 skill 必须通过三重验证（跨域佐证 / 预测力 / 独特性）
2. 必须有完整 R/I/A1/A2/E/B 六段
3. 原文引用 ≤150 字/段
4. 必须有 `test-prompts.json`，含诱饵测试
5. `description` 必须明确 trigger 条件
6. 绝不凭空记忆提取——没文本就停下来问
