---
name: onboarding
description: "Get set up on Thema in a few minutes: connect, set your mandate and run a first piece of work on a market you know. Introduces Thema, checks Thema is connected and its permissions are switched on, records the type of firm and the data providers they use, sets up the mandate (the firm's, or for an adviser their current client's), explains the four workflows and how they run, and gets to a first result on a company or market they know. Use when the user is new to Thema, asks to get started, or asks what Thema can do, and whenever another Thema skill finds no mandate or can't reach Thema: new users go through onboarding before any workflow."
---

# Onboarding

This is likely the user's first work with Thema. The goal is a **first result** they can judge: one of the four workflows, run on a company or market they know well, built as a market in Thema they can open. Everything before it is set-up that the first result, and every later run, reads. Keep it short and move to the next step as soon as one is done.

The person answering is an investment professional. Speak in deals, companies, markets and targets, never in tools, records or MCP.

Rules for every step:

- **One question per turn,** and wait for the answer, except where a step says otherwise. Ask with your question tool when the answers are choices: two to four options, recommended first, with no comma inside a label, because selections come back comma-joined. The tool adds a free-text choice the user sees as "Something else"; call it that. Every question uses the question tool, never a plain message: where the answer is something only the user can supply, such as a name or a website, ask it as a text question. A question the user taps past is a skip, never a guess.
- **Every step but the mandate can be skipped.** A skip is an answer: take it and move on. The mandate is required, since every workflow reads it (see step 4).
- **Invoking onboarding is the go-ahead:** open with step 1 without asking whether to start.
- **Started from a workflow:** when another Thema skill sent the user here because they are new, keep their original request. Open step 1 with one line naming it, for example "Before I find add-ons for Acme, I'll get you set up: it takes a few minutes and every result after reads it." In step 5, skip the workflow selector and go straight back to that request.
- **Skills inside steps:** onboarding runs the `mandate` skill and one workflow. When one ends, onboarding's next step replaces that skill's closing offers, in the same response.

## 1. Welcome and what Thema is

Open with this, near-verbatim:

> Welcome to Thema. Your AI now has a map of the world's companies and how they fit together as markets.
>
> You can ask it where to focus, who to pursue or what threats a company faces, and it will look across the whole market to answer.
>
> First I need to learn about your firm. I'll ask a couple of questions, draft your mandate from what I find and check it with you, and then we'll put it to work.

In the same response, call 'get_mandate' as a silent check that Thema is connected:

- **It fails, or the Thema tools are missing:** tell the user to connect Thema in their connector settings and sign in with their Thema account, then wait. Thema is connected once 'get_mandate' returns.
- **It returns a mandate:** keep it for steps 2 to 4. Its firm and thesis section may already give the firm type, and its '## Data sources' notes the providers.
- **It returns none, or a blank one (every section empty and no countries or bands set):** there is no mandate yet, so go on to the permissions check.

**Permissions check.** Once 'get_mandate' returns, check that the Thema tools every workflow needs are switched on, following references/permissions.md. Do it in the same response, silently when everything is on. When something required or needed is off, tell the user what it stops and how to turn it on, then wait for them, as that file says. Don't go on to step 2 with a required capability off unless the user chooses to carry on without it.

## 2. Firm type

If the mandate already gives the firm type, take it and go on. Otherwise ask in one or two short questions. The list is fixed: the type decides how the mandate is set up, so every user picks one of these.

1. **"Which best describes your firm?"** Three options, each with its description:
    - **Investment firm:** "Private equity, venture capital, credit, family office or hedge fund".
    - **Advisory firm:** "Investment bank, consultancy or boutique, working for clients".
    - **Operating company:** "Corporate development or M&A team, acquiring to grow its own business".
2. **"What type?"** Ask only for an investment firm or an advisory firm:
    - **Investment firm:** Private equity; Venture capital; Hedge fund or credit; Family office.
    - **Advisory firm:** Investment bank; Consultancy; Other advisory.
    - **Operating company:** no second question. The type is corporate development.

"Hedge fund or credit" covers two types, because a question holds four options. Tell them apart from the firm's website and deals when drafting the mandate, and ask in step 4's confirm round only if that leaves it unclear. Save the one that applies, never both.

If they type something else into "Something else", ask them to pick the closest type from the list, and note their own words in the mandate's firm and thesis section.

Then ask for the firm's name or website as a text question; for an adviser, also the client's name or website. The mandate in step 4 is drafted from it.

The type is saved in the mandate's firm and thesis section in step 4, not separately.

## 3. Data sources

Say in one line: Thema is the map of the market, their own providers hold the facts, such as owners, revenue and recent deals, and Claude uses both.

1. **See what's connected.** Check, silently, which data providers, CRMs and document stores are connected to Claude, and for each, whether its search and read tools are switched on (references/permissions.md, last paragraph).
2. **Confirm what to use alongside Thema.** Show what you found in one multi-select question, "Which of these should I use alongside Thema?", with every connected source as an option (four per question; more go in a second). They can name providers they use but haven't connected under "Something else".
3. **If nothing is connected,** say so in one line and move on. The set-up check in step 5 says how to connect them.

