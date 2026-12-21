# The Routes in Detail

Three lawful routes to defensive AI access for a North Carolina K-12
district, with what is confirmed, what is stated policy, and what is still
unconfirmed. Status as of **December 2026** — recheck vendor pages before
relying on any of it.

---

## Route 1 — OpenAI for Government (GSA OneGov) + Daybreak Blue

The main route. Two phases: a registration of interest, then an
in-workspace application once a government workspace exists.

### The OneGov terms (confirmed from program materials)

- **$0 platform fee** (the standard platform fee is normally $15/user/month).
- **50% off eligible usage.**
- **Term:** 27 months, **October 1, 2026 – December 31, 2028**.
- **Eligibility per GSA:** federal, state, local, and tribal government
  entities.
- Registration form: **openai.com/form/openai-for-government**.

### Daybreak Blue (what it is)

- OpenAI's **Trusted Access** tier for verified defenders: frontier models
  with safeguards tuned so legitimate defensive work is not refused —
  malware and script analysis, incident-response support, detection-rule
  review, vulnerability triage, secure code review, patch validation.
- **Defensive-only.** Granted after identity/business verification and an
  intended-use review. It is not an unrestricted model.
- **Blue is the starting tier.** The higher Red tier (specialized cyber
  models) is a separate, later approval for organizations that already hold
  Blue.

### The K-12 question (the honest gap)

- K-12 districts are **not named explicitly** in the program's eligibility
  language. The working route is that a public school district registers
  **as a local government entity**, and the registration itself asks OpenAI
  to confirm:
  1. district eligibility under OneGov,
  2. the ordering route for local government entities (direct, reseller, or
     marketplace), and
  3. which data-privacy terms govern an NC district.
- Treat all three as **questions the registration asks**, not facts assumed
  in advance.

### Stated policy (OpenAI, Sep 10, 2026)

- **Every verified government entity will be approved for Daybreak Blue**,
  at 50% off standard pricing, under OneGov. This is OpenAI's stated policy
  for the program; an individual district's approval still runs through the
  verification and review in Phase 2.

### Phase 1 — Registration of interest

- Form fields: contact name/title, work email, organization, phone, seat
  count (ranges only — a 1–50 range covers a small IT/security pilot),
  products (ChatGPT Enterprise, ChatGPT FedRAMP, Cyber and Specialty
  models), interests (Agency Procurement; Training and enablement),
  country, and a comments field.
- The comments field is where the eligibility, ordering-route, and
  privacy-terms questions go.
- **Field report (Dec 2026):** a district cybersecurity engineer submitted
  the registration in December 2026. The confirmation was a thank-you page
  — "A member of our team will review your request and will be in touch
  soon" — with **no confirmation number and no timeline**. The reply, when
  it comes, goes to the submitter's work inbox.

### Phase 2 — Daybreak Blue application (in-workspace)

Prerequisite: a ChatGPT Enterprise (or Business) workspace / API
organization for the district, obtained under OneGov. The **workspace
owner/admin** applies; one application covers both the workspace and the
API organization.

1. Open **Status & Access → Trusted Access** in ChatGPT / the API platform.
2. **Business verification (KYB) via Persona:** legal name, address, and
   contact details from official records; tax/registration number and
   supporting documents if requested. The verification contact needs a
   checkable email; the person verifying may need an unexpired government
   photo ID and a camera.
3. **Daybreak Blue application:** describe the security team's work and
   posture and the intended defensive workflows; complete attestations; an
   **authorized signer** accepts the Daybreak terms.
4. Status shows "In review" → approval → welcome email.
5. Admin enables access for approved named staff only: Admin Console →
   Models → Specialty Models → Daybreak Blue. For API use, enable on a
   **non-default project** (Project settings → General → Daybreak model
   access).

### The individual route (documented so you can decline it on purpose)

An individual application route exists (apply as a security professional;
requires an eligible personal paid account, Advanced Account Security, a
physical FIDO2 hardware security key, and identity verification). For
district work it is the wrong route: it runs official work through a
personal account, which is a policy problem. The organization route above
is the clean path.

### Privacy

- North Carolina is **not** one of the 16 states covered by OpenAI's signed
  National Data Privacy Agreement (NDPA) General Offers. (California is
  handled separately.) For student-data-adjacent use, a district would need
  its own data privacy agreement with OpenAI through the standard SDPC
  route.
- The security-team use case — detection engineering, log and alert
  analysis, incident-response support on district systems — **does not
  require student data**, so the privacy gap does not block Phase 1 or the
  security pilot.
- ChatGPT for Teachers is a separate, staff-only product question and is
  not part of this route.

