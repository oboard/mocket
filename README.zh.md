# oboard/mocket

[English](./README.md) | 简体中文

[![版本](https://img.shields.io/badge/dynamic/json?url=https%3A//mooncakes.io/api/v0/manifest/oboard/mocket&query=%24.latest_version&label=mooncakes&color=yellow)](https://mooncakes.io/docs/oboard/mocket) [![GitHub Actions](https://img.shields.io/github/actions/workflow/status/oboard/mocket/check.yaml)](https://github.com/oboard/mocket/actions/workflows/check.yaml) [![许可证](https://img.shields.io/github/license/oboard/mocket)](https://github.com/oboard/mocket/blob/main/LICENSE)

面向 MoonBit 的 Web 框架。

[👉 文档](https://mocket.oboard.fun/) · [简体中文文档源码](https://github.com/oboard/mocket-docs/blob/main/docs/zh/index.md) · [文档源码](https://github.com/oboard/mocket-docs)

## 快速开始

```moonbit
async fn main {
  let app = @mocket.App()
  app.get("/", _ => "Hello, Mocket!")
  app.listen(":4000")
}
```

Mocket 支持 `js`、`wasm` 和 `native` 后端。

### JavaScript 后端

在 Visual Studio Code 中将 MoonBit 的后端设置为 `js`。

命令：`MoonBit: Select Backend` -> `js`

```bash
moon run examples/route --target js
```

### WebAssembly 后端

在 Visual Studio Code 中将 MoonBit 的后端设置为 `wasm`。

命令：`MoonBit: Select Backend` -> `wasm`

```bash
moon run examples/route --target wasm
```

### 原生后端

在 Visual Studio Code 中将 MoonBit 的后端设置为 `native`。

命令：`MoonBit: Select Backend` -> `native`

```bash
moon run examples/route --target native
```

然后访问 <http://localhost:4000>。

## 用法

最小示例：<https://github.com/oboard/mocket_example>

🙌快来吧！🙌

QQ 群号：**949886784**

![QQ 群](qrcode.jpg)
