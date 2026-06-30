# Codex 防失控 Skill 🛡️

> 给 Codex 装上护栏：不瞎猜、不乱改、不跳过验证、不把用户没要求的东西顺手重构掉。

`codex-guardrails` 是一个通用安全与质量控制 Skill。它适合任何需要 Codex 真实执行的场景：改文件、看网页、做 PPT、跑命令、操作浏览器、回答最新信息、检查视频或应用界面。

## 这个 Skill 解决什么？

AI Agent 最常见的事故不是“不会做”，而是：

- 不确定时直接编；
- 明明只要改一处，却顺手重构一堆；
- 没打开文件就说做好了；
- 没看视频却总结视频；
- 没联网却回答最新情况；
- 测试没跑、页面没开、链接没点，就说完成。

这个 Skill 把这些问题变成明确的行为边界。

## 四条核心规则

1. **不确定就查**：不要靠印象赌。
2. **能短就短**：不要用废话掩盖没验证。
3. **没让改的别碰**：尊重用户工作区和未提交改动。
4. **围绕目标验收**：不要机械执行步骤，要确认用户真正要的结果。

## 快速安装

```bash
git clone https://github.com/AuClarke/codex-skill-guardrails.git
cd codex-skill-guardrails
mkdir -p ~/.codex/skills
ln -s "$PWD/codex-guardrails" ~/.codex/skills/codex-guardrails
```

如果已经在仓库目录内：

```bash
mkdir -p ~/.codex/skills
ln -s "$PWD/codex-guardrails" ~/.codex/skills/codex-guardrails
```

## 卸载

```bash
rm ~/.codex/skills/codex-guardrails
```

## 如何触发

```text
Use $codex-guardrails 做这个任务，完成前必须说明验证了什么。
```

也可以作为默认工作方式：

```text
直接帮我改，但不要碰无关文件，最后告诉我怎么检查的。
```

## 验收矩阵

| 任务类型 | 最低验收 |
| --- | --- |
| 本地文件 | 确认路径存在，并检查代表性内容 |
| PPT / 文档 | 能渲染、预览或打开；链接重要时检查链接 |
| 浏览器 / 社媒 | 确认 URL、标题、截图或页面文本 |
| 视频 | 确认时长并采样关键帧 |
| 代码 / 应用 | 跑测试或打开关键流程；没跑要说明 |
| 最新联网回答 | 联网查证并附来源 |

## 使用示例

用户说：

```text
帮我改这个仓库的问题，自己检查，有问题自行修改。
```

Codex 应该至少做到：

```text
范围：只处理相关仓库和文件
证据：读取当前文件和 git 状态
修改：只改发现的问题
验证：运行结构检查、语法检查或页面/文件预览
回报：说明改了什么、验证了什么、没验证什么
```

## 什么时候必须停？

- 要改全局配置；
- 要动账号、授权、Keychain、TCC；
- 要删除、重置、覆盖；
- 要安装用户没要求的工具；
- 发现当前操作可能影响用户其它工作。

## 目录结构

```text
codex-guardrails/
  SKILL.md
  agents/openai.yaml
  references/verification.md
```

## 对别人有什么帮助？

它适合放在团队 AI 使用规范里：不是限制 Agent 能力，而是让 Agent 的执行更可信、更可追溯，也更不容易把小事做成事故。

## License

MIT
