# apify-skill

CLI to create, manage, and install AI agent skills powered by the [Anything-to-Skill](https://apify.com/straightforward_understanding/anything-to-skill) Actor.

Transform YouTube videos and websites into actionable AI agent skills — then install them into Claude Code, Cursor, Cline, and 40+ other agents.

## Quick Start

```bash
# Set your Apify token
export APIFY_TOKEN=your_token_here

# List available skills
npx apify-skill list

# Install a skill
npx apify-skill install my-skill

# Create a new skill from a URL
export ANTHROPIC_API_KEY=your_key
export CONTEXT7_API_KEY=your_key
npx apify-skill create https://www.youtube.com/watch?v=... --name my-skill
```

## Commands

### `setup`

Deploy the Anything-to-Skill Actor to your own Apify account.

```bash
npx apify-skill setup
npx apify-skill setup --repo https://github.com/your/fork.git
```

This clones the Actor source and deploys it via `apify-cli push`. The resulting Actor ID is saved to `~/.apify-skill.json` for use by the `create` command.

### `list`

List all skills in your Apify skill store.

```bash
npx apify-skill list
npx apify-skill list --json
```

### `view`

Display skill content without installing.

```bash
npx apify-skill view my-skill
npx apify-skill view my-skill --file references/concepts.md
npx apify-skill view my-skill --json
```

### `install`

Download and install a skill into your AI agents via `npx skills add`.

```bash
npx apify-skill install my-skill
```

Skills are stored persistently at `~/.apify-skill/skills/` so symlinks survive.

### `create`

Generate a new skill from YouTube videos or websites.

```bash
npx apify-skill create https://example.com --name my-skill
npx apify-skill create https://youtube.com/watch?v=... https://docs.example.com
npx apify-skill create https://example.com --prompt "Focus on API usage"
npx apify-skill create https://example.com --no-wait
npx apify-skill create https://example.com --actor user~my-actor
```

| Option | Description |
|--------|-------------|
| `--name, -n` | Skill name (auto-generated if omitted) |
| `--prompt, -p` | Custom instructions for generation |
| `--actor` | Override Actor ID |
| `--no-verify` | Skip technology verification |
| `--no-wait` | Start the run and exit immediately |
| `--install` | Auto-install after generation |

### `edit`

Edit skill content or metadata.

```bash
npx apify-skill edit my-skill                              # Open SKILL.md in $EDITOR
npx apify-skill edit my-skill --file references/setup.md   # Edit a specific file
npx apify-skill edit my-skill --description "New desc"     # Update description
npx apify-skill edit my-skill --rename new-name            # Rename skill
```

### `delete`

Delete a skill and all its associated records.

```bash
npx apify-skill delete my-skill
npx apify-skill delete my-skill --force
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `APIFY_TOKEN` | All commands | Your [Apify API token](https://console.apify.com/account/integrations) |
| `ANTHROPIC_API_KEY` | `create` | Your Anthropic API key |
| `CONTEXT7_API_KEY` | `create` | Your Context7 API key |
| `APIFY_SKILL_ACTOR` | Optional | Override which Actor `create` uses |

## Configuration

The CLI stores configuration in `~/.apify-skill.json` (set by `setup`):

```json
{
  "actorId": "youruser~anything-to-skill"
}
```

Actor ID resolution order for `create`:
1. `--actor` flag
2. `APIFY_SKILL_ACTOR` env var
3. `~/.apify-skill.json`
4. Default: `straightforward_understanding/anything-to-skill`

## Global Options

| Option | Description |
|--------|-------------|
| `--help, -h` | Show help (use with any command) |
| `--version` | Show version |
| `--json` | Output as JSON for scripting |

## Requirements

- Node.js >= 18.0.0
- `APIFY_TOKEN` environment variable
- `git` (for `setup` command)
- `unzip` / `zip` (for multi-file skills)

## License

MIT
