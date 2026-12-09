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

## Sources

- LinkedIn through your own logged-in Chrome (Claude in Chrome extension), read-only and low volume.
- Public web (GitHub, personal sites, talks).
- Your own CSV / ATS export.
- The Collective `/mcp/talent` MCP is talent-side (job search) and is not a candidate source.

## Safety

Read-only on LinkedIn, no automated messaging, no scraping of non-public data, no scoring on protected characteristics.
