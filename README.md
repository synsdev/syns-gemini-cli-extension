# syns-gemini-cli-extension

A [Gemini CLI](https://github.com/google-gemini/gemini-cli) extension for the [Syns](https://syns.dev) multi-agent development platform.

## What it does

| Gemini CLI event | Action |
|:--|:--|
| `SessionStart` | Install/authenticate Syns if needed, then `syns pull --if-repo` |
| `AfterAgent` | `syns push --if-repo -m "<message>"` |

`AfterAgent` fires once after the agent finishes a turn. An empty Syns working tree produces no commit.

## Install

```bash
gemini extensions install https://github.com/synsdev/syns-gemini-cli-extension
```

Restart Gemini CLI after installation. On the next startup, the extension:

1. installs the Syns CLI from `https://install.syns.dev/install.sh` when `syns` is missing (macOS and Linux),
2. locates a newly installed binary by absolute path, so no shell restart is needed,
3. checks `syns whoami` and, when needed, starts `syns login`, which opens the browser and waits for device authorization,
4. pulls the current repository and pushes after each completed agent turn.

Gemini CLI extensions run with the user's permissions. Review the extension before installing it.

## Behavior contract

- Outside a Syns repository, pull and push are silent successful no-ops through `--if-repo`.
- Commands run in the hook event's current working directory; automatic pushes use the message `gemini cli session`.
- Failures are reported as non-blocking system messages; they do not block the agent.
- A push never starts installation or login. If startup setup did not succeed, it skips silently.
- Automatic installation supports macOS and Linux; Windows users must install `syns` separately.
- The extension adds no tools, commands, skills, context, plan sharing, telemetry, or shared adapter layer.

## Development

```bash
node --test test/*.test.mjs
gemini extensions validate .
```

## License

MIT. See [LICENSE](./LICENSE).
