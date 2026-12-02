# Pipeline Daily Report — 2026-12-02

## Summary

Maintenance run on a fully-scanned pipeline (770/770 companies). Today's focus was Indeed discovery. The pool remains thin — only 2 new job IDs found, both skipped (a repeat Asymmetrica repost and a sports science stack mismatch). No new Gmail drafts created.

---

## Pipeline Status (Cumulative)

| Metric | Count |
|--------|-------|
| Total companies in pipeline | 770/770 ✅ |
| Matched (open roles / web forms) | 40 |
| Email contacts with Gmail drafts | 33 |
| No open roles found | 15 |
| Email not found | 30 |
| Failed scans (network restricted) | 825 |
| Bounced emails | 1 |
| Indeed job IDs reviewed | 94 |
| Total application drafts | 116 |

---

## Today's Activity

### Companies Scanned
- **0 new companies** — full pipeline pass already complete (770/770)
- Network policy blocks persist; high-scoring companies remain unreachable from this environment

### Indeed Search Results (2 new job IDs reviewed: 104055–104056)

| Job ID | Company | Role | Decision |
|--------|---------|------|----------|
| 104055 | Asymmetrica Investments AG | Software Engineering Intern | Skip — 10+ reposts, already in pipeline as matched |
| 104056 | Flo Labs R&D | Sports Science & HealthTech Intern | Skip — sports science role, stack mismatch (not CS/SWE) |

**New Gmail drafts created today: 0**
**New matched roles today: 0**

Indeed pool is very thin this cycle. The only result matching "software engineering intern remote" continues to be Asymmetrica's evergreen repost (now seen 12+ times). The AI/ML and full-stack searches returned no new results.

---

## Open Actions for Ruslan

### High Priority — Ready to Apply
1. **Canonical** — Graduate Software Engineer (Remote globally, ATS apply)
   - File: `applications/canonical-graduate-software-engineer.md`

2. **Spanglish Events** — AI & Web Development Intern (Remote/Medellín, $75/week)
   - Apply via Google Form: https://docs.google.com/forms/d/e/1FAIpQLSfP8tOddD9h1GrUIIU6XjuWKqE4_V9ytAWu_cSNqfK4pOGPsg/viewform
   - File: `applications/spanglish-events-ai-web-intern.md`

### 33 Gmail Drafts Ready to Send
All cold emails have been drafted with verified email addresses. Review and send from Gmail:
- Five Q → jobs@fiveq.com
- Sysdig Cloud → talent@sysdig.com
- Zapier → recruiting@zapier.com
- Doist → careers@doist.com
- *(and 29 more — see emailContacts in scan_results.json)*

---

## Pipeline Blockers

- **825 failed scans (network_policy_403)**: The remote execution environment's proxy blocks most outbound HTTPS requests to company websites. These cannot be scanned from this environment. Manual review or a local run is needed for high-scoring blocked companies.
- **Indeed pool very thin**: Remote internships matching the full-stack/AI/TypeScript profile are scarce. Asymmetrica Investments AG dominates results as a repeat poster (12+ appearances).

---

## Recommendations

1. **Send the 33 drafted cold emails** from Gmail — they're ready and waiting
2. **Apply to Canonical** via their ATS — strong match for remote grad role
3. **Apply to Spanglish Events** via Google Form — stack match with Supabase/Vercel/AI
4. **Consider running pipeline locally** to scan the network-blocked companies (high-value: Railroad19, BloodHub, Foundersuite, FullStack, Gridium all score 7-8)
5. **Check back in 1–2 weeks** for new Indeed postings — cycle appears to refresh monthly

---

*Report generated: 2026-12-02 | Pipeline agent run*
