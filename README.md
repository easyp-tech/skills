# EasyP Skills Marketplace

Hub marketplace for AI agent skill plugins by [EasyP Tech](https://github.com/easyp-tech).

## Install

### Claude Code Marketplace

Add the marketplace once to get access to all EasyP skills:

```bash
/plugin marketplace add easyp-tech/skills
```

Then install any skill:

```bash
/plugin install protoc-gen-mcp-skill
/plugin install protobuf-expert-skill
/plugin install go-yamlvalidator@easyp-skills
```

### Universal CLI (`skills.sh` — Claude Code, Cursor, Antigravity, Codex, Windsurf)

Install individual EasyP skills directly:

```bash
npx skills add easyp-tech/protoc-gen-mcp-skill
npx skills add easyp-tech/protobuf-expert-skill
```

## Skills

| Skill | Repository | Description |
|-------|-----------|-------------|
| `protoc-gen-mcp-skill` | [easyp-tech/protoc-gen-mcp-skill](https://github.com/easyp-tech/protoc-gen-mcp-skill) | Generate and maintain MCP servers (tools, prompts, resources, MCP Apps UI, OAuth 2.1/JWKS) from protobuf in Go, Python, TypeScript/JS, Java, Kotlin, and Swift with `protoc-gen-mcp` and EasyP v1 |
| `protobuf-expert-skill` | [easyp-tech/protobuf-expert-skill](https://github.com/easyp-tech/protobuf-expert-skill) | Protocol Buffers design and EasyP CLI v1 (`protobuf.mod`, `easyp.yaml`, `easyp.gen.yaml`, 44 lint rules, breaking checks, `plugins.easyp.tech` remote plugins, `v0 → v1` and `buf` migration) |
| `go-yamlvalidator` | [Yakwilik/go-yamlvalidator](https://github.com/Yakwilik/go-yamlvalidator) | Validate YAML in Go with native schemas, JSON Schema, custom validators, and source-aware diagnostics |

The `go-yamlvalidator` plugin includes the `go-yamlvalidator` skill. Invoke it as `/go-yamlvalidator:go-yamlvalidator`, or ask for help integrating YAML validation in Go.

[go-yamlvalidator verification report](docs/go-yamlvalidator-verification.md) records installation, discovery, executable examples, and agent-behavior checks.
