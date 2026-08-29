# How to install

## OpenCode

### Install

Add the plugin to your `opencode.json`:

```json
{
  "plugin": ["./.opencode/plugins/i-have-autism.mjs"]
}
```

Or copy/paste into your CLI prompt:

```
Install the i-have-autism skill/plugin from https://github.com/your-username/i-have-autism, refer to the repo's AGENTS.md for instructions.
```

### Verify

Type `/i-have-autism` in a new session. The skill activates for that session.

### Always-on (optional)

```bash
touch ~/.config/opencode/.i-have-autism-always
```

Back to on-demand:

```bash
rm ~/.config/opencode/.i-have-autism-always
```

### Uninstall

Remove the plugin line from `opencode.json`.

Or disable always-on: `rm ~/.config/opencode/.i-have-autism-always`

---

## Claude Code

### Install

```bash
claude plugin marketplace add your-username/i-have-autism
claude plugin install i-have-autism@i-have-autism
```

Type `/i-have-autism`.

### Verify

```bash
claude plugin list
```

### Update

```bash
claude plugin marketplace update i-have-autism
```

### Uninstall

```bash
claude plugin uninstall i-have-autism
claude plugin marketplace remove i-have-autism
```

### Always-on (optional)

```bash
touch ~/.claude/.i-have-autism-always
```

Back to on-demand:

```bash
rm ~/.claude/.i-have-autism-always
```

---

## Codex

### Install

```bash
codex plugin marketplace add your-username/i-have-autism --ref main
codex plugin add i-have-autism@i-have-autism
```

Invoke with `$i-have-autism`.

### Verify

```bash
codex plugin list
```

### Uninstall

```bash
codex plugin remove i-have-autism
codex plugin marketplace remove i-have-autism
```

---

## Gemini CLI

### Install (command, opt-in)

```bash
mkdir -p ~/.gemini/commands
curl -fsSL https://raw.githubusercontent.com/your-username/i-have-autism/main/skills/i-have-autism/agents/gemini.toml \
  -o ~/.gemini/commands/i-have-autism.toml
```

Start a new session, type `/i-have-autism`.

### Install (extension, always-on)

```bash
gemini extensions install https://github.com/your-username/i-have-autism
```

### Verify

```bash
gemini extensions list
```

### Uninstall

```bash
gemini extensions uninstall i-have-autism
rm ~/.gemini/commands/i-have-autism.toml
```

---

## GitHub Copilot

Copilot reads Agent Skills natively. Copy the skill folder into any directory Copilot scans:

```bash
git clone https://github.com/your-username/i-have-autism
mkdir -p ~/.copilot/skills
cp -R i-have-autism/skills/i-have-autism ~/.copilot/skills/
```

### Verify

Type `/` in the chat input and confirm `i-have-autism` appears.

### Always-on (optional)

Add to `.github/copilot-instructions.md`:

```markdown
The reader is autistic. Use literal language. No figurative speech. No idioms. No social pleasantries. State everything explicitly. Use consistent, predictable structure. Provide exact values.
```

### Uninstall

```bash
rm -rf ~/.copilot/skills/i-have-autism
```

---

## Hermes

### Install

```bash
hermes skills install your-username/i-have-autism/skills/i-have-autism
```

Type `/i-have-autism`.

### Verify

```bash
hermes skills list
```

### Uninstall

```bash
hermes skills uninstall i-have-autism
```

---

## Kimi Code CLI

### Install

1. Run `/plugins`.
2. Choose **Custom**.
3. Paste `https://github.com/your-username/i-have-autism` and press `Enter`.
4. Choose **Trust and install**.

Use `/skill:i-have-autism` to invoke.

### Uninstall

`/plugins` in Kimi Code session, cursor to **I Have Autism**, press `D`.

---

## Manual install (any tool)

1. Copy `skills/i-have-autism/SKILL.md` to your project's skills directory.
2. Reference it in your tool's configuration.
3. Type `/i-have-autism` to activate.
