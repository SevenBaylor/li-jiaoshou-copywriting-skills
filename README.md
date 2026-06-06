# 李叫兽文案方法论 Skills

9 个文案方法论 Agent Skills，蒸馏自《李叫兽精选集：文案不是文字》。

使用 [book2skill](https://github.com/kangarooking/cangjie-skill) + [darwin-skill](https://github.com/alchaincyf/darwin-skill) 蒸馏并优化。

## 安装

将整个仓库克隆到 `~/.claude/skills/` 下，或将各个 skill 目录单独复制。

```bash
git clone https://github.com/SevenBaylor/li-jiaoshou-copywriting-skills.git
cp -r li-jiaoshou-copywriting-skills/* ~/.claude/skills/
```

## Skill 清单

| Skill | 一句话 | 触发示例 |
|-------|--------|---------|
| `x-vs-y-copywriting-diagnosis` | 诊断文案是 X 型自嗨还是 Y 型有效 | "帮我看看这段文案" |
| `ladder-theory` | 属性→利益→心理利益→价值观四级爬升 | "不知道怎么提炼卖点" |
| `anti-self-indulgence-checklist` | 6 种自嗨类型逐条排查 | "这段文案总感觉哪里不对" |
| `x-to-y-copywriting-converter` | 端到端 X→Y 改写器 | "帮我把这段改成 Y 型" |
| `social-currency-5d` | 5 种社交货币驱动内容传播 | "怎么让人转发" |
| `copywriting-concreteness-4d` | 视觉感/数字/情景/对比四维具体化 | "太虚了帮我改具体" |
| `counter-intuition-creativity` | 违背直觉的创意法 | "想不出有创意的角度" |
| `behavior-change-5-levers` | 5 种心理杠杆突破"知道但不做" | "用户知道但就是不做" |
| `cognition-mode-switch` | 小品牌高认知 vs 大品牌低认知 | "小品牌怎么跟大牌竞争" |

## 来源

- 原书：《李叫兽精选集：文案不是文字》李叫兽
- 蒸馏工具：[cangjie-skill (book2skill)](https://github.com/kangarooking/cangjie-skill)
- 优化工具：[darwin-skill](https://github.com/alchaincyf/darwin-skill)
- 蒸馏时间：2026-06-06
- 通过率：9/15 候选（53%）通过 RIA-TV++ 三重验证

## 生态

这些 skill 属于 cangjie-skill 生态——把一本高价值书蒸馏成一组可独立调用的 Agent Skills。

- [nuwa-skill](https://github.com/alchaincyf/nuwa-skill) — 蒸馏人
- [cangjie-skill](https://github.com/kangarooking/cangjie-skill) — 蒸馏书
- [darwin-skill](https://github.com/alchaincyf/darwin-skill) — 进化 skill

## License

MIT
