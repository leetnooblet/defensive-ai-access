# Defensive AI Access — A Route Map for NC K-12 Districts

Attackers are already using AI to speed up phishing, malware, and intrusion
work. On the defensive side, standard AI assistants frequently refuse
legitimate security tasks — analyzing a suspicious script, investigating a
suspected compromise, triaging a vulnerability — because the request looks
like the attack itself. That leaves small district security teams doing that
analysis slower, by hand, while the other side automates.

This repository maps the **lawful, vetted-access routes** a North Carolina
K-12 public school unit (PSU) can use to get AI tooling that is actually
cleared for defensive security work. No gray areas, no self-service signups
on personal accounts, no policy workarounds — just the programs that exist,
what they cost, what they require, and what is confirmed versus still
unconfirmed.

## Who this is for

Cybersecurity and IT staff at NC K-12 districts (and SLTT defenders
generally) who have a direct role in their organization's defensive work —
written in the spirit of the NC Cybersecurity Ambassadors network: districts
sharing what worked so nobody has to figure it out alone.

## Start here

- **[START-HERE.md](START-HERE.md)** — the plain-language one-pager: steps in
  order, what to prepare before you start, and honest expectations.
- **[docs/routes.md](docs/routes.md)** — the fuller detail per route, with
  dates and a confirmed-vs-unconfirmed breakdown.

## The route map at a glance

| Route | What it is | Cost | Status (Dec 2026) |
|---|---|---|---|
| **OpenAI for Government via GSA OneGov + Daybreak Blue** | Government-priced ChatGPT access plus OpenAI's Trusted Access tier for verified defenders | $0 platform fee; 50% off eligible usage under OneGov | Registration of interest open; a district engineer submitted one in Dec 2026 and is awaiting OpenAI's reply |
| **CIS / MS-ISAC AI Cyber Defense Pilot** | Pilot pairing Daybreak access with training for state, local, tribal, and territorial defenders | Pilot program (launched Sep 2026) | Second on-ramp; MS-ISAC membership explicitly includes K-12 districts |
| **CISA NSPM-19 secure test environments** | Federal outreach on secure AI test environments for critical-infrastructure owners/operators, directed by NSPM-19 §3 | Not yet public | Watch item — outreach deadline Feb 9, 2027; no public form, eligibility, or signup route yet |

## The short version

1. A public school district applies to OpenAI for Government **as a local
   government entity** under the GSA OneGov agreement. K-12 is not named
   explicitly in the program materials, so the registration itself asks
   OpenAI to confirm district eligibility and the ordering route.
2. OpenAI's stated policy (Sep 10, 2026) is that **every verified government
   entity will be approved for Daybreak Blue** at 50% off standard pricing
   under OneGov.
3. Daybreak Blue is **defensive-only** Trusted Access: the same frontier
   models with safeguards tuned so legitimate defensive work — malware and
   script analysis, incident-response support, detection-rule review,
   vulnerability triage, secure code review, patch validation — is not
   refused. Blue is the starting tier; the higher Red tier is a separate,
   later approval.
4. North Carolina is **not** one of the 16 states covered by OpenAI's signed
   National Data Privacy Agreement (NDPA) General Offers. Ask up front which
   privacy terms govern an NC district. (The security-team use case does not
   require student data.)
5. Set expectations honestly: the registration produces a thank-you page,
   not a timeline. Phase 2 — the in-workspace Daybreak application — happens
   only after OpenAI responds and a district workspace exists.

## Ground rules this map follows

- District route only. An individual route exists, but it requires a
  personal paid account and a hardware security key; using a personal
  account on district systems is a policy problem. The organization route is
  the clean one.
- Internal defensive work only, on systems the district owns and operates,
  limited to named security staff. No student-facing use, no third-party
  sharing, no customer-facing products.
- Nothing here is authorization to test anything. Federal policy documents
  (EO 14409, NSPM-19) are supporting rationale for applications — never a
  grant of access by themselves.

## Sources

- OpenAI, "Expanding AI access and cyber defense for federal, state, local,
  and tribal governments" (Sep 10, 2026)
- OpenAI, "OpenAI models for cybersecurity" / Daybreak access page
  (openai.com/daybreak/access/)
- GSA OneGov program page (itvmo.gsa.gov)
- CIS press release, "AI Cyber Defense Pilot" with MS-ISAC (Sep 3, 2026)
- NSPM-19, "Strengthening American Cybersecurity in the Era of Super
  Intelligence" (Dec 11, 2026)
- Registration of interest form: openai.com/form/openai-for-government

*Prepared December 2026. Program terms, prices, and eligibility change
fast — recheck the vendor's own pages before you apply.*