### Confirmed vs unconfirmed — Route 1

| Item | State |
|---|---|
| OneGov terms ($0 fee, 50% off, Oct 2026–Dec 2028) | Confirmed from GSA/OpenAI program materials |
| Daybreak Blue exists; defensive-only; Blue is the entry tier | Confirmed |
| "Every verified government entity approved for Blue" | OpenAI's stated policy (Sep 10, 2026) |
| Registration form live; submission produces a thank-you page | Confirmed by a Dec 2026 submission |
| K-12 district eligibility under OneGov | **Unconfirmed** — asked in the registration |
| Ordering route for local government entities | **Unconfirmed** — asked in the registration |
| Privacy terms governing an NC district | **Unconfirmed** — asked in the registration |
| Response timeline after registration | **Unknown** — none given |

---

## Route 2 — CIS / MS-ISAC AI Cyber Defense Pilot

The second on-ramp, and the one most likely to come with help attached.

- **What:** CIS and MS-ISAC launched an **AI Cyber Defense Pilot** in
  **September 2026** (announced Sep 3, 2026) pairing Daybreak access with
  training for state, local, tribal, and territorial (SLTT) defenders.
- **Why it matters for districts:** MS-ISAC membership **explicitly
  includes K-12 school districts**. If your district is an MS-ISAC member,
  this is a supported path into the same defender access, with training
  bundled in, rather than a cold application to a vendor.
- **How to pursue it:** confirm your district's MS-ISAC membership status,
  then ask through MS-ISAC channels about pilot participation. It
  complements Route 1 rather than replacing it — a district can register
  interest with OpenAI directly and pursue the pilot in parallel.

### Confirmed vs unconfirmed — Route 2

| Item | State |
|---|---|
| Pilot exists; launched Sep 2026; pairs Daybreak access with training | Confirmed (CIS announcement) |
| MS-ISAC membership includes K-12 districts | Confirmed |
| Pilot seat availability, cohort timing, and selection criteria for an individual district | **Unconfirmed** — ask through MS-ISAC |

---

## Route 3 — CISA NSPM-19 Secure Test Environments (watch item)

Not an application route yet. Listed here so districts watch the right
door instead of chasing rumors.

- **What:** **NSPM-19**, "Strengthening American Cybersecurity in the Era
  of Super Intelligence" (Dec 11, 2026), directs — in §3 — a federal
  outreach campaign, run with CISA, to promote existing secure AI test
  environments for critical-infrastructure owners and operators. Relatedly,
  **Executive Order 14409** (June 2, 2026) told CISA to facilitate
  frontier-model access "where appropriate" for state and local
  authorities.
- **What it is not:** NSPM-19 binds federal civilian agencies. It does not
  name K-12, and it creates no eligibility, grant, model license, testing
  authorization, or application for a district. EO 14409's "where
  appropriate" has no published criteria or form. Use both documents as
  **supporting rationale** in vendor and CISA conversations — never as
  authorization.
- **Watch state (Dec 21, 2026):** primary sources (White House, CISA, DHS)
  show **no outreach campaign, no named test environments, no eligibility
  list, and no signup route yet**. The deadline for CISA to launch the
  outreach is **February 9, 2027**. Recheck primary sources around that
  date; anything real will appear on CISA's own pages first.

### Confirmed vs unconfirmed — Route 3

| Item | State |
|---|---|
| NSPM-19 §3 directs CISA outreach on secure test environments | Confirmed (memo text) |
| Outreach launch deadline | Feb 9, 2027 |
| Named environments, eligibility, or a signup route | **None public as of Dec 21, 2026** |
| Any district entitlement under NSPM-19 or EO 14409 | **None** — neither document grants one |

---

## Adjacent free help, available now

While the routes above run their course, **CISA Cyber Hygiene** services
(free vulnerability scanning of internet-accessible assets, plus web
application scanning) are available today to federal, SLTT, and
critical-infrastructure organizations, and are a sensible baseline to have
in place regardless of which AI route lands first.

## Sources

- OpenAI, "Expanding AI access and cyber defense for federal, state, local,
  and tribal governments" (Sep 10, 2026)
- OpenAI, Daybreak access page (openai.com/daybreak/access/); registration
  form (openai.com/form/openai-for-government)
- GSA OneGov program page (itvmo.gsa.gov)
- CIS press release, "AI Cyber Defense Pilot" with MS-ISAC (Sep 3, 2026)
- NSPM-19 (Dec 11, 2026), whitehouse.gov presidential actions
- Executive Order 14409 (June 2, 2026)
- CISA Cyber Hygiene services (cisa.gov/cyber-hygiene-services)
