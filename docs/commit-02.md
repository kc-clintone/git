#### History

# Show full commit history
git log

# Show one-line condensed history
git log --oneline

# Show last 2 commits
git log -n 2

# Show commits from the last 5 minutes
git log --since="5 minutes ago"

# Show personalized log format
git log --pretty=format:"* %h %ad | %s (%d) [%an]" --date=short
