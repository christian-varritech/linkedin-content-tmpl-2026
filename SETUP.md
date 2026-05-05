# Setup Notes - Composio Integrations

## Authentication Required

The Composio CLI needs authentication to access Notion and GitHub integrations.

### To Authenticate:

```bash
composio login
```

This will open a browser for OAuth flow.

## Manual Setup (if CLI auth not available)

### Notion Integration

1. Go to https://platform.composio.dev
2. Connect Notion integration
3. Create a database or page for content tracking
4. Use Composio action to create pages:

```bash
composio actions use-case "create notion page"
composio execute NOTION_CREATE_PAGE \
  --params '{"database_id":"YOUR_DB_ID","properties":{"Name":"Content Title"}}'
```

### GitHub Integration

Already completed via GitHub CLI:
- Repo: https://github.com/christian-varritech/linkedin-content-tmpl-2026
- Content pushed with templates and sample post

## Alternative: Direct Notion API

If Composio auth is problematic, use Notion API directly:

```bash
# Install notion-cli
npm install -g notion-cli

# Set token
export NOTION_TOKEN=your_integration_token

# Create page
notion pages create --parent database_id --properties '{"Name":{"title":[{"text":{"content":"Content Title"}}]}}'
```

---

## What Was Completed

✅ Content idea generated (AI agents/actionbots theme)  
✅ LinkedIn post written (hook, body, CTA, hashtags)  
✅ Saved to memory: `/Users/christianvarriale/.openclaw/workspace-pm/memory/content-queue/2026-05-05-linkedin-ai-agents.md`  
✅ GitHub repo created: https://github.com/christian-varritech/linkedin-content-tmpl-2026  
✅ Templates and content pushed to repo  
⏳ Notion integration pending (requires browser-based OAuth)

## Next Steps

1. Run `composio login` to authenticate
2. Connect Notion integration in Composio platform
3. Create content tracking database in Notion
4. Run: `composio execute NOTION_CREATE_PAGE` with content details
