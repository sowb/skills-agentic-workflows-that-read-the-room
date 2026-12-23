---
name: update-github-info
description: Updates GitHub information from blog and changelog
on:
  schedule:
    - cron: '0 * * * *'
  workflow_dispatch:
---

# Update GitHub Info

## Configuration

```yaml
engine: copilot-sdk

tools:
  edit: true
  web-fetch: true

network:
  allowed:
    - github.blog
    - github.com

safe-outputs:
  create-pull-request:
    enabled: true
```

## Instructions

You are tasked with updating GitHub information from the latest blog posts and changelog entries.

### Process

1. **Read repository notes**: Start by reading `notes/mona-notes.md` to understand any specific context or requirements.

2. **Fetch latest GitHub information**:
   - Web fetch: https://github.blog/latest/
   - Web fetch: https://github.blog/changelog/

3. **Update content**: Merge the fetched information and update `site/content/github-info.md` with the latest GitHub news and changelog entries.

4. **Create pull request**: Open a pull request with your changes for Mona to review. Use the safe-outputs feature to propose changes without writing directly to main.

### Notes

- Do not compile this workflow. Only update the markdown file.
- Use web-fetch to read external public guidance from github.blog
- Use GitHub repository API tools to read repository guidance or reference files instead of terminal/CLI commands
- Ensure all changes are properly formatted and consistent with existing content
