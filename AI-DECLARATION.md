---
version: "0.1.1"
level: copilot
processes:
  documentation: copilot
  deployment: copilot
---

## Notes

- This repository holds no code. It holds a README and the `Dalamud/repo.json` manifest that lists the plugins.
- Claude (by Anthropic) edits the README and the manifest at the maintainer's direction, including version and download link updates when a plugin is released. Claude asks before it commits or pushes a manifest change.
- Each plugin has its own repository with its own AI-DECLARATION.md.
