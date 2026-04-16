# claude-plugins

Personal Claude Code plugin marketplace maintained by
[Mike Simmons](https://github.com/layerone-mjs). Public so teams across
multiple companies can install from a single source.

## Add this marketplace

```
/plugin marketplace add layerone-mjs/claude-plugins
```

## Plugins served

| Plugin | Description | Pinned to |
|---|---|---|
| [`notebooklm`](https://github.com/layerone-mjs/notebooklm-cc) | Programmatic Google NotebookLM access — notebooks, sources, chat, and artifact generation (podcasts, videos, quizzes, slide decks, etc.). Wraps the community-authored `notebooklm-py` skill. | `v0.1.0` |

## Install a plugin

```
/install-plugin notebooklm from mike-plugins
```

## Publishing a new plugin version

1. Tag the new version in the plugin repo (e.g., `v0.2.0`).
2. Push the tag: `git push origin v0.2.0`.
3. Update the `ref` for that plugin in this repo's
   `.claude-plugin/marketplace.json`.
4. Commit and push. Teams can refresh with
   `/plugin marketplace update mike-plugins`.

Pinning to a git tag (not `main`) means a half-merged change on a plugin
repo can't break someone's session mid-install.
