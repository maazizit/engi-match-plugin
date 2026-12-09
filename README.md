# engi-match

Claude Code plugin: give it a job offer, get a ranked candidate shortlist.

## Install

```bash
claude plugin marketplace add maazizit/engi-match-plugin
claude plugin install engi-match@engi-match
```

Local test without installing:

```bash
claude --plugin-dir ~/Desktop/engi-match-plugin
```

## Use

```
/engi-match:source <paste the job offer or a URL>
```

or just paste an offer and say "source des candidats".

## Result page

At the end of each run the plugin writes `shortlist-<job>-<date>.html` (single file, filters, sortable table, outreach drafts with copy buttons) and opens it in the Claude desktop app's built-in browser pane, or in your default browser. The file stays on your disk: send it to the hiring manager by mail.

## For HR: install in the Claude desktop app

1. Install the Claude desktop app and sign in (Pro, Max, Team or Enterprise).
2. Open the **Code** tab and choose an empty folder for your sourcing work.
3. In the message box, ask Claude: "Add the plugin marketplace https://github.com/maazizit/engi-match-plugin.git then install engi-match@engi-match", or run these two commands in a terminal:

```bash
claude plugin marketplace add https://github.com/maazizit/engi-match-plugin.git
claude plugin install engi-match@engi-match
```

4. Restart the session, type `/engi-match:source`, paste the offer, answer the questions (city, remote, contract, platforms). The shortlist page opens next to the conversation.

For LinkedIn results beyond public snippets, install the Claude in Chrome extension and stay signed in to LinkedIn in Chrome.

## Sources

- LinkedIn through your own logged-in Chrome (Claude in Chrome extension), read-only and low volume.
- Public web (GitHub, personal sites, talks).
- Your own CSV / ATS export.
- The Collective `/mcp/talent` MCP is talent-side (job search) and is not a candidate source.

## Safety

Read-only on LinkedIn, no automated messaging, no scraping of non-public data, no scoring on protected characteristics.
