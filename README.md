# khemoo-claude-plugins

Khemoo's Claude Code plugin marketplace. A thin marketplace repo that lists
plugins published from elsewhere — the plugins themselves live in their own
repos.

## Install

```text
/plugin marketplace add kickthemoon0817/khemoo-claude-plugins
```

## Plugins

### `simul` — 3D simulation and DCC skills

Auto-configures Unreal Remote Control, launches the editor headless,
and exposes scene / physics / material / script tools for Isaac Sim,
Unreal Engine, Blender, and USD through Claude Code skills + an MCP
server.

```text
/plugin install simul@khemoo
```

Source: <https://github.com/kickthemoon0817/simul>

### `khemoo-skills` — Version control pipeline (`khemoo-vc`)

Micro-unit commits, multi-role subagent PR review, and semver
releases / tags.

```text
/plugin install khemoo-skills@khemoo
```

Source: <https://github.com/kickthemoon0817/khemoo-skills>

## Adding a plugin

Edit `.claude-plugin/marketplace.json` — append an entry to `plugins[]`
with at minimum a `name`, `description`, and `source` (typically
`{"source": "github", "repo": "<owner>/<repo>"}`). Plugin sources do
not need to live in this repo; this manifest just routes Claude Code
at them.

## License

MIT (manifest only — each plugin's own license governs the plugin code).
