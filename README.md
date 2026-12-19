# Digital University — build an ordered track of free official online courses

**Stop choosing courses and start studying: one ordered track of free official courses, each verified on the official page.**

Português: **Universidade Digital — curadoria de cursos gratuitos online** — [README.pt-BR.md](README.pt-BR.md)

![Demonstration flow](assets/demo.svg)

This repository is the focused product entry point for project 016 from the [projetos-muse library](https://github.com/GabrielBranquinho/projetos-muse). The library keeps the complete method and neighbouring projects; this repository makes one problem understandable and usable without reading the whole collection first.

## The problem

Free-course catalogs are infinite and disordered: people spend their time choosing instead of studying, fall for a paid course disguised as free, a dead link, or content in another language for no reason. The problem is not a lack of courses — it is a lack of curation with closed criteria. This skill builds an ordered track of free official courses for one specialization: free only, official platform of whoever produces the content only, preferred language first, each course preparing the next and the first on the list always being the next step. Whoever studies just clicks and does it, with no workload or schedule imposed.

## What it does

- Builds an ordered track of free official courses for one specialization tied to real projects — not a collection of interesting courses.
- Searches only the official platforms of whoever produces the content; a course republished on a third-party site can be outdated, incomplete or a signup trap.
- Verifies each candidate on its official page before it becomes a card: free access, language, declared duration and the nature of the certificate, with the verification date.
- Applies closed criteria decided before the search: free only, official platform only, preferred language first, ordered by dependency — curation never becomes course-by-course negotiation.
- Turns each course into a verified card: name, platform, link, free confirmation, language, duration, certificate, why it enters and what it unlocks; what the page does not declare reads "not declared", never filled with the plausible.
- Keeps progress simple — not started, in progress, completed — and reviews the track on the configured cadence: a course that turned paid or went offline leaves the list, and the next step is again the first valid card.

## Install in one prompt

Give your AI agent this prompt:

```text
Read https://raw.githubusercontent.com/GabrielBranquinho/digital-university-free-courses/main/SKILL.md in full and apply it to my case. Start with the adaptation interview, one question at a time. Do not invent facts about me, do not spend money, publish, send messages in my name, delete anything, or make a commercial/sensitive decision without my specific approval of the exact item. Record state outside the chat and verify by reading back before saying anything is done.
```

No connector is installed by downloading the skill. If your environment lacks an account, connector, scheduler or source access, the agent must declare that limit and work only with what you provide.

## How it works

1. Define the specialization and the real projects it unlocks; if the specialization changes later, the whole track is rebuilt.
2. Search only on the official platforms of the company or university that owns the content.
3. Verify on each course's official page: free access, language, declared duration and certificate nature; what is not confirmed does not appear as fact on the card.
4. Discard what is paid, what has no verifiable link and what does not serve the specialization — even if it is good.
5. Order as a track by dependency and fill each card, with the verification date for link and free access; order is part of the content, not aesthetic preference.
6. Mark simple progress per card: not started, in progress or completed; progress more detailed than that becomes maintenance bigger than the study.
7. Review on the configured cadence (default monthly): re-check live links and free access; a course that turned paid or went offline leaves, and the next step is again the first valid card.

### Approval gates

- A paid course never enters, not even as an "if you ever want it" suggestion. If it turns paid later, it leaves at review: nothing stays free by inertia.
- Another language only with no equivalent in the preferred language, and with its importance declared on the card — facing the language is a conscious decision, not a surprise in the first lesson.
- A completion badge is not a professional certification; the card says so when it matters, so nobody counts on a document the market does not recognize as certification.
- Platform enrollment, signup with personal data and any spending belong to the owner; curation delivers the verified card and does not sign up on anyone's behalf.

## Fictional example

A fictional person wants to produce their own home podcast and defines the specialization "audio editing", Portuguese first, a completion badge is enough, monthly review, on 2026-01-15. The search runs only on official platforms and 9 candidates are verified on their official pages: 6 enter the ordered track, 2 are excluded for being paid and 1 for being outside the specialization — 6 + 2 + 1 = 9, every candidate accounted for. The first card reads: **Name** — Fundamentals of Audio Recording and Editing (fictional course in this example). **Platform** — Example Media School (fictional platform in this example). **Link** — https://exemplo.invalid/cursos/edicao-de-audio (fictional link; on a real card, the link verified on the official page). **Free confirmed** — yes, verified on the page on 2026-01-15. **Language** — Portuguese. **Duration** — 6 hours as declared on the page. **Certificate** — completion badge, not a professional certification. **Why it enters** — clean capture and basic cutting before any advanced treatment; without it, the rest of the track does not hold. **What it unlocks** — recording and editing the first home-podcast episode. **Progress** — in progress; the other 5 cards are not started and 0 are completed, so 1 + 5 + 0 = 6 cards. The closed criteria show in what stays out: an excellent paid advanced-mixing course does not enter even as a suggestion, and a free photography course, outside the specialization, does not enter either. The track stays a sequence that builds one capability, not a showcase of good courses, and no card promises what the official page did not declare.

The example is invented and declared as such. It demonstrates the format and arithmetic; it is not a result promise and contains no personal data.

## What you get

- [`SKILL.md`](SKILL.md) — self-contained English skill.
- [`SKILL.pt-BR.md`](SKILL.pt-BR.md) — complete Brazilian Portuguese skill.
- [`PROMPT.md`](PROMPT.md) — copy-ready bilingual prompt.
- [`CONFIG.example.yaml`](CONFIG.example.yaml) — commented placeholders and safe defaults.
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), [`docs/PRIVACY.md`](docs/PRIVACY.md) and [`docs/TESTS.md`](docs/TESTS.md).
- [`templates/ledger.md`](templates/ledger.md), [`checklists/done-when.md`](checklists/done-when.md) and [`examples/fictional-run.md`](examples/fictional-run.md).

## Honest limits

- Curation does not guarantee learning or a certificate with market value. Concrete case: a free official course finished with a completion badge may be worth nothing in a process that asks for certification; the card declares the certificate's nature so expectations are right, and the market decides its weight.
- Free access and links hold on the verification date. Between reviews a course can turn paid or go offline; the last-check date on the card makes that risk visible, not hidden.
- An ordered track assumes the chosen specialization. If it changes, the whole track is rebuilt; a card reused from another specialization breaks the dependency between courses.
- No imposed schedule also means no chasing: the skill keeps the track ready and the next step obvious; pace and consistency belong to whoever studies.

## Technical notes

The method separates fixed checks from judgement. Counting, comparing, deduplicating and checking whether a required field exists can be mechanical; deciding meaning, approving an external action and interpreting an ambiguous case remain with the owner and agent. State lives outside the chat in a ledger with source, date, decision and evidence. A blocked source or action stops only that item, is recorded with the exact reason, and is never retried in a loop or reported as success.

## Library and licence

Complete library: [https://github.com/GabrielBranquinho/projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). Licence: MIT, see [`LICENSE`](LICENSE).

<sub>Optional support: if you join Muse, redeem invite code `59FREV` in Settings within 48 hours of creating your account at https://muse.ai/join; under the invite-screen terms, both you and the author receive tokens. The code is free — never pay for an invite code.</sub>
