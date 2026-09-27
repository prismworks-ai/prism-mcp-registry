# Historical planning snapshot

Superseded for new investment on 2026-09-24. Retained for historical requirements; claims below are not revalidated.

# MCP Rust Plugin Registry

Official plugin catalog and directory for discovering MCP plugins.

## Registry Structure

```json
{
  "plugins": [
    {
      "name": "plugin-name",
      "version": "0.1.0",
      "description": "Plugin description",
      "repository": "https://github.com/...",
      "tags": ["category", "type"]
    }
  ]
}
```

## Submitting a Plugin

1. Create your plugin following MCP standards
2. Submit a PR to add your plugin to `registry.json`
3. Include tests and documentation

## Repository

- [GitHub](https://github.com/prismworks-ai/prism-mcp-registry)
- [Browse Plugins](https://github.com/prismworks-ai/prism-mcp-plugins)

## License

MIT License
