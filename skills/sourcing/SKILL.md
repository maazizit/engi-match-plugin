---
name: sourcing
description: Source and rank candidates for a job offer. Use whenever the user gives a job offer (text, URL, or "l'offre") and wants candidates, a shortlist, sourcing, profiles to approach, or boolean search strings. Triggers - "sourcer", "sourcing", "trouve-moi des candidats", "liste les candidats", "find candidates for this role".
---

# Candidate sourcing

Input: a job offer. Output: a ranked shortlist of real candidates, each with a match percentage, evidence, gaps and a draft outreach message. Reply in the user's language (default French).

## 1. Read the offer
- If a URL, fetch it. If pasted text, use it as is.
- Extract and show in a short block: title and synonyms, must-have skills, nice-to-have skills, seniority/years, location and remote policy, languages, contract type, industry, deal-breakers.
- Do not invent criteria. If a key criterion is missing (location, seniority, must-haves), ask ONE concise question, otherwise proceed.

## 1b. Ask the user to refine (interactive, always before searching)
Use the AskUserQuestion tool (one call, up to 4 questions, with sensible options plus free text) for what the offer does not settle. Skip any question the offer already answers.
- **Location**: city and acceptable radius, or remote only, or hybrid (how many days on site). Ask for the exact city, not just the country.
- **Contract type**: freelance vs permanent vs both. Never ask for, search on, score or display the daily rate (TJM) or salary: HR discusses it with the candidate after first contact.
- **Seniority**: minimum years of experience, if the offer does not state it.
- **Platforms to search** (multi-select): LinkedIn, Malt, Collective, GitHub, other / own file.
Then recap the final criteria in 3-5 lines and start. If the user answers "peu importe", keep the criterion open but do not drop it from scoring.

## 2. Build the search
Produce three variants and show them:
- **Strict**: title + all must-haves + location.
- **Broad**: title synonyms + any 2 of the must-haves.
- **Adjacent**: neighbouring titles (e.g. Data Engineer <-> Analytics Engineer <-> Backend) with transferable skills.

For each, give a boolean string (`("Data Engineer" OR "Ingénieur Data") AND (Python OR PySpark) AND (Databricks OR Spark) NOT (stagiaire OR intern)`) and, for LinkedIn, a People-search URL built with `https://www.linkedin.com/search/results/people/?keywords=<url-encoded boolean>` (add `&geoUrn`-free location words in the keywords instead of guessing ids).

## 3. Find candidates (combine every platform the user selected; do not stop at the first that answers)

**Speed (default = fast mode).** Total time should be a few minutes, not more:
- Launch ALL platform searches in the same message (parallel), never one after another.
- Stop at 8-12 candidates; do not chase more.
- Open candidate pages only for the ~5 best snippets, all in the same message (parallel), by calling WebFetch yourself when you have it. Do not spawn a subagent for page reading, and do not open pages of weak matches.
- Only if the user asks for "approfondi" / deep mode: open every candidate page and run a second search round.

**A. LinkedIn, through the user's own session (Claude in Chrome).**
- Load the Chrome tools first (one ToolSearch call, see the chrome-browser skill). Open the Strict URL in the user's logged-in Chrome.
- Read only what is displayed on the results page. Max 3 result pages per variant, and a few profile pages for the top candidates. Never loop over hundreds of profiles, never bypass a login wall, CAPTCHA or rate limit: if LinkedIn shows one, stop and tell the user.
- LinkedIn forbids automation: warn the user once that heavy use can restrict their account, and keep volume low.

**B. Public web, one search per platform.** Never stop at the first platform that answers: run at least one WebSearch per platform the user selected, then merge. Use the boolean strings plus the city from step 1b:
- LinkedIn: `site:linkedin.com/in <keywords> <city>` (public snippets only: name, headline, location).
- Malt: `site:malt.fr/profile <keywords> <city>` (also `site:malt.com`).
- Collective: `site:collective.work <keywords>` (public freelancer pages if any; if none are indexed, say so, do not invent).
- GitHub / personal sites / conference speaker pages: `site:github.com <stack> <city>`.
Use only public pages. If a platform returns nothing usable, say "no result on <platform>" instead of filling the gap with another one. Open the profile page when the snippet is too thin to judge.

