# oboard/mocket

English | [简体中文](./README.zh.md)

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A//mooncakes.io/api/v0/manifest/oboard/mocket&query=%24.latest_version&label=mooncakes&color=yellow)](https://mooncakes.io/docs/oboard/mocket) [![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/oboard/mocket/check.yaml)](https://github.com/oboard/mocket/actions/workflows/check.yaml) [![License](https://img.shields.io/github/license/oboard/mocket)](https://github.com/oboard/mocket/blob/main/LICENSE)

A web framework for MoonBit.

[👉 Documentation](https://mocket.oboard.fun/) · [简体中文文档源码](https://github.com/oboard/mocket-docs/blob/main/docs/zh/index.md) · [Docs source](https://github.com/oboard/mocket-docs)

## Quick Start

```moonbit
async fn main {
  let app = @mocket.App()
  app.get("/", _ => "Hello, Mocket!")
  app.listen(":4000")
}
```

Mocket supports `js`, `wasm`, and `native` backends.

### JavaScript Backend

Set the backend of MoonBit to `js` in `Visual Studio Code`

Command: `MoonBit: Select Backend` -> `js`

```bash
moon run examples/route --target js
```

### WebAssembly Backend

Set the backend of MoonBit to `wasm` in `Visual Studio Code`

Command: `MoonBit: Select Backend` -> `wasm`

```bash
moon run examples/route --target wasm
```

### Native Backend

Set the backend of MoonBit to `native` in `Visual Studio Code`

Command: `MoonBit: Select Backend` -> `native`

```bash
moon run examples/route --target native
```

Then visit <http://localhost:4000>

## Usage

Minimum Example: <https://github.com/oboard/mocket_example>

🙌 Come and join us! 🙌

QQ 群号：**949886784**

![QQ 群](qrcode.jpg)
