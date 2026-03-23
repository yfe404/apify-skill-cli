# apify-skill CLI

## Architecture

Single-file CLI (`index.js`) with zero npm dependencies. Uses only Node.js built-ins (fetch, fs, child_process, readline, os, path, url). Published to npm as `apify-skill`.

## How It Works

The CLI manages AI agent skills stored in an Apify Named Key-Value Store (`anything-to-skill-output`). Each skill has 2-3 KVS records:

- `{name}.json` — metadata (skill_name, description, is_multi_file, source_urls, created_at)
- `{name}.md` — skill content (single-file skills)
- `{name}.zip` — packaged skill directory (multi-file skills)

Multi-file skills may also have `{name}___SKILL.md`, `{name}___references___file.md` etc. (KVS keys can't contain `/`, so `___` is used as separator).

The KVS is namespaced per user: `{username}~anything-to-skill-output`.

## Code Structure (index.js)

```
Constants & Config (API_BASE, KVS_NAME, DEFAULT_ACTOR, CONFIG_PATH, SKILLS_DIR)
ANSI Colors (respects NO_COLOR env and TTY detection)
Argument Parser (parseArgs → { command, positionals, flags })
Helpers (die, info, success, warn, confirm, validateSkillName)
API (apiFetch — supports GET/PUT/DELETE/POST)
Auth (resolveStore, requireToken)
Config (loadConfig, saveConfig, resolveActorId)
Commands (listSkills, viewSkill, installSkill, deleteSkill, editSkill, createSkill, setupActor)
Help (HELP object, printGlobalHelp)
Main dispatcher (switch on command)
```

## Key Design Decisions

- **Zero dependencies**: Installs instantly via npx. Uses native fetch (Node 18+).
- **Single file**: No build step, no bundling. Copy-paste deployable.
- **Persistent skill storage**: Skills download to `~/.apify-skill/skills/` (not /tmp) so symlinks from `npx skills add` survive.
- **Config at `~/.apify-skill.json`**: Stores Actor ID from `setup`. Resolution: --actor flag > APIFY_SKILL_ACTOR env > config file > default.
- **Colors on stderr**: Spinner writes to stderr so `--json` output on stdout stays clean for piping.

## Making Changes

1. Edit `index.js` — all logic is in this single file
2. Test locally: `node index.js <command>`
3. Bump version in `package.json`
4. Push to main — GitHub Action auto-publishes to npm if version changed

## Publishing

Publishing happens automatically via GitHub Actions when the version in `package.json` changes on the `main` branch. To publish manually:

```bash
npm publish
```

The `files` field in package.json ensures only `index.js` is included in the npm tarball.

## Testing

No test framework. Test manually:

```bash
# Offline (no token needed)
node index.js --version
node index.js --help
node index.js help create
node index.js install INVALID_NAME    # should error

# Live (needs APIFY_TOKEN)
node index.js list
node index.js view <skill-name>
node index.js edit <skill-name> --description "test"
```

## Gotchas

- `apiFetch` returns `null` on 404 for GET/DELETE, but dies on 404 for PUT/POST
- `confirm()` requires TTY — non-interactive callers must use `--force`
- Multi-file edit requires both `unzip` (to extract) and `zip` (to re-package)
- The `setup` command runs `npx -y apify-cli push` which auto-installs apify-cli
