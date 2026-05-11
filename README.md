# Exact Copy Paste

A small Codex plugin that helps agents copy exact opaque values without retyping them.

It is intentionally narrow. Use it for tokens, hashes, IDs, URLs, file paths, branch names, config literals, exact error messages, and form values that need to move byte-for-byte. It explicitly avoids changing normal code-writing, refactoring, or prose-editing behavior.

## What It Adds

- A Codex skill named `$exact-copy-paste`
- Guardrails for when not to use it
- A workflow for extracting, pasting, and verifying exact text

## Install Locally

Place this folder at:

```bash
~/plugins/exact-copy-paste
```

Then add it to `~/.agents/plugins/marketplace.json`:

```json
{
  "name": "exact-copy-paste",
  "source": {
    "source": "local",
    "path": "./plugins/exact-copy-paste"
  },
  "policy": {
    "installation": "AVAILABLE",
    "authentication": "ON_INSTALL"
  },
  "category": "Productivity"
}
```

Restart Codex or enable the plugin from the local plugin list.
