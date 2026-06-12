# Software Development (Full) — Mentorine School

[![Software Development (Full) — Mentorine School](assets/og-thumbnail.png)](https://mentorineschool.com)

**Become a full-stack developer in 24 weeks.** The complete software development curriculum — terminal to cloud, frontend to backend, two programming languages, every professional tool, and a real capstone product. Hands-on, copy-and-paste practicals at every step. No prior experience required.

## How access works

- `index.html` — public landing page with the full curriculum overview and Register CTAs.
- `register.html` — free student registration / returning-student login.
- `part0.html` … `part14.html` — the 15 curriculum parts. Each page checks for a registered student in this browser and redirects to registration otherwise.

> The gate is front-end only (browser `localStorage`) — it creates a registration step, not security. For verified accounts, connect the forms to a backend (the curriculum's own Part 13 teaches exactly how).

## Linking from mentorineschool.com

Add a link or button on mentorineschool.com pointing to this site's `index.html` (e.g. `https://mentorineschool.com/softwaredevelopment/`). Visitors land on the program page, register, and get access. To send people straight to sign-up, link `register.html` instead.

If the final URL differs from `mentorineschool.com/softwaredevelopment/`, update the `og:image` URL in each HTML file so link previews show the banner.

## The curriculum

| Part | Weeks | Focus | Milestone |
|---|---|---|---|
| 0 | Start here | Roadmap + workstation setup | Workstation ready |
| 1 | 1 | Terminal & how code runs | First programs in 2 languages |
| 2 | 2–3 | HTML & CSS | Personal landing page |
| 3 | 4–6 | JavaScript fundamentals | Console Student Manager |
| 4 | 7 | Git & GitHub | All work published + first live site |
| 5 | 8–9 | The DOM | To-Do app + Quiz app |
| 6 | 10–11 | React | Course Catalogue app |
| 7 | 12–13 | Python | Expense Analyser CLI |
| 8 | 14–15 | Node.js & Express | Students REST API |
| 9 | 16–17 | Databases (SQL & NoSQL) | Persistent API with JOINs |
| 10 | 18 | Testing & Debugging | 10+ green tests |
| 11 | 19–20 | DevOps: Docker, CI/CD, Cloud | Deployed app + API |
| 12 | 21 | Cross-language integration | Polyglot dashboard |
| 13 | 22–23 | **Capstone: MentorLink LMS** | Live, tested, documented product |
| 14 | 24 | Professional practice | Portfolio live, applications out |

The complete Word edition is included at [`assets/Software-Development-Full-Training-Guide.docx`](assets/Software-Development-Full-Training-Guide.docx).

All pages are fully self-contained (styles and motion inlined) — the `assets/` folder is only needed for the Word download and the link-preview banner.

---

A **Mentorine School** training product · [mentorineschool.com](https://mentorineschool.com)