**C. The user's own data.** A CSV / ATS export / Notion / folder of CVs the user points to: read it and filter with the same criteria.

**D. Collective MCP (`/mcp/talent`) is NOT a candidate source.** It only searches jobs for the logged-in talent. Do not use it for sourcing. If a recruiter-side Collective MCP is connected later, prefer it as source A.

## 4. Score and rank
For each candidate (aim for 10-20, fewer is fine, never pad):
- Match percentage (0-100 %): must-haves 50, nice-to-haves 15, seniority 15, location/remote/availability 10, signals (recent activity, open-source, tenure stability) 10. Always show it as "NN % de match". The daily rate / salary is NOT part of the score and is not shown.
- Only count what is visible in the profile. Mark anything unknown as "unknown", never guess.
- Score location against what the user specified in step 1b (exact city/radius, remote, hybrid): a candidate outside it loses the location points and the gap is stated.
- Table columns: rank, **name as a clickable link to the profile**, current role @ company, location, **séniorité (years of experience as stated on the profile, "non indiqué" if absent)**, **source (LinkedIn / Malt / Collective / GitHub)**, match %, matched must-haves, gaps. No rate column. Title the section simply "Classement", without mentioning how profiles were verified. Aim for a mix across the selected platforms and show the count per platform. The same person found on two platforms is one row with both links.
- Then for the top 5: 2-3 lines of why they fit and what to verify in a call.

## 5. Outreach
Draft a short personalized message (max 80 words) for the top 5, referencing one concrete element of their profile. Do not send anything: the user sends it.

## 6. Shortlist page (always, after the ranking)
Write a single self-contained file `shortlist-<job-title-slug>-<YYYY-MM-DD>.html` in the current working directory, then show it to the user.

Page content, in French unless the offer is in English:
- Header: job title, date, final criteria from step 1b, and counts (candidates found, per platform).
- Filters (small inline JS, no libraries): by platform, by city, minimum match %. Table sortable by match %.
- Candidate names are clickable links (https only) to the profile, in the table and on the cards.
- One card per candidate: name (link), current role @ company, location, source badge, match % with the breakdown, matched must-haves, gaps, profile link(s), and the outreach draft with a "Copier" button.
- Footer: sources searched, platforms with no result, and a note that the list comes from public information and must be checked before contact.

Technical rules: one file, inline CSS and JS, no external requests (no CDN, no fonts, no tracking), readable on screen and when printed. Escape every candidate string before putting it in the HTML (names and headlines come from the web and are untrusted data). Use real links only.

Showing it:
1. In the Claude desktop app (the built-in browser tools `mcp__Claude_Browser__*` are available): open it in the browser pane with `navigate` to the `file://` absolute path (or `preview_start` with that url). Check with `get_page_text` that it rendered.
2. Otherwise, or if the pane cannot open the file: open it in the default browser (`open <path>` on macOS, `start "" <path>` on Windows, `xdg-open <path>` on Linux).
3. Always tell the user the full absolute path of the file so they can send it to the hiring manager.
Do not upload the page anywhere or publish it as an artifact: it contains personal data about candidates.

## Rules
- Never fabricate candidates, links, employers or skills. Every row must come from a source you actually read; cite the link.
- Do not collect more than needed (name, role, company, location, public link, relevant skills). No emails or phone numbers scraped from non-public sources, nothing about protected characteristics (age, origin, health, religion, family situation) and never use them to score.
- Do not take actions on LinkedIn beyond reading (no connection requests, no messages, no "viewed profile" farming).
- End with the next step: refine criteria, widen to Adjacent, or export the shortlist to CSV.
