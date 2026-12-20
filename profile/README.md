<div align="center">
  <img src="https://raw.githubusercontent.com/mirador-projects/.github/main/profile/assets/icon.png" width="120" height="120" alt="mirador 图标">
  <h1>mirador</h1>
  <p><strong>单文件、离线、零外部请求的只读目录与工作区浏览器</strong></p>
  <p>把任意目录变成一个可浏览、可搜索、可预览的只读站点。Markdown 是一等渲染能力，而不是唯一主题。</p>
</div>

## 仓库

| 仓库 | 说明 |
|---|---|
| [mirador](https://github.com/mirador-projects/mirador) | 主程序。Rust 单文件二进制，内嵌全部 CSS/JS/字体/Worker 资产 |
| [mirador-format-tools](https://github.com/mirador-projects/mirador-format-tools) | 格式化探测工具的各平台预编译归档，主仓库通过 submodule 挂在 `format-tools/` |

## 能力

- **目录与工作区浏览**：统一目录列表、文件类型图标、表头排序、面包屑、文件下载、文件夹打包 zip。
- **Markdown 预览**：comrak 语义基准，支持表格、任务列表、脚注、提示块、TOC、代码复制与图片放大。
- **源码查看**：行号与 `#L<n>` 定位、语法高亮、大文件分块懒加载、源码临时格式化且不写盘。
- **全文搜索**：文件名与 Markdown/文本内容分批扫描，渐进追加结果。
- **HTML 与媒体**：可信根原文直出，未信任 HTML 运行在独立第二 origin；图片、音频、视频内联预览。
- **压缩包与编码**：ZIP/tar/7z 虚拟目录浏览，自动检测 GBK、Shift_JIS、UTF-16 等编码。
- **安全边界**：Trust 门控、严格 CSP、一次性令牌、原生 HTML 第二 origin。
- **离线**：单个可执行文件，不依赖 Node、Python 或任何外部资源。

## 快速开始

```bash
git clone https://github.com/mirador-projects/mirador.git
cd mirador
npm --prefix web ci
cargo build --release

./target/release/mirador --root ./docs --host 127.0.0.1 --port 8000
# 打开 http://127.0.0.1:8000/
```

需要格式化探测工具的预编译二进制时：

```bash
git submodule update --init format-tools
```

使用手册与架构文档见 [mirador/docs](https://github.com/mirador-projects/mirador/tree/main/docs)。

## License

MIT
