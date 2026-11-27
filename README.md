# Kroki for TOS

Kroki renders diagrams from text through an HTTP API. Install the package for your NAS architecture on TOS 7 with Docker Engine.

From the NAS, render a standalone Graphviz example to an SVG file.

```sh
curl -fsS http://127.0.0.1:19231/graphviz/svg \
  -H 'Content-Type: text/plain' \
  --data 'digraph Sample { Source -> Result }' \
  -o sample.svg
```

The package runs the official standalone gateway. Its built-in engines include Graphviz, the BlockDiag family (ActDiag, BlockDiag, NwDiag, PacketDiag, RackDiag and SeqDiag), Bytefield, D2, Ditaa, Erd, GoAT, Lini, Nomnoml, Pikchr, PlantUML and C4-PlantUML, Structurizr, Svgbob, Symbolator, UMLet, Vega, Vega-Lite, WaveDrom and WireViz. Mermaid, BPMN, Excalidraw and diagrams.net require separate companion services.

The gateway uses Kroki's `secure` mode, including the upstream restrictions on external includes and resources. The API binds to NAS loopback. For access from another device, use an authenticated proxy for trusted clients. Send private diagram source in the request body, and manage proxy logs accordingly.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机执行上方命令，在当前目录得到 Graphviz 生成的 `sample.svg`。

安装包运行 Kroki 独立网关，提供上文列出的内置引擎。Mermaid、BPMN、Excalidraw 和 diagrams.net 需要另配对应服务。网关采用上游的 `secure` 模式，按上游规则限制外部引用和资源。API 绑定 NAS 本机回环端口 19231，其他设备可通过带身份验证的代理访问。私有图表源码宜通过请求正文发送。

[Pinned gateway documentation / 固定版本网关文档](https://github.com/yuzutech/kroki/blob/v0.37.1/docs/modules/setup/pages/install.adoc) · [Secure mode / 安全模式](https://github.com/yuzutech/kroki/blob/v0.37.1/docs/modules/setup/pages/configuration.adoc#safe-mode) · [HTTP API / HTTP 接口](https://docs.kroki.io/kroki/setup/usage/) · [Upstream license / 上游许可证](https://github.com/yuzutech/kroki/blob/v0.37.1/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
