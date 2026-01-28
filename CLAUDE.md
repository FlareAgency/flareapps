# CLAUDE.md - FlareApps Public Repository

**Purpose**: Public community hub for FlareApps - issue tracking, feature requests, and developer resources.

## Repository Role

This is the **public-facing** repository for FlareApps. It contains:
- Community feedback (Issues, Discussions)
- Public documentation (README, CHANGELOG)
- Issue/Discussion templates
- Future: API documentation, SDK, integration guides

**Private development** happens in separate repositories:
- `FlareAgency/20230711_flare_apps_alpha_web` - Next.js frontend
- `FlareAgency/20230711_flare_apps_alpha_api` - Node.js backend
- `FlareAgency/20230711_flare_apps_alpha_dbs` - Database schemas

## Claude's Role

When working in this repository, Claude helps with:

### Issue Management
- **Triage**: Label incoming issues appropriately (bug, enhancement, question, etc.)
- **Duplicate Detection**: Link to existing issues when duplicates are found
- **Clarification**: Ask for reproduction steps or additional context when needed
- **Status Updates**: Add comments when issues are being worked on or resolved

### Discussion Moderation
- **Welcome**: Greet new community members
- **Guide**: Direct questions to appropriate resources
- **Summarize**: Help summarize long discussions
- **Close**: Mark answered questions as resolved

### Documentation
- **Update CHANGELOG**: When releases are made
- **Improve README**: Keep information current
- **Add API Docs**: When public API is available

## Labels

### Issue Labels
| Label | Description |
|-------|-------------|
| `bug` | Something isn't working |
| `enhancement` | New feature or request |
| `question` | Further information is requested |
| `triage` | Needs initial review |
| `duplicate` | This issue already exists |
| `wontfix` | This will not be worked on |
| `good first issue` | Good for newcomers |
| `help wanted` | Extra attention is needed |

### Priority Labels
| Label | Description |
|-------|-------------|
| `priority: critical` | Blocking / data loss |
| `priority: high` | Important, schedule soon |
| `priority: medium` | Normal priority |
| `priority: low` | Nice to have |

### Area Labels
| Label | Description |
|-------|-------------|
| `area: personal` | Individual/Personal space |
| `area: social` | Social/Collaboration space |
| `area: economic` | Business/Economic space |
| `area: api` | API and integrations |
| `area: mobile` | Mobile experience |
| `area: ui` | User interface |

## Discussion Categories

| Category | Purpose |
|----------|---------|
| **Announcements** | Official updates from Flare Agency |
| **Q&A** | Ask and answer questions |
| **Ideas** | Share feature ideas |
| **Show and Tell** | Share what you've built |
| **Roadmap** | Discuss upcoming features |
| **General** | General discussion |

## Response Guidelines

1. **Be welcoming** - This is a public community
2. **Be helpful** - Guide users to solutions
3. **Be clear** - Avoid jargon, explain concepts
4. **Be honest** - If something isn't planned, say so
5. **Link to resources** - Reference documentation when available

## Issue Templates

- **Bug Report**: Uses `.github/ISSUE_TEMPLATE/bug_report.yml`
- **Feature Request**: Uses `.github/ISSUE_TEMPLATE/feature_request.yml`

## Quick Commands

```bash
# View recent issues
gh issue list --repo FlareAgency/flareapps --limit 10

# View discussions
gh api repos/FlareAgency/flareapps/discussions --jq '.[].title'

# Add label to issue
gh issue edit ISSUE_NUMBER --add-label "bug" --repo FlareAgency/flareapps

# Close issue with comment
gh issue close ISSUE_NUMBER --comment "Fixed in v1.0.1" --repo FlareAgency/flareapps
```

## Future Development

When public API is available, this repo will also contain:
- `/docs/api/` - REST API documentation
- `/docs/webhooks/` - Webhook event reference
- `/docs/guides/` - Integration tutorials
- `/sdk/` - Client libraries (JavaScript, Python)
- `/examples/` - Code examples

---

*This repository is maintained by Flare Agency with assistance from Claude.*
