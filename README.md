# Yosr Anim

Explain it. Edit it. In any language.

Yosr Anim creates short explainer animations from a prompt in your AI assistant. It can preview frames, render an MP4, and work in English or Arabic, including right-to-left layouts.

This repository is the public plugin package. It points at the remote server and includes usage instructions. It does not contain the rendering engine.

- Try it: [https://anim.yosr.ai/try](https://anim.yosr.ai/try)
- Privacy: [https://anim.yosr.ai/privacy](https://anim.yosr.ai/privacy)
- MCP server: `https://anim.yosr.ai/mcp` (Streamable HTTP, no account or API key)

## Tools

| Tool | What it does |
| --- | --- |
| `get_contract` | Return the scene contract text and hash. |
| `validate_scene` | Validate inline scene JSON; returns ok, summary, and issues. |
| `preview_frame` | Render one preview PNG at `time` seconds (returns image content for the client). |
| `render_scene` | Queue an MP4 render and return its delivery page URL immediately. |
| `get_render_status` | Return the status and delivery page URL of a render. |

`get_contract`, `validate_scene`, `preview_frame`, and `get_render_status` are read-only. `render_scene` queues a render and is not marked read-only.

## Connect

Use the same server URL everywhere: `https://anim.yosr.ai/mcp`. Choose no authentication / no sign-in.

### Claude

1. Open Settings, then Connectors.
2. Add a custom connector.
3. Paste `https://anim.yosr.ai/mcp` and choose no sign-in.

Free Claude accounts can add one custom connector. A directory listing is separate and appears only after review.

### ChatGPT

On Business and Enterprise/Edu, open Plugins, choose Add custom MCP server, paste `https://anim.yosr.ai/mcp`, and select No authentication. A public directory listing is the path for other ChatGPT plans, and it is available only after review.

### Grok

In grok.com, open Connectors, choose New Connector, then Custom, and paste `https://anim.yosr.ai/mcp`.

Grok Bot and Grok Build can use the same URL. Marketplace listing is separate and reviewed.

### Grok Build and Cursor

Add a remote server to MCP configuration:

```json
{
  "mcpServers": {
    "yosr-anim": {
      "url": "https://anim.yosr.ai/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "yosr-anim": {
      "type": "http",
      "url": "https://anim.yosr.ai/mcp"
    }
  }
}
```

## Skill

`skills/yosr-anim/SKILL.md` is the usage guide, synced with [https://anim.yosr.ai/skill.md](https://anim.yosr.ai/skill.md).

## Free tier

- Up to 30 seconds per scene, then a short Yosr Anim end card.
- Free videos carry a watermark and expire after 48 hours.
- Anyone with the unlisted link can view the video and its scene. Do not submit confidential or sensitive content.

## Support

Email [support@yosr.ai](mailto:support@yosr.ai).

## License

MIT. See [LICENSE](LICENSE).
