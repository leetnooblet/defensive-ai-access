# Start Here — Defensive AI Access for Your District, in Plain Language

You defend a school district's network. The AI tools everyone else uses keep
refusing your legitimate security questions because they look like attacks.
There is a legitimate way to get AI that is cleared for defensive work. This
page walks you through it in order.

## The idea in one paragraph

OpenAI runs a government program through the GSA's **OneGov** agreement, and
inside it a defender tier called **Daybreak Blue**. School districts are not
named in the program, but districts *are* local government entities, and
local government entities are eligible. So a district registers its interest
as a local government entity, asks OpenAI to confirm eligibility, and — once
it has a government workspace — applies for Daybreak Blue from inside that
workspace. OpenAI's stated policy is that every verified government entity
gets approved for Blue at half price under OneGov.

## Before you start, line these up

1. **Internal approval.** Get your CTO or equivalent's go-ahead first. The
   first step costs nothing and commits the district to nothing, but it
   should still be a leadership decision, not a solo signup.
2. **A workspace owner/admin.** Phase 2 (the actual Daybreak application)
   can only be done by the owner or an admin of the district's ChatGPT
   workspace. Know who that will be before OpenAI responds.
3. **An authorized signer.** The Daybreak application includes attestations
   and acceptance of Daybreak terms. Someone with authority to sign for the
   district has to be available for that step.
4. **Your district's official details.** Legal name and address as they
   appear in official records, and a tax/registration number if the
   verification service asks for one.
5. **An intended-use statement.** A short paragraph saying what the
   security team will use the access for. A template is below.
6. **A named staff list.** Start small — a pilot of the IT/security team.
   The registration form takes a seat *range*; a 1–50 range covers a small
   pilot with room to grow.
7. **The person doing verification may need a camera and an unexpired
   government photo ID.** Business verification runs through a service
   called Persona.

## The steps, in order

**Phase 1 — Register interest (about 15 minutes).**

1. Go to **openai.com/form/openai-for-government**.
2. Organization type: your district, registering as a **local government
   entity** under GSA OneGov.
3. Products of interest: ChatGPT Enterprise, ChatGPT FedRAMP, and Cyber and
   Specialty models. Interests: Agency Procurement; Training and
   enablement.
4. In the comments, say plainly what you need confirmed: district
   eligibility under OneGov, the ordering route for local government
   entities (direct, reseller, or marketplace), and which data-privacy
   terms govern a North Carolina district — NC is **not** one of the 16
   states covered by OpenAI's signed National Data Privacy Agreement
   offers, so this question matters.
5. Submit. You will get a thank-you page. That is the whole confirmation —
   no number, no timeline, no account yet.

**Phase 2 — Apply for Daybreak Blue (after OpenAI responds and a district
workspace exists).**

1. The workspace owner/admin opens **Status & Access → Trusted Access**.
2. Complete **business verification via Persona**: legal name, address, and
   contact details from official records; tax/registration number and
   supporting documents if requested.
3. Complete the **Daybreak Blue application**: describe the security team's
   work and intended defensive workflows, complete the attestations, and
   have the authorized signer accept the Daybreak terms.
4. Status shows "In review." On approval, a welcome email follows.
5. An admin enables Blue for named staff only: Admin Console → Models →
   Specialty Models → Daybreak Blue. For API use, enable it on a
   **non-default project**.

One application covers both the ChatGPT workspace and the API organization.

## Template intended-use statement

Adapt this to your district:

> "[District] operates a small security team defending a K-12 district
> network (endpoints, identity, email, and student-information systems).
> Daybreak Blue would be used for internal defensive work only: analyzing
> suspicious files and scripts, triaging and prioritizing vulnerability
> findings, reviewing detection rules and security configurations, drafting
> and validating patches and hardening steps, and supporting
> incident-response investigations on systems the district owns and
> operates. Access would be limited to named security staff, used only on
> district systems we are authorized to assess, and never shared with third
> parties or used for customer-facing products."

## Honest expectations

- **Cost if it works:** $0 platform fee and 50% off eligible usage under
  OneGov, on a term running October 1, 2026 – December 31, 2028.
- **Timeline:** unknown. A district cybersecurity engineer submitted the
  registration in December 2026 and received a thank-you page — "a member
  of our team will review your request and will be in touch soon" — with no
  confirmation number and no date. Plan for a wait.
- **What Blue is and isn't:** it is defensive-only access for verified
  defenders, not an unrestricted model. The higher Red tier is a separate,
  later approval for organizations that already have Blue.
- **Privacy:** the security-team use case does not require student data, so
  you can start there. Anything student-data-adjacent would need the
  district's own data privacy agreement with OpenAI through the standard
  SDPC route — ask about it in the registration rather than discovering it
  later.
- **Don't use the individual route for district work.** It requires a
  personal paid account and a physical hardware security key, and running
  district work through a personal account is a policy problem. The
  organization route above is the clean one.

## Meanwhile

- **MS-ISAC members** (membership includes K-12 districts) have a second
  on-ramp: the CIS/MS-ISAC **AI Cyber Defense Pilot** launched in September
  2026, pairing Daybreak access with training for SLTT defenders.
- **Watch, don't wait on:** NSPM-19 directs CISA outreach on secure AI test
  environments for critical-infrastructure owners and operators. As of
  December 2026 there is no public form, named environment, eligibility
  list, or signup route. The outreach deadline is **February 9, 2027** —
  worth checking back then. See [docs/routes.md](docs/routes.md).
