# go-gemini-mm-live

> [!NOTE]
> **Archived:** This repository was a December 2024 prototype experimenting with Go, WebSockets, and early `google.golang.org/genai` (`gemini-2.0-flash-exp`). It has been superseded by [**`ghchinoy/livebridge`**](https://github.com/ghchinoy/livebridge) and is preserved here read-only for historical reference.

## Replacement: `livebridge`

Use [**`ghchinoy/livebridge`**](https://github.com/ghchinoy/livebridge) for building browser-to-Gemini Live applications in Go and TypeScript. It provides:

- **Go backend (`github.com/ghchinoy/livebridge`)** — credential-isolated WebSocket switchboard, configurable `OriginPolicy`, `ClientPool`, tool execution (`FuncRegistry` / `ToolRunner`), and an embedded browser bundle (`github.com/ghchinoy/livebridge/browser`).
- **Browser client (`@ghchinoy/livebridge`)** — zero-dependency TypeScript/ESM client supporting 24 kHz Web Audio with barge-in, MSE avatar video, 1 FPS vision, and WebMCP page tools.

### Install `livebridge`

```bash
# Go backend
go get github.com/ghchinoy/livebridge@latest

# Browser client (optional if using github.com/ghchinoy/livebridge/browser)
npm install @ghchinoy/livebridge
```

See the [`livebridge` README](https://github.com/ghchinoy/livebridge#readme) for quickstart examples and documentation.
