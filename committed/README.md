# TryHackMe: Committed

Room: https://tryhackme.com/room/committed

## Summary

The room supplies a zip file containing a Git repository. A secret was committed to the repository at some point and later removed, but Git history still holds it. I unzipped the archive, searched the full commit history for the flag format with `git log -G`, and recovered the flag from an old commit's diff.

| Result | |
|---|---|
| Flag | `flag{***}` (redacted) |
| Technique | Searching Git history for removed secrets |
| Tools | `unzip`, `git` |

## Environment

| | |
|---|---|
| Room | [Committed](https://tryhackme.com/room/committed) (TryHackMe) |
| Machine | Ubuntu VM provided by the room (`thm-comitted`) |
| Working directory | `~/commited/` |
| Scope | Authorized: a TryHackMe room built for this exercise |

## Methodology

1. Unzip the archive.
2. Move into the repository.
3. Search every commit's diff for the flag format.

### 1. Locate and extract the archive

The room puts `commited.zip` in `~/commited/`.

![commited.zip in the file manager](images/01-zip-in-file-manager.png)

```bash
unzip commited.zip
```

![Running unzip](images/02-unzip.png)

### 2. Enter the repository

The archive extracts to a `commited` directory. Its `.git` folder is the repository's full history, so everything ever committed is stored there even if the working tree no longer shows it.

```bash
ls
cd commited/.git/
```

![Directory listing and cd into .git](images/03-ls-and-cd-git.png)

### 3. Search the history for the flag

```bash
git log -G 'flag\{' --all -p
```

- `-G 'flag\{'` shows only commits whose diff adds or removes a line matching the regex. The `\{` escapes the brace.
- `--all` searches every branch and ref, not just the checked-out one.
- `-p` prints each matching commit's patch, so the matching line is visible.

![git log search command](images/04-git-log-search.png)

The search matched a commit whose diff removed a hardcoded `password` assignment. The removed line (prefixed with `-` in the patch) contains the flag. The flag value is blacked out in the screenshot.

![Removed password line containing the flag, redacted](images/05-flag-output-redacted.png)

Flag: `flag{***}` (redacted)

## Findings

| # | Finding | Impact | Fix |
|---|---|---|---|
| 1 | A hardcoded password was committed to the repository and later removed | Anyone with a copy of the repo can read it from history | Rotate the secret. Removing it in a later commit does not delete it from history |

## Remediation

- Treat any secret that was ever committed as compromised and rotate it.
- To purge it from history, rewrite the repository with `git filter-repo` or BFG Repo-Cleaner, then force-push and have collaborators re-clone.
- Prevent recurrence with a pre-commit secret scanner such as `gitleaks` or `git-secrets`.

## Takeaways

- Deleting a file or line in a new commit only hides it. Old commits still contain it.
- `git log -G <regex> --all -p` is a quick way to hunt for secrets across the full history.
