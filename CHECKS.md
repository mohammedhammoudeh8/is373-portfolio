# Portfolio checks · Checked Release (Dec 3, 2026)

Labels: **[AUTOMATED]** = scripted browser check (Playwright/Chromium) on the same files that are deployed. **[MANUAL]** = done by me on the hosted site.

| Check | Result | How |
| --- | --- | --- |
| Home, Fix-It Desk case study and group case study open from the Projects section | Pass | [AUTOMATED] all 25 internal links/anchors resolve, 0 broken |
| Keyboard: first Tab lands on "Skip to content", Enter jumps to main content | Pass on all 3 pages | [AUTOMATED] |
| Keyboard: every link reachable with Tab, focus ring visible on each (20 / 10 / 9 stops) | Pass | [AUTOMATED] outline checked on every focused element |
| Phone width (375 px): no sideways scrolling, no text under 14 px | Pass on all 3 pages | [AUTOMATED] |
| Phone width: case-study buttons overlapped each other | **Found and fixed** (wrapped in a flex row) | [AUTOMATED] screenshot, then re-check |
| Project, evidence and contact links open the right pages (live app, repos, LinkedIn, GitHub) | Pass: Fix-It Desk case study, group case study, live app and LinkedIn all opened from my phone | [MANUAL] |
| Read the site on my own phone | Pass: readable on my iPhone over 5G (Wi-Fi off), no sideways scrolling, buttons easy to tap | [MANUAL] |

Changes in this release: added a skip link and visible focus rings, two case study pages (individual Fix-It Desk, group NJIT IT How-To Hub with my contribution), and clearer contact.
