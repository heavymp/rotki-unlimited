# Refork: clean official Rotki baseline

This repo has been reset so **develop** is a clean copy of official Rotki (upstream `develop`). You can add your API and restart your unlimited efforts from here.

## What was done

1. **Backup** – All previous unlimited/premium work is saved on branch **`backup-unlimited-2025-02-14`** (one commit with fallbacks, bypasses, scripts, docs).
2. **Reset** – **develop** was reset to **upstream/develop** (official Rotki). Your working tree is now clean official code.
3. **Remotes** – `upstream` points to `https://github.com/rotki/rotki.git`; `origin` is your fork.

## Next steps

- **Add your API** – Configure keys / env as needed for your setup.
- **Re-apply unlimited work (optional)** – To bring back the previous unlimited/premium changes:
  - Compare or cherry-pick from `backup-unlimited-2025-02-14`.
  - Or re-implement the bypass/fallbacks on top of this clean base.
- **Update your fork on GitHub (optional)** – To make `origin/develop` match this clean state:
  ```bash
  git push --force-with-lease origin develop
  ```
  Only do this if you want the remote to reflect the refork; it overwrites the previous `origin/develop`.

## Restore from backup

To view or copy files from the backup:

```bash
git show backup-unlimited-2025-02-14 --name-only
git checkout backup-unlimited-2025-02-14 -- path/to/file
```

To switch entirely back to the backup state:

```bash
git checkout backup-unlimited-2025-02-14
```
