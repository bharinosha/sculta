<p align="center">
  <a href="https://bharinosha.github.io/sculta/"><img src="docs/assets/banner.svg" alt="sculta" width="100%"></a>
</p>

<p align="center"><a href="https://bharinosha.github.io/sculta/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# sculta · 给 AI Agent 的 3D 建模引擎

**3D modeling for AI agents.** — 用几行文字描述一个零件，得到**经过校验的 3D 模型 + 预览图 + CAD 文件**。不用 Blender，不用 GPU；纯 Rust、1.2 MB。

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![npm: sculta-3d](https://img.shields.io/badge/npm-sculta--3d-orange)](https://github.com/bharinosha/sculta)
[![keyword](https://img.shields.io/badge/keyword-sculta-7c3aed?style=flat-square)](https://github.com/bharinosha/sculta)

</div>

---

## 它是什么

Sculta 是一个**给 AI Agent 用的 3D 建模引擎**：声明式建模语言 + 检查器 + 导出（GLB / STEP / CAD）+ 预览渲染 + MCP server。
Agent 写几行 `box / cyl / cut`，它给你检查过的实体模型。

- **声明式建模**：`box` / `cyl` / `cut` / `union` … 几行描述
- **自带校验**：几何合法性检查
- **导出**：GLB、STEP、CAD 文件
- **预览渲染**：直接出 PNG
- **MCP server**：Claude / Cursor 等直接调用
- **纯 Rust · 1.2 MB · 无需 Blender / GPU**

## 快速开始

```bash
npx -y sculta-3d eval --out flange.glb --render flange.png <<'EOF'
flange = box(4, 2, 0.4)
mat("steel", color=(0.55, 0.68, 0.85), metallic=0.9)
cut(cyl(0.5, 1))
EOF

# 或从源码构建
cargo build --release
sculta spec                 # 语言速查
sculta eval --out part.glb part.sculta
sculta render --out part.png part.sculta
```

MCP 配置（Claude / Cursor 等）：

```json
{
  "mcpServers": {
    "sculta": { "command": "npx", "args": ["-y", "-p", "sculta-3d", "sculta-mcp", "--root", "/path/to/project"] }
  }
}
```

## 目录

| 路径 | 作用 |
|---|---|
| `crates/` | Rust workspace（core / cli / mcp / render） |
| `docs/` | 文档 |
| `bench/` | 基准 |
| `assets/` | 资源 |

## 常见问题

**sculta 是什么？** — 面向 AI Agent 的 3D 建模引擎：文字描述 → 校验过的模型 + 预览 + CAD。

**需要 Blender / GPU 吗？** — 不需要。

**怎么给 Claude 用？** — 配上面的 MCP server 即可。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
