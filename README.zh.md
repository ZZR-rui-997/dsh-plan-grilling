# dsh-plan-grilling

开工前对方案本身做分轮拷问：五层拷问问满加事实外派核实，拦住「开头第一步错、后面全返工」。触发词：拷问方案 / 先别动手 / 这个思路行不行。

把 `plan-grilling` 技能打包成 DSH bundle：装一次，技能自动注册进你的 DSH 会话。

## 安装

```
dsh plugin install dsh-plan-grilling
```

## 包内有什么

- `skills/plan-grilling/SKILL.md` — 操作规程正文（中文，带触发词）
- `index.js` — 插件加载时通过 `ctx.skills.register()` 注册技能
- MIT 许可。无遥测、无网络调用。

## 作者

ZZR-rui-997
