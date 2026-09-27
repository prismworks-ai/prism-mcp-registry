# prism-mcp-registry

The current `registry.json` is a version 1.0 manifest with an empty `plugins` list and `total_plugins: 0`. This is not an operating marketplace or a trusted software execution service.

Use it only when real supported artifacts need a curated index: pin artifact digest, version, license, maintainer and compatibility evidence. Registry inclusion must not grant runtime authority or bypass local installation policy. Keep the existing empty manifest until entries pass release checks.

See [product strategy](docs/product-strategy.md) and [implementation plan](docs/implementation-plan.md). Existing licensing and contribution terms remain in force.