Keep the list, each source marked connected or not connected: step 4 saves it in the mandate's '## Data sources' notes.

Use these areas to sort what you find and to recognise providers they name; the ones in brackets are less common:

- **Public company data:** FactSet, S&P Capital IQ, Bloomberg, LSEG Workspace (Quartr)
- **Private company and investor data:** PitchBook, Crunchbase, Grata, Preqin (Orbis, Gain.pro, SourceScrub, Harmonic, Specter, Inven, Dealroom, Beauhurst, Grasp)
- **Expert networks and transcripts:** AlphaSense (including Tegus), Third Bridge, GLG, AlphaSights (Guidepoint)
- **News and research:** Bloomberg News, Financial Times, Mergermarket, Gartner (Factiva, Thomson Reuters, IBISWorld, Euromonitor, Statista)
- **CRM and documents:** DealCloud, Affinity, SharePoint, Google Drive (Salesforce)

## 4. Mandate

Say in a line what the mandate is for: every Thema workflow reads it to decide which companies fit and how markets and targets are scored. Then run the `mandate` skill, passing the firm type, the firm's name or website and the data sources from step 3. It drafts without asking first:

1. **Say what it is reading,** in one line, for example: "Drafting your mandate from your website, PitchBook and DealCloud."
2. **Draft it** from the connected sources, the firm's website and the web.
3. **Play it back** as a short summary: thesis, countries, the hard limits for the firm's type with their floors and caps (see the mandate's format), categories, portfolio and data sources.
4. **Confirm only what it is unsure of,** with the question tool: up to four questions in a round, the recommended answer first with a one-line reason, such as "Your platforms have 300 to 5,000 staff, based on your portfolio. Use that?" A question the user taps past is left out of the mandate, never guessed, and listed as open in its notes under Where this came from.
5. **Save it,** and say in one line that it is saved and can be changed at any time on the Mandate page in Thema, with a link to the page once 'create_mandate' returns one; until then, name the page in words.

Who the mandate is for:

- **Private equity, venture capital, hedge fund, credit, corporate development and family office:** one mandate for the firm. Private equity becomes buyout or growth equity in the mandate, as the firm's deals show.
- **Investment banking, consulting and advisory:** the mandate holds the brief of the client they are working for now. Say so: "This is set up for the client you're working on now. For other clients, give me their brief when you start, and I'll use it for that piece of work only."

The mandate is required: the step is done when it is saved, with the data sources in it.

## 5. Set-up check, then first task

Before the first task, confirm what is set up, in a short checklist:

- **Thema permissions:** all on, or which capabilities are still off and which workflows that affects.
- **Firm type:** what they picked.
- **Data sources:** how many recorded, which are connected, and any connected one with its tools switched off.
- **Mandate:** saved, with the open items from its notes (Where this came from) named.

Then say plainly what isn't finished and how to finish it, for example "PitchBook and DealCloud aren't connected yet: connect them in your connector settings and I'll check results against them", "Saving shortlists is switched off in Thema's permissions: turn it on in your connector settings so your targets are saved", or "Your mandate has no size band yet: tell me one at any time". If everything is done, say "You're set up."

If a workflow sent the user here, go straight back to their original request now, with no selector. Otherwise go straight to it: ask which workflow they want to start with, in one selector. Offer the four, the recommended one first for their firm type, each with a one-line description:

- **Screen segments** (segment): where to focus. Query the whole market for the segments worth your time, through a lens such as consolidation, growth or AI disruption.
- **Find targets** (theme): go deep on a theme, its core and adjacent segments, and the companies to pursue, checked against your mandate.
- **Find add-ons** (company): the acquisitions that would most strengthen a portfolio company, found across its whole market.
- **Assess a company** (company): understand a company in the context of its entire market: its competitors, how it compares and what its peers are worth.

Put one line in the question's helper text: "This first one runs step by step so you can steer. Later you can run any of them end to end into a memo, spreadsheet or deck, or just ask a quick question about a market or company."

Recommended first, by firm type:

| Firm type | Recommended first |
|---|---|
| Private equity | Screen segments, or Find targets on a theme from the mandate |
| Venture capital | Screen segments, or Find targets on a theme from the mandate |
| Credit | Assess a company on a borrower or prospect |
| Family office | Find targets on a theme from the mandate |
| Hedge fund | Assess a company, starting from a recent earnings call |
| Corporate development | Find add-ons for their own company |
| Investment banking | Find add-ons for the client |
| Consulting and advisory | Screen segments, or Find targets on the client's market |

The selector holds only four options, so there is no separate skip option. If they tap past it, onboarding ends there: repeat in one line anything not finished from the set-up check, and say they can start any of the four at any time.

Then run the chosen workflow's skill in the loop. It handles the subject, set-up, results and corrections: follow it, and skip any set-up question onboarding has already answered (the mandate and data sources). Onboarding ends with the workflow: its own closing offers are the next steps.
