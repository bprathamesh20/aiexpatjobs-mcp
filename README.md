# AI Expat Jobs MCP server

Let your AI agent search open AI, ML and data jobs in the UK, the Netherlands and Germany, and check whether an employer is on an official visa-sponsor register. The data comes from [AI Expat Jobs](https://aiexpatjobs.com) and refreshes daily.

It's a hosted, read-only server with no sign-in and no API key. There's no package, Docker image or local process to run: you add one URL to your client.

```
https://aiexpatjobs.com/mcp
```

## Connect

**Claude Code**

```bash
claude mcp add --transport http aiexpatjobs https://aiexpatjobs.com/mcp
```

**Claude Desktop:** open Settings > Connectors, add a custom connector, and paste the URL above.

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "aiexpatjobs": { "url": "https://aiexpatjobs.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "aiexpatjobs": { "type": "http", "url": "https://aiexpatjobs.com/mcp" }
  }
}
```

**Windsurf** (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "aiexpatjobs": { "serverUrl": "https://aiexpatjobs.com/mcp" }
  }
}
```

**Codex** (`~/.codex/config.toml`)

```toml
[mcp_servers.aiexpatjobs]
url = "https://aiexpatjobs.com/mcp"
```

**Any other client:** add the URL as a remote Streamable HTTP server.

## What to ask

- "Find senior ML engineer jobs in London whose posting mentions visa sponsorship."
- "Does Monzo sponsor visas? What legal name is it registered under?"
- "Which AI jobs in Germany don't require German?"
- "Show me forward-deployed engineer roles in Amsterdam, with pay if stated."
- "What AI jobs at visa sponsors are new this week?"

## Tools

All three are read-only.

| Tool | What it does |
|---|---|
| `search_jobs` | Search open roles by words in the title, company or location, and filter by country, location, role type, seniority and company. You can also ask for roles whose posting mentions visa sponsorship or relocation, states pay, or doesn't require Dutch, German or local residence. |
| `get_employer` | Look up a company by brand or legal name. Returns the legal entity on each register, the date checked, its UK visa routes and ratings, its open roles, how many postings mention sponsorship or say it can't sponsor, and stated pay. |
| `list_new_jobs` | List roles first listed in the last 1 to 30 days, by country and role type. |

Every role includes a link to its page on AI Expat Jobs and to the employer's own posting.

## What the data means

- **UK and Dutch roles** are only at employers on the [UK register of licensed sponsors](https://www.gov.uk/government/publications/register-of-licensed-sponsors-workers) or the [Dutch IND public register of recognised sponsors](https://ind.nl/en/public-register-recognised-sponsors).
- **Germany has no register.** Any employer can hire on an EU Blue Card, so German roles show what each ad says about visas, relocation and German.
- **Being on a register means an employer can sponsor workers, not that a given role offers sponsorship.** Check the posting and ask the recruiter early.
- **Postings that say the employer can't sponsor are left out.**
- **The employer list isn't the whole register.** A company we don't track may still be on one, so `get_employer` links to the official registers when it finds no match.

Read the [full method and caveats](https://aiexpatjobs.com/about/).

## Browse the same data

- [All AI jobs at visa sponsors](https://aiexpatjobs.com/)
- [AI jobs in the UK](https://aiexpatjobs.com/uk/), the [Netherlands](https://aiexpatjobs.com/nl/) and [Germany](https://aiexpatjobs.com/de/)
- [Forward deployed engineer jobs](https://aiexpatjobs.com/roles/forward-deployed/)
- [AI companies that can sponsor visas](https://aiexpatjobs.com/employers/)
- [Data on AI hiring at visa sponsors](https://aiexpatjobs.com/data/)
- [Transfer Learning](https://aiexpatjobs.com/newsletter/), a free weekly email of new roles

## Agent skill

This repo also has a skill that teaches an agent how to use this data and how to word what it finds. It works with or without the MCP server:

```bash
npx skills add bprathamesh20/aiexpatjobs-mcp
```

## Privacy

There's no account and no cookie. The server counts which tool was called, the name of the connecting client and the country. It doesn't store your search terms.

## Licence

The data is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit [AI Expat Jobs](https://aiexpatjobs.com). The files in this repo are under the MIT licence.
