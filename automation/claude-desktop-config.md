# Substack MCP Setup Guide

Connects Claude Desktop to your Substack publication so it can create drafts automatically.

## Prerequisites
- Claude Desktop installed
- Node.js installed
- A Substack publication you admin

## Step 1: Get Your Substack Credentials

**Publication URL**: Your subdomain e.g. yourname.substack.com

**User ID**:
1. Log into Substack in Chrome
2. Navigate to: https://substack.com/api/v1/user/profile/self
3. Find the "id" field at the top of the JSON

**Session Token**:
1. Open DevTools: Cmd + Option + I
2. Click the Application tab
3. Cookies > https://substack.com
4. Find substack.sid and copy the Value

> Security note: Your session token is equivalent to your password. Never commit it to git or paste it in chat. Rotate it if you think it has been exposed.

## Step 2: Configure Claude Desktop

Open: ~/Library/Application Support/Claude/claude_desktop_config.json

Add the mcpServers block (merge with existing content):
```json
{
  "mcpServers": {
    "substack-api": {
      "command": "npx",
      "args": ["-y", "substack-mcp@latest"],
      "env": {
        "SUBSTACK_PUBLICATION_URL": "yourname.substack.com",
        "SUBSTACK_SESSION_TOKEN": "your-substack-sid-value",
        "SUBSTACK_USER_ID": "your-user-id"
      }
    }
  }
}
```

## Step 3: Restart Claude Desktop

Fully quit (Cmd+Q) and reopen. First run installs substack-mcp via npx - may show a brief connection error, that is normal.

## Step 4: Test It

In Claude Desktop, type:
"Create a draft Substack post titled 'Test Draft' with the body 'This is a test.'"

Check your drafts at https://yourname.substack.com/publish/drafts.

## Automating with Claude Cowork (coming soon)
Scheduled tasks will run the pipeline every Monday at 9 AM EST automatically.
