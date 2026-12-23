---
name: update-github-info
description: Updates GitHub information from blog and changelog
on:
  schedule: daily
  workflow_dispatch:
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
---

# Update GitHub Info

## Instructions

You are tasked with updating GitHub information from the latest blog posts and changelog entries.

### Process

1. **Read repository notes**: Start by reading `notes/mona-notes.md` to understand any specific context or requirements.

2. **Fetch latest GitHub information**:
   - Web fetch: https://github.blog/latest/
   - Web fetch: https://github.blog/changelog/
   - Web fetch: https://awesome-copilot.github.com/workflows/

3. **Update content**: Merge the fetched information and update `site/content/github-info.md` with the latest GitHub news, changelog entries, and Awesome Copilot workflows. Include source context for each source.

4. **Create pull request**: Open a pull request with your changes for Mona to review. Use a pull request title that mentions Mona or GitHub Info. Use the safe-outputs feature to propose changes without writing directly to main.

### Notes

- Do not compile this workflow. Only update the markdown file.
- Use web-fetch to read external public guidance from github.blog
- Use GitHub repository API tools to read repository guidance or reference files instead of terminal/CLI commands
- Ensure all changes are properly formatted and consistent with existing content
