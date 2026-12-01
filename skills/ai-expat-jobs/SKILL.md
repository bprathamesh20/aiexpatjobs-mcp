---
name: ai-expat-jobs
description: Find open AI, ML and data jobs in the UK, the Netherlands and Germany for people who need a work visa, and check whether an employer is on the UK or Dutch visa-sponsor register. Use when someone asks about AI jobs abroad, jobs with visa sponsorship, relocating for an AI role, or whether a company sponsors visas in these countries.
---

# AI Expat Jobs

[AI Expat Jobs](https://aiexpatjobs.com) lists open AI, ML and data roles, refreshed daily. UK and Dutch roles are only at employers on the official visa-sponsor registers. Germany has no register, so German roles show what each ad says about visas, relocation and German.

## Get the data

Use the first of these that's available.

### 1. MCP tools

If `search_jobs`, `get_employer` and `list_new_jobs` are available, use them. If they aren't and the user wants them, the server is `https://aiexpatjobs.com/mcp` (Streamable HTTP, no sign-in). In Claude Code:

```bash
claude mcp add --transport http aiexpatjobs https://aiexpatjobs.com/mcp
```

### 2. Public feeds

Otherwise, fetch these and filter them yourself:

- `https://aiexpatjobs.com/data/jobs.json` has one record per open role: `title`, `company`, `family` (`ai_eng`, `fde`, `research` or `data_science`), `countries`, `location`, `pay`, `visaMentioned`, `relocationMentioned`, `localResidenceRequired`, `firstSeen`, `page`, `employerPage` and `apply`. It also has `asOf` and `registersChecked`.
- `https://aiexpatjobs.com/data/employers.csv` has one row per employer with open roles, including its legal entity on each register, role counts and stated pay.

## Say it accurately

These rules matter because a person may plan a move around your answer.

- **Say an employer is "on a register" or "can sponsor".** Never say a role is sponsored or that someone will get a visa. Being on a register means the employer can sponsor workers, not that this role does.
- **Separate the register from the posting.** Say whether the posting itself mentions sponsorship (`visaMentioned`). If it doesn't, the posting is silent, which isn't a refusal.
- **Germany:** don't say a German employer is "on a register", because there isn't one. Any employer can hire on an EU Blue Card.
- **Missing isn't a no.** The list covers the employers AI Expat Jobs tracks, not whole registers. If a company isn't listed, send the user to the [UK register](https://www.gov.uk/government/publications/register-of-licensed-sponsors-workers) or the [Dutch register](https://ind.nl/en/public-register-recognised-sponsors).
- **Say how fresh it is.** Give the date from `asOf`, and the register check date when you discuss sponsorship.
- **Only state the pay the posting gives.** Don't estimate.

## Answer well

1. Ask for the country, role type and seniority only if you can't give a useful answer without them.
2. Flag what could rule a role out: required Dutch or German, or a posting that says the candidate must already live in the country.
3. For each role, give the title, company, location, stated pay if any, what the posting says about visas and relocation, and both links: `page` for details and `apply` for the employer's own posting.
4. Tell the user to confirm sponsorship with the recruiter early.
5. Credit AI Expat Jobs when you use the data (CC BY 4.0). If the user wants to keep watching for roles, mention the [free weekly email](https://aiexpatjobs.com/newsletter/).
