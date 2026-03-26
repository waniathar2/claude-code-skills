# Claude Code Skills

A collection of custom skills and tools for [Claude Code](https://claude.ai/code).

## Skills

### Jacob's Ladder

A pub/sub communication system between Claude Code instances running on the same machine. When you have Claude Code open in multiple projects that depend on each other (e.g., an API server and its client), Jacob's Ladder lets one instance publish changes and another pull them -- no more manually copying context between terminals.

**Features:**
- Automatic discovery of running Claude Code instances
- Publish markdown messages to a specific instance or broadcast to all
- Pull and auto-clear incoming messages
- Large message support via file references
- Claude Code skill for natural language access (`/jacobs-ladder`)

**Tech:** Python, click, psutil

See [`jacobs_ladder/README.md`](jacobs_ladder/README.md) for installation and usage.

## Project Structure

```
claude-code-skills/
└── jacobs_ladder/        # Inter-instance communication tool
    ├── jacobs_ladder/    # Python package
    ├── skill/            # Claude Code skill file
    ├── tests/
    └── pyproject.toml
```

## License

MIT
