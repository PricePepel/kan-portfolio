# Pipeline Daily Report — 2026-12-01

## Summary

This run completed a maintenance scan of the full 770-company pipeline. All companies were previously scanned; today's focus was Indeed discovery and reviewing new job postings.

---

## Pipeline Status (Cumulative)

| Metric | Count |
|--------|-------|
| Total companies in pipeline | 770/770 ✅ |
| Matched (open roles / web forms) | 40 |
| Email contacts with Gmail drafts | 33 |
| No open roles found | 15 |
| Email not found | 30 |
| Failed scans (network restricted) | 795 |
| Bounced emails | 1 |
| Indeed job IDs reviewed | 92 |
| Total application drafts | 115 |

---

## Today's Activity

### Companies Scanned
- **0 new companies** — full pipeline pass already complete (770/770)
- Attempted retry of 388 high-scoring network_policy_403 failures: **all still blocked** (HTTP 000)
- Network policy blocks appear persistent in this environment

### Indeed Search Results (16 new job IDs reviewed: 103997–104012)

| Job ID | Company | Role | Decision |
|--------|---------|------|----------|
| 103997 | Asymmetrica Investments AG | Software Engineering Intern | Skip — re-appearance (10th+ repost) |
| 103998 | Asymmetrica Investments AG | Software Engineering Intern | Skip — duplicate of 103997 |
| 103999 | Thrivent | Assoc. SWE Junior Intern 2027 | Skip — requires US work auth, no sponsorship |
| 104000 | youbloom | React Developer Intern | Skip — re-appearance (already reviewed 5×) |
| 104001 | Constructive Dialogue Institute | Software Engineer (Early Career) | Skip — full-time, NYC on-site |
| 104002 | Automated Health Systems | Junior Software Developer | Skip — full-time, Pittsburgh on-site |
| 104003 | Krexio AI | Software Developer (Partnership) | Skip — revenue-sharing scheme, US-based |
| 104004 | PULSARA | Junior Software Engineer - Mobile | Skip — mobile stack, Bozeman MT |
| 104005 | SDVI | Backend SWE Early Career | Skip — $90k–$145k full-time, Sunnyvale |
| 104006 | JCMindlab / Zika Software | Software Developer Co-Founder | Skip — equity-only, no salary guaranteed |
| 104007 | Hinted | JavaScript Developer (mid) | Skip — mid-level only, old posting |
| 104008 | SiteCare | WordPress Developer | Skip — WordPress only, stack mismatch |
| 104009 | POLYMATH | Software Engineer | Skip — senior comp, SF on-site |
| 104010 | Lazer Logistics | Full Stack Developer | Skip — $95k–$105k full-time, not intern |
| 104011 | Qualcomm | FY27 AI Software Co-op (Canada) | Skip — on-site Toronto, requires relocation |
| 104012 | Thrivent | Assoc. SWE Junior Intern 2027 | Skip — re-appearance of 103999 |

**New Gmail drafts created today: 0**
**New matched roles today: 0**

Indeed pool is very thin this cycle — primarily reposts of Asymmetrica (which recruits continuously) and positions requiring US work authorization.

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

- **520 companies blocked by network_policy_403**: The remote execution environment's proxy blocks most outbound HTTPS requests to company websites. These cannot be scanned from this environment. Manual review or a local run is needed for high-scoring blocked companies.
- **Indeed pool thin**: Remote internships matching the full-stack/AI/TypeScript profile are scarce in the current cycle. Asymmetrica Investments continues to dominate results as a repeat poster.

---

## Recommendations

1. **Send the 33 drafted cold emails** from Gmail — they're ready and waiting
2. **Apply to Canonical** via their ATS — strong match for remote grad role
3. **Apply to Spanglish Events** via Google Form — stack match with Supabase/Vercel/AI
4. **Consider running pipeline locally** to scan the 520 network-blocked companies (high-value: Railroad19, BloodHub, Foundersuite, FullStack, Gridium all score 7-8)
5. **Check back in 1–2 weeks** for new Indeed postings — cycle appears to be monthly

---

*Report generated: 2026-12-01 | Pipeline agent run*
