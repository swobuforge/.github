# Swobu

One endpoint for AI clients. Routing, compatibility and failover behind it.

## Repositories & Resources

- [Swobu Core](https://github.com/swobuforge/swobu) — Local-first LLM gateway, multi-cloud provider failover engine, and protocol router.
- [Swobu Claude Code Plugin](https://github.com/swobuforge/swobu-claude-plugin) — Thin Claude Code plugin connecting to the local Swobu daemon.
- [Documentation](https://swobu.com/docs) — Guides, provider integration manuals, and protocol reference.
- [Website](https://swobu.com) — Official homepage.

## Claude Code Setup

Connect Claude Code to Swobu with the official plugin:

```bash
/plugin marketplace add swobuforge/swobu-claude-plugin
/plugin install swobu@swobu
/swobu:setup
/swobu:connect
```
