# Contributing

Thanks for your interest in improving these notes! All contributions are welcome — typos, broken commands, clearer explanations, more examples, new practice problems.

## Quick PRs (no setup needed)

For small fixes:

1. Click the **pencil icon** on any file on GitHub.
2. Edit the file.
3. GitHub will offer to create a branch + open a PR for you. Click through.

That's it — most typo fixes take 60 seconds.

## Local setup

For larger changes:

```bash
git clone https://github.com/sakshi-2028/Linux.git
cd Linux
git checkout -b fix/short-description

# ... your edits ...

git add path/to/changed/file.md
git commit -m "Fix typo in 04-text-processing/03-grep.md"
git push origin fix/short-description
```

Then open a Pull Request on GitHub.

## What's welcome

✅ Fix typos / grammar / awkward phrasing
✅ Fix broken commands (especially distro-specific quirks: RHEL vs Debian)
✅ Add real-world examples that pull together multiple commands
✅ Add practice problems (and answers in [practice/SOLUTIONS.md](practice/SOLUTIONS.md))
✅ Add missing cross-references between chapters
✅ Improve the explanation when you find one unclear

## What's not

❌ Don't add screenshots / large binary files (these are text-first notes)
❌ Don't add unrelated content (this is a Linux curriculum, not a generic devops cookbook)
❌ Don't reformat large sections just for stylistic preference
❌ Don't replace plain bash examples with framework-specific ones unless adding alongside

## Style guide

- **Plain CommonMark Markdown.** No HTML except for the rare `<details>` / `<table>` where it helps.
- Code blocks must specify the language: ```` ```bash ````, ```` ```ini ````, ```` ```nginx ````.
- All commands should be **runnable** as written. If a placeholder is needed, use `<placeholder>`.
- Mark distro differences explicitly. Example: "On Debian/Ubuntu use `apt`; on RHEL/Fedora use `dnf`."
- Prefer **short paragraphs**, bullets, and tables for lookup-style info.
- Keep tone direct and slightly opinionated where useful. Avoid vague hedging.
- Add a **TL;DR** at the end of long sections. Add **Practice tasks** after key chapters.
- For new sections, follow the existing folder convention: numbered prefix + `kebab-case`.

## Reporting issues

If something's wrong but you don't want to fix it yourself, open an issue:
👉 https://github.com/sakshi-2028/Linux/issues/new/choose

Include:
- The exact file path (e.g., `08-networking/03-ssh.md`)
- The exact command / line at fault
- What you expected vs. what happened
- Your distro and version (`cat /etc/os-release` → relevant fields)

## Code of conduct

Be kind. Disagree on technical merit, never on people. PRs and issues that aren't on-topic, that are abusive, or that try to harvest attention rather than help readers will be closed without discussion.

---

Thanks for making these notes better for the next person learning Linux. 🐧
