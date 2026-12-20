<div align="center">

# Kaimaaral

### Keep what a role knows, even after the person leaves.

**കൈമാറൽ** (*kai-maa-ral*) is Malayalam for *handover*.

[**Try the live app →**](https://kaimaaral.lovable.app)

![English](https://img.shields.io/badge/English-✓-111) ![Malayalam](https://img.shields.io/badge/മലയാളം-✓-111) ![Hindi](https://img.shields.io/badge/हिन्दी-✓-111) ![Tamil](https://img.shields.io/badge/தமிழ்-✓-111)

*Built for SheBuilds Season 04 · Business Operations track*

</div>

---

## Why this exists

Picture a spice trader in Kochi. Their accounts person has been there eleven years. She knows which supplier always invoices late, which customer gets credit without asking, and which order needs the owner's sign-off. None of it is written down.

Then she leaves, and all of that goes with her.

This happens in Indian small businesses all the time. Handover tools assume people will sit down and write SOPs in English. Most people won't, and many don't think about their work in English anyway.

**Kaimaaral lets people just talk.** A short voice note in Malayalam, Hindi, Tamil or English at the end of the day. The AI turns it into a source-backed map of how the role works, and the next person can ask it questions in their own language.

## How it works

```mermaid
flowchart LR
    A["🎙️ Capture<br/>voice, notes, files,<br/>chats, recordings"] --> B["🧠 Map<br/>AI pulls out decisions,<br/>rules, contacts"]
    B --> C["✅ Review<br/>role-holder confirms<br/>or corrects"]
    C --> D["💬 Ask<br/>successor gets<br/>cited answers"]
    C --> E["📋 Plan<br/>30-60-90 day<br/>onboarding"]
```

| Step | Who | What happens |
| --- | --- | --- |
| **Capture** | Person leaving | Records voice notes or uploads notes, documents, WhatsApp chat exports, spreadsheets and screen recordings, in whatever language they think in. |
| **Map** | AI | Reads everything together and pulls out the real judgment: procedures, decisions, approval rules, contacts and things to watch out for. Every item links back to the exact source and quote. |
| **Review** | Person leaving | Confirms or fixes what the AI found. Nothing is saved without their approval. |
| **Ask** | Successor | Asks questions like *"Who approves a discount over 10%?"* and gets an answer with its source. |
| **Plan** | Successor | Gets a 30-60-90 day plan built from real steps. It can't be marked ready until each step has a screen path, decision rules, approvals and a clear "done". |

### Also included

- **Visual map:** a diagram of the role, its categories and each piece of knowledge.
- **Completeness score:** shows where the gaps are *before* someone's last day.
- **Agents:** a Plan builder and a Readiness checker you can run, with saved history.
- **Language choice:** the successor picks a reading language. The original words are always kept.

## Try it in 2 minutes

1. Open **[kaimaaral.lovable.app](https://kaimaaral.lovable.app)** and create an account.
2. Choose your languages.
3. Create the sample workspace. It's a made-up company called *Kerala Spices Traders*, clearly marked as sample data.
4. Open a role and follow the guided tour: **Map → Ask → Capture → Review → Plan**.

The in-app **Read Me** page has a full visual guide.

## Built with

| Layer | Tools |
| --- | --- |
| Frontend | TanStack Start, React 19, Vite 7, Tailwind CSS v4 |
| Backend | Lovable Cloud (Postgres, auth, storage, row-level security per company) |
| AI | Lovable AI Gateway for transcription, extraction, translation, Q&A and plans. Runs server-side only. |

## Run it locally

You'll need [Bun](https://bun.sh) 1.1+, a backend project and a Lovable AI Gateway key.

```bash
bun install
cp .env.example .env    # add your backend values and LOVABLE_API_KEY
bun run dev             # opens on http://localhost:8080
bun run test            # run the test suite
```

Database migrations, storage, sign-in providers and troubleshooting are all covered in the **[setup guide](docs/SETUP.md)**.

<details>
<summary><b>Project layout</b></summary>

```text
src/
  routes/        pages: home, Read Me, sign-in, workspace, role
  components/    role workspace panels, walkthrough, shared UI
  lib/           AI, translation, plan checks, capture logic
  integrations/  backend client (generated)
  test/          automated tests
drizzle/         database schema and migrations
docs/            setup, security, verification and roadmap
public/          static files
```

</details>

## More docs

- [Setup guide](docs/SETUP.md)
- [Security review](docs/SECURITY_REVIEW.md)
- [Workflow verification](docs/WORKFLOW_VERIFICATION.md)
- [Roadmap](docs/roadmap.md)

---

<div align="center">

Selected for **SheBuilds Season 04**: one of 800 builders picked from 3,400 applicants.

![Kaimaaral submitted to SheBuilds Season 04](docs/images/shebuilds-season04-submitted.png)

</div>
