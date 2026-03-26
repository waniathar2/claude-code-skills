# Jacob's Ladder

Communication bridge between Claude Code instances running on the same machine.

When you have Claude Code running in multiple projects that depend on each other (e.g., API server + client), Jacob's Ladder lets one instance publish changes and another pull them — no more manually copying docs between terminals.

## Install

```bash
pip install -e ".[dev]"
```

## Usage

### Discover other instances
```bash
jacobs-ladder discover
```

### Publish a message
```bash
jacobs-ladder publish --to my-client --message "## API Change\n\nThe /users endpoint now returns..."
jacobs-ladder publish --to my-client --file docs/api-schema.md
jacobs-ladder publish --broadcast --message "Breaking change: auth header format changed"
```

### Pull incoming messages
```bash
jacobs-ladder pull
```

### Check buffer status
```bash
jacobs-ladder status
```

## Claude Code Skill

Copy `skill/jacobs-ladder.md` to your Claude Code skills directory for natural language access:

- "publish this schema change to my-client"
- "check for updates from other projects"
- `/jacobs-ladder` to discover + pull in one go
