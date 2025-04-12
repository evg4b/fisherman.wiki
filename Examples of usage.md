# Examples of usage

This document contains a quite complex example of how to use fisherman,
which may not be entirely clear from the documentation

## Commit Message Validation Based on Branch Name

Extract an issue number from your branch name and automatically enforce it as a prefix in commit messages.

```toml .fisherman.toml
extract = ["branch?:^(?<IssueNumber>PROJ-\\d+)-.*$"]

[[hooks.commit-msg]]
type = "message-prefix"
when = "is_def_var(\"IssueNumber\")"
prefix = "{{IssueNumber}}: "
```

**How it works:**

- For branch `PROJ-1234-fix-bug`, commits must start with `PROJ-1234: `
- If the branch doesn't match the pattern, no prefix is required
- The `?` in the extract rule makes this pattern optional