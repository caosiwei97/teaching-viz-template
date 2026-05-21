# Teaching Viz Template

Astro + React + WebContainer 教学可视化模板项目。

配合 [teaching-viz](https://github.com/caosiwei97/agent-skills/tree/main/skills/teaching-viz) skill 使用。

## 使用方式

1. Skill 会自动 clone 此模板并生成 `cases/` 内容
2. `pnpm install && pnpm dev` 启动开发服务器
3. 打开 http://localhost:5173 查看教学页面

## 手动使用

```bash
git clone https://github.com/caosiwei97/teaching-viz-template.git my-teaching
cd my-teaching
pnpm install

# 将你的教学案例放入 cases/ 目录
# 每个案例需要: index.mjs, knowledge.md, diagram.mmd, mindmap.md, interactive.html

pnpm dev
```

## 案例结构

```
cases/
├── lib/                    # 共享运行时模块（已包含）
│   ├── mock-model.mjs
│   ├── mock-tools.mjs
│   └── utils.mjs
├── 01-<slug>/
│   ├── index.mjs           # 可执行代码（WebContainer 运行）
│   ├── knowledge.md         # 知识点文章
│   ├── diagram.mmd          # Mermaid 流程图
│   ├── mindmap.md           # Markmap 思维导图
│   └── interactive.html     # 交互演示
└── ...
```
