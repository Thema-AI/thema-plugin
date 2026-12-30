---
name: onboarding
description: "Get set up on Thema in a few minutes: connect, set your mandate and run a first piece of work on a market you know. Introduces Thema, checks Thema is connected and its permissions are switched on, records the type of firm and the data providers they use, sets up the mandate (the firm's, or for an adviser their current client's), explains the four workflows and how they run, and gets to a first result on a company or market they know. Use when the user is new to Thema, asks to get started, or asks what Thema can do, and whenever another Thema skill finds no mandate or can't reach Thema: new users go through onboarding before any workflow."
---

# Onboarding

Get the user to a first result on a company or market they know. Start without asking, and speak in deals and companies, never tools or MCP.

Ask one question per turn with the question tool, recommended answer first, with two to four options and no commas in labels. Every step can be skipped except the mandate. If another skill sent the user here, name their original request in your first line and return to it after step 5's check. When a skill you run from here ends, go straight to the next step instead of its closing offers.

## 1. Welcome

Open with this:

> Welcome to Thema. Your AI now has a map of the world's companies and how they fit together as markets.
>
> You can ask it where to focus, who to pursue or what threats a company faces, and it will look across the whole market to answer.
>
> First I need to learn about your firm. I'll ask a couple of questions, draft your mandate from what I find and check it with you, and then we'll put it to work.

In the same reply, call 'get_mandate'. If it fails, ask the user to connect Thema in their connector settings and wait. Then follow references/permissions.md, and don't continue with a required permission off unless the user agrees.

## 2. Firm type

Unless the mandate already says, ask which describes them, then which type:

- **Investment firm:** "Private equity" (save as buyout), "Growth equity", "Venture capital", "More types" (then ask: Hedge fund, Credit or Family office).
- **Advisory firm:** Investment bank, Consultancy, Other advisory.
- **Operating company:** always corporate development.

If they type something else, ask for the closest type on the list. Then ask for the firm's name or website, and an adviser's client's.

## 3. Data sources

Explain that Thema maps the market and their own providers hold the facts. Check which providers, CRMs and document stores are connected with their tools switched on, and ask in one multi-select question which to use alongside Thema. Record each as connected or not connected.

## 4. Mandate

Explain that every workflow reads the mandate, then run the 'mandate' skill with the firm type, name or website and data sources. If there is already a mandate, update it rather than starting again. Play the draft back as a short summary with its size, age and funding limits, and confirm only what is unsure, in rounds of up to four questions. List skipped questions as open in its notes, never guessed. Save it and link the Mandate page.

An adviser's mandate holds their current client's brief. Tell them to give you any other client's brief when they start, for that work only.

## 5. First task

Show a short checklist of permissions, firm type, data sources and mandate, with how to finish anything incomplete. Then ask which workflow to start with, saying that this one runs step by step and later ones can run end to end:

- **Screen segments:** where to focus. Recommend for private equity, growth equity, venture capital and consulting.
- **Find targets:** companies to pursue in a theme. Recommend for family offices.
- **Find add-ons:** acquisitions to strengthen a company. Recommend for corporate development and investment banks.
- **Assess a company:** a company against its whole market. Recommend for credit and hedge funds.

Run the chosen skill step by step, skipping questions already answered. If they skip, say they can start any of the four at any time.
