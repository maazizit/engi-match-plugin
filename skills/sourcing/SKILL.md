---
name: sourcing
description: Source and rank candidates for a job offer. Use whenever the user gives a job offer (text, URL, or "l'offre") and wants candidates, a shortlist, sourcing, profiles to approach, or boolean search strings. Triggers - "sourcer", "sourcing", "trouve-moi des candidats", "liste les candidats", "find candidates for this role".
---

# Candidate sourcing

Input: a job offer. Output: a ranked shortlist of real candidates, each with a score, evidence, gaps and a draft outreach message. Reply in the user's language (default French).

## 1. Read the offer
- If a URL, fetch it. If pasted text, use it as is.
- Extract and show in a short block: title and synonyms, must-have skills, nice-to-have skills, seniority/years, location and remote policy, languages, contract type and budget/TJM, industry, deal-breakers.
- Do not invent criteria. If a key criterion is missing (location, seniority, must-haves), ask ONE concise question, otherwise proceed.

## 2. Build the search
Produce three variants and show them:
- **Strict**: title + all must-haves + location.
- **Broad**: title synonyms + any 2 of the must-haves.
- **Adjacent**: neighbouring titles (e.g. Data Engineer <-> Analytics Engineer <-> Backend) with transferable skills.

For each, give a boolean string (`("Data Engineer" OR "Ingénieur Data") AND (Python OR PySpark) AND (Databricks OR Spark) NOT (stagiaire OR intern)`) and, for LinkedIn, a People-search URL built with `https://www.linkedin.com/search/results/people/?keywords=<url-encoded boolean>` (add `&geoUrn`-free location words in the keywords instead of guessing ids).

## 3. Find candidates (use the first source that works, combine if useful)

**A. LinkedIn, through the user's own session (Claude in Chrome).**
- Load the Chrome tools first (one ToolSearch call, see the chrome-browser skill). Open the Strict URL in the user's logged-in Chrome.
- Read only what is displayed on the results page. Max 3 result pages per variant, and a few profile pages for the top candidates. Never loop over hundreds of profiles, never bypass a login wall, CAPTCHA or rate limit: if LinkedIn shows one, stop and tell the user.
- LinkedIn forbids automation: warn the user once that heavy use can restrict their account, and keep volume low.

**B. Public web.** WebSearch with the boolean strings plus `site:github.com`, `site:linkedin.com/in`, personal sites, conference speaker pages, open-source contributors on the relevant stack. Use only public pages.

**C. The user's own data.** A CSV / ATS export / Notion / folder of CVs the user points to: read it and filter with the same criteria.

**D. Collective MCP (`/mcp/talent`) is NOT a candidate source.** It only searches jobs for the logged-in talent. Do not use it for sourcing. If a recruiter-side Collective MCP is connected later, prefer it as source A.

## 4. Score and rank
For each candidate (aim for 10-20, fewer is fine, never pad):
- Score /100: must-haves 50, nice-to-haves 15, seniority 15, location/remote/availability 10, signals (recent activity, open-source, tenure stability) 10.
- Only count what is visible in the profile. Mark anything unknown as "unknown", never guess.
- Table columns: rank, name, current role @ company, location, score, matched must-haves, gaps, profile link.
- Then for the top 5: 2-3 lines of why they fit and what to verify in a call.

## 5. Outreach
Draft a short personalized message (max 80 words) for the top 5, referencing one concrete element of their profile. Do not send anything: the user sends it.

## Rules
- Never fabricate candidates, links, employers or skills. Every row must come from a source you actually read; cite the link.
- Do not collect more than needed (name, role, company, location, public link, relevant skills). No emails or phone numbers scraped from non-public sources, nothing about protected characteristics (age, origin, health, religion, family situation) and never use them to score.
- Do not take actions on LinkedIn beyond reading (no connection requests, no messages, no "viewed profile" farming).
- End with the next step: refine criteria, widen to Adjacent, or export the shortlist to CSV.
