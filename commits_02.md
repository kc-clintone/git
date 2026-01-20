## History

This section demonstrates how to inspect and customize the Git commit history using different log options.

### Show Full Commit History

Displays the complete commit history, including commit hashes, authors, dates, and messages.

```bash
git log
````

### Show One-Line Condensed History

Shows a compact view of the commit history with abbreviated commit hashes and messages.

```bash
git log --oneline
```

### Show the Last Two Commits

Limits the output to the two most recent commits.

```bash
git log -n 2
```

### Show Commits from the Last Five Minutes

Filters commits created within a specific time range.

```bash
git log --since="5 minutes ago"
```

### Show a Personalized Log Format

Displays commit history in a customized format including:

* Short commit hash
* Commit date
* Commit message
* Branch and tag references
* Author name

```bash
git log --pretty=format:"* %h %ad | %s (%d) [%an]" --date=short
```
