---
name: exact-copy-paste
description: Preserve exact opaque or plain text values by moving them as data instead of regenerating them from memory. Use only when Codex must copy or paste tokens, hashes, IDs, keys, URLs, file paths, branch names, error codes, config values, quoted user text, or UI form values exactly as-is. Do not use for normal code writing, refactoring, prose editing, or text that should be modified while being copied.
---

# Exact Copy Paste

## Overview

Treat exact text as bytes to transfer, not prose to rewrite. Prefer tool-assisted extraction, deterministic replacement, clipboard-aware pasting, and byte-for-byte verification whenever a small typo would matter.

## Use Only For Exact Plain Values

Use this skill only when the important work is preserving an existing value exactly as-is.

Good fits:

- API keys, access tokens, JWTs, session IDs, license keys, recovery codes, or one-time codes.
- UUIDs, database IDs, request IDs, trace IDs, build IDs, commit hashes, checksums, or content hashes.
- Long URLs, callback URLs, signed URLs, query strings, webhooks, package registry URLs, or copied browser links.
- File paths, branch names, tag names, release names, image digests, package versions, or container IDs.
- Environment variable values, config literals, CLI flags, quoted error messages, or exact user-provided text for a form.

Do not use this skill for:

- Writing new code, refactoring code, or editing code with semantic changes.
- Copying a code block and modifying names, imports, indentation, types, or logic.
- Rewriting prose, summarizing, translating, formatting, or improving wording.
- Moving ordinary short words or phrases where normal typing is fine.
- Any task where the value should be interpreted, transformed, normalized, or cleaned up.

## Core Rules

- Capture the source once from the most authoritative place available: file contents, command output, selected UI text, API response, or user-provided text.
- Keep exact strings in tool output, variables, temporary buffers, or structured replacements. Do not reconstruct long or opaque strings from memory.
- Preserve casing, whitespace, Unicode, punctuation, escaping, and line endings unless the user explicitly asks to transform them.
- If a task includes both exact values and normal code/prose changes, use this skill only for the exact values and handle the rest normally.
- Avoid exposing secrets or private tokens in chat. Refer to length, prefix/suffix, or a hash when reporting results.
- Verify after transfer with equality checks, not visual similarity.

## File Workflow

1. Locate the source with exact-match tools:

```bash
rg --fixed-strings --line-number 'known-prefix-or-label' path/
sed -n '12,20p' path/to/file
```

2. Prefer structured movement over transcription:

- For short, readable code edits, use `apply_patch` and copy the exact source text from the inspected output.
- For opaque or very long values, use a deterministic script, parser, or command that reads the source and writes the destination without the model spelling the value.
- For JSON, YAML, XML, TOML, plist, SQLite, CSV, DOCX, or other structured formats, use a parser or format-native tool when available.

3. Verify the result:

```bash
cmp source.txt destination.txt
shasum -a 256 source.txt destination.txt
rg --fixed-strings 'exact-value-or-safe-fragment' destination/path
```

When the exact value is sensitive, hash it or compare files directly instead of printing it.

## UI And Clipboard Workflow

Use paste-style UI actions when exactness matters in a browser, terminal, editor, or native app.

- If the source is already selectable in the UI, select it and use the app's copy command when a Computer Use or browser tool is available.
- If the source is in a file or command output, pipe the exact text to `pbcopy` only when clipboard use is appropriate for the task.
- Avoid overwriting the user's system clipboard unless the user asked for copy/paste behavior or there is no safer tool path. If clipboard state matters, say so before using it.
- Paste with the UI paste command, then verify by reading the field value, DOM value, app accessibility tree, saved file, or copied-back text.

Useful macOS checks:

```bash
printf '%s' "$VALUE" | pbcopy
pbpaste | wc -c
pbpaste | shasum -a 256
```

## Exactness Checks

- Use `--fixed-strings` for searches involving literal tokens.
- Compare byte counts before and after moving long text.
- For multiline text, compare hashes or save both sides to temporary files and run `diff -u` or `cmp`.
- For generated patches, re-open the edited lines before finishing.
- If exactness cannot be verified, tell the user what remains unverified.

## Common Pitfalls

- Do not "clean up" smart quotes, repeated spaces, trailing slashes, query strings, or escape characters unless requested.
- Do not paste secrets into final answers or logs.
- Do not assume two visually similar Unicode strings are equal.
- Do not use fuzzy search when the goal is exact transfer.
- Do not rely on a successful paste animation; inspect the resulting value.
- Do not turn ordinary edits into mechanical copy/paste workflows.
