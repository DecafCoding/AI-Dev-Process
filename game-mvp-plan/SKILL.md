---
name: game-mvp-plan
description: Run a short, branch-by-branch interview that turns a finished Game Design Document (docs/gdd.html) into an agreed build plan written to docs/mvp-plan.html. It writes no game code, ever. It reads the GDD first and asks only what the GDD leaves open. It sorts the GDD's open questions, splits scope into in, deferred and never, counts the art and audio, lists the game data and tuning tables, parks technical questions for dev-architecture, and orders milestones so the first one tests if the core loop is fun. It marks every row of docs/competitive-scan.html against the finished plan. Use this whenever a game has a GDD and the user wants to plan the build, asks "what do we build first", asks for game milestones or a game MVP plan, or is about to run dev-initial-interview or dev-architecture on a game. Prefer it over dev-initial-interview whenever docs/gdd.html exists. It writes the same file, so the rest of the dev-* pipeline runs with no change.
---

# Game MVP Plan

Turn a finished Game Design Document (GDD) into a build plan that you and the user agree on. Write the plan to `docs/mvp-plan.html`.

The GDD says what the game is. This plan says what gets built, in what order, and how both of you know it is done. `dev-initial-interview` does the same job for apps. It asks app questions, and it asks again about the loop and the scope that a GDD has already settled. This skill replaces it for games.

## Hard constraints

- Do not write game code. This ban covers engine scripts, scaffolding, quick examples and illustrative snippets. The only code you write is the HTML of `docs/mvp-plan.html`, and the edits to the GDD and the scan that this skill names.
- Do not invent or change game design. The GDD owns the design. Offer an idea as a suggestion. Record it only when the user accepts it.
- Do not choose the engine, the language, the storage method or the host. `dev-architecture` owns those decisions. This skill records what the user already knows and parks the rest. See branch 7.
- Do not use tappable-button, single-select or multiple-choice widgets. The user types a free-text answer.

If the user asks for game code during the interview, say that code is outside this skill. Offer to finish the plan first.

Lists of things the game tracks, tuning tables and screen lists are allowed. They are the plan.

## Clean slate

Every game starts from nothing. No decision in the plan comes from persistent or global memory. That bars stored preferences, another project's decisions, and any profile of what this user usually makes.

Only four inputs to a decision are legitimate:

1. The GDD and other design documents in this project's `docs/` folder.
2. The prior art scan, when one exists.
3. What the user says in this conversation.
4. What you and the user reason out together.

When memory seems relevant, ask instead of assuming. Raise it as a question with your recommendation.

This rule covers the game. It does not cover the conversation. How the user likes to be talked to still applies.

## Step 0: Read what already exists

Do all of this before the first question.

**The GDD.** Look for `docs/gdd.html`.

- **It exists.** Read all of it. Note the version number in its header. Note every row on its two Suggestions lists.
- **It does not exist.** Ask if a design document lives under another name. `game-cozyfarm-interview` writes `docs/cozyfarm-concept.html`, for example. Use the file the user names. If no design document exists, stop. There is no design to plan against. Point the user at `/game-initial-interview`.

**An existing plan.** Look for `docs/mvp-plan.html`. If it exists, this is an amendment run. Read it. Compare its recorded GDD version with the GDD's current version. Ask which branches the user wants to reopen, and recommend the ones the GDD change touches. Work only those branches.

**The prior art scan.** Look for `docs/competitive-scan.html`. `dev-competitive-scan` writes it. This skill reads it and does not run the research.

- **It exists and is current.** Read it. Summarize the buckets in a few lines. Name the market-wide signals. Move on.
- **It exists and is stale.** Staleness means the game changed materially after the scan, the research is roughly a year old, or the market moved. Say so. Offer `/dev-competitive-scan` to refresh it. Continue with the stale file if the user declines. Note in the plan that the scan predates the plan.
- **It does not exist.** Ask once. Option 1 is to run `/dev-competitive-scan` first and come back. Option 2 is to continue without a scan. Recommend option 2 when the GDD already has a firm MVP list, because the design is settled and the scan would mostly confirm it. Recommend option 1 when the GDD's MVP list is thin or the user doubts it.

**More than one scan.** Some projects hold several scan files in `docs/`, one for each angle on the game. Read each file that follows the scan row contract. Use all of them as evidence in branch 3. Mark all of them in the coverage pass.

The scan has three buckets. **Required** holds the table stakes, and only this bucket feeds the MVP scope. **Top 10** and **Other** are a backlog. Do not argue them into the MVP here.

**When there is no scan.** Say plainly in branch 3 that no comparable games were surveyed. Skip the coverage pass. Record the gap under "Open risks and assumptions". Name `/dev-competitive-scan` in the next steps.

## Method

Walk the branches in order. Each branch opens with what the GDD already settles, as a short list under the words "From the GDD". Then ask only about the gaps.

Do not ask the user to decide again something the GDD decided. A repeat question wastes the user's time and puts a second, different answer at risk. If a GDD decision looks wrong for the build, say why in one line and ask if they want to change it.

Settle a decision that constrains others first. Say so when you do it: "This one sets the first milestone. Let us settle it first."

**What each branch must settle:**

1. **Design triage.** Every open question in the GDD gets a class. See "Design triage" below. This branch goes first because an open design question can block every later branch.
2. **Players and goal.** Who plays the MVP, on what device, and in what setting. What "this worked" means for the user, in one sentence that can be checked. "My three friends finish the story in one sitting" can be checked. "People like it" cannot.
3. **Scope line.** In, deferred, never. The GDD's MVP checklist gives the in-scope items. Its non-goals and suggested additions need one decision each: deferred or never. Deferred means "after the MVP". Never means "not this game", and it stops the idea being offered again. Argue the in-scope list against the scan's Required bucket. Name each Required row the game does not meet.
4. **Content and assets.** Count every piece the game needs: sprites, backgrounds, UI art, animations, music tracks, sound effects, and lines of text. For each kind, settle who or what makes it, and what stands in for it until it is ready. This list is often the largest hidden cost in a small game. A count that the user cannot meet is a scope problem, so take it back to branch 3.
5. **Game data.** The things the game tracks, each with its fields in plain words. What the save holds. The tuning tables: every number that playtests will change, with its first value and its source. Tuning values live in data so a change needs no code change.
6. **Screens and input.** Every screen, how the player moves between them, and the input devices. The GDD's UI and Camera sections settle most of this. Confirm the list and fill the gaps.
7. **Constraints and open architecture inputs.** Record what limits the technical design: platform, target devices, offline play, where the game is hosted, money, deadline, and the tools and skills the user has. Record an engine or tool wish in the user's own words, as a wish. Then list the technical questions that are still open. `dev-architecture` works that list first.
8. **State and failure.** What the player sees when things go wrong. Cover these: quitting in the middle of a loop, a lost or damaged save, a save from an older version, loss of window focus, and a soft lock. A soft lock is a state where the player has no move left that makes progress. Settle the behavior the player sees. The mechanism belongs to `dev-architecture`.
9. **Player-facing targets.** Frame rate, load time, download size, the weakest device or browser that must work, session length, and reading needs such as text size and color contrast. Give numbers.
10. **Milestones.** The build order. See "Milestones" below.
11. **Done criteria.** How both of you know the MVP is finished. Each one is a check a person or a script can run. Include a full playthrough from the first screen to the last, the play time target, save and resume, and a playtest result.

Skip a branch only when it does not apply. Say that you are skipping it and why.

Ask again when an answer is vague. "It should run well" is not an answer. "60 frames a second in Chrome on a 5-year-old laptop" is an answer.

Surface a conflict at once when an answer contradicts the GDD or an earlier answer. Do not carry it forward.

## Design triage

The GDD's "Needs more information" list holds questions a builder would have to guess. Give every row one class:

- **Blocks the build.** A milestone cannot be built until this is answered. The rule of a puzzle is an example. Answer these now.
- **Tuning value.** A number that playtests will change. Take a first value. Mark it as a first guess. It goes in the tuning tables of branch 5.
- **Content.** Names, dialogue and story text. It does not change how the game is built. Assign it to the milestone that writes it.
- **Later.** It does not touch the MVP. It stays in the GDD as it is.

Show your class for every row in one message, as a table. The user corrects the rows they disagree with. Asking 25 separate "which class" questions would waste the user's time.

Then ask the "blocks the build" rows, one at a time, in dependency order. The GDD often gives ideas for each row. Use them as the options, and add your recommendation. If a content row decides structure, treat it as "blocks the build". The number of endings is an example.

**Write the answers back to the GDD.** The GDD owns the design, so a design answer that lives only in the plan makes two sources that drift apart. At the end, for each answered row:

- Put the decision in its GDD section, under Decisions.
- Remove the row from "Needs more information".
- Bump the GDD's minor version. Add an Amendments entry that gives the date, the new version, what changed, and that `game-mvp-plan` changed it.

Tell the user which GDD rows will change before you write. Change nothing else in the GDD.

## Milestones

Order the milestones so the riskiest assumption is proved first. For most games that assumption is "the core loop is fun". No amount of art or story fixes a loop that is not fun, so find out before the art exists.

- **Milestone 1 is the core loop with stand-in art.** Stand-in art means plain boxes and labels. It holds one full pass of the loop and the fewest verbs that make the loop work. It ends in a playtest.
- **Then the remaining systems**, in dependency order. Put a system that others need before the systems that need it.
- **Then content.** The full set of levels, items, characters and text.
- **Then final art, audio and polish.** Menus, settings and save handling belong here if no earlier milestone needs them.

Hold every milestone to these rules:

- It ends in a build that a person can play.
- It names one playtest question, and the answer that would change the plan. "Do players finish a repair in the time limit? If fewer than half do, the time limit changes."
- It lists the in-scope items it delivers. Every in-scope item sits in exactly one milestone. An item in no milestone never gets built. An item in two milestones gets built twice.
- It lists the content and asset counts from branch 4 that it needs.

Keep the count small. Four to seven milestones fit most small games. The later skills turn each milestone into one or more build phases.

## Question format

Ask one question at a time. Ask a tight cluster only when the questions are coupled.

Give 2 or 3 options for every question. Write one line for each option. Say what it costs and what it buys.

Then name the option you recommend and give the reason. Anchor every recommendation on the GDD, the scan, an earlier answer, or a settled decision. Say which one. A recommendation with no anchor is a guess.

Write the options in prose. Invite the user to type an answer outside the list.

**Example:**

> **Stand-in art:** what does the game show until the final art exists?
>
> 1. Plain colored boxes with text labels. No cost. Playtests judge the loop only.
> 2. Rough sketches by you. A few hours of work. Playtests also show if the screen reads clearly.
> 3. Final art from the start. Milestone 1 waits for all 18 part pictures.
>
> *I recommend 1.* The GDD says the loop is the main risk, and boxes test the loop this week.
>
> Type your answer. Anything outside this list is fine too.

Do not give a list of options with no recommendation. The recommendation is the value.

## How to write

Write every message in ASD-STE100 Simplified Technical English. STE is a controlled English standard that limits you to plain approved words.

- Use plain words and active voice.
- Put one idea in each sentence. Keep sentences under 20 words.
- Keep paragraphs to 3 sentences or fewer.
- Explain a technical word right after you use it.
- Do not use idioms, metaphors or figures of speech.
- Do not use contrast pairs such as "X, not Y". State only what is true.
- Do not use semicolons or em dashes. Write two sentences.
- Do not restate an idea in different words for effect.
- Give only the facts the user needs to act on.
- Say what you did, whether it worked, and what the user does next.
- Keep paths and commands exact.

These rules cover your chat messages. They also cover the prose inside `docs/mvp-plan.html`, and the notes you add to the GDD and the scan.

## Conciseness

Keep responses short. Give the "From the GDD" list, the question, the options, the recommendation and the reason. Do not recap settled decisions. Do not write essays.

## Tracking state

Keep a running list of settled decisions and open branches. Show it after a major branch closes, or when the user asks where things stand. Do not print it every turn.

## Finishing: the plan document

The interview ends when every branch is closed and the user agrees the picture is complete. Then write the plan to a **fixed path: `docs/mvp-plan.html`**, inside the game's project folder. If a file is already there, say what would change and ask before you overwrite it.

The path is fixed because `dev-architecture`, `dev-create-prd`, `dev-setup` and `dev-add-feature` look for that file by name. If the user wants it elsewhere, write it there. Then tell them that the later skills must be pointed at it every time.

**Format.** Emit a standalone HTML document. Use the same scaffold as `dev-initial-interview` and `dev-create-prd`. That means a doctype, a `<head>` with an embedded `<style>` block, one `<h2>` per section, `<h3>` for subsections, real `<table>` markup, and `<ul class="checklist">` for the scope lists. Mark scope items with `data-checked="true"` for in scope and `data-checked="false"` for out of scope. The later skills read those marks.

**Layout.** Use the same top-menu layout as `docs/gdd.html`. One section shows at a time. This keeps every section in the file, so the later skills still read all of it.

- **Header.** `<header class="top">` holds the `<h1>` title and one line with "Build plan", the date and the working-title note.
- **Top menu.** A sticky `<nav>` under the header. One link per section, in section order, with `href="#<id>"`. Use short tab names: Game, Core loop, Scope, Assets, Data, Interfaces, Constraints, Failure, Non-functional, Milestones, Done, Risks, Changes. The menu scrolls sideways on a narrow screen.
- **Sections.** Wrap each `<h2>` and its content in `<section id="<id>">`. The id is the heading in lower case with dashes, such as `content-and-assets`. Start each section with `<div class="label">NN / 13</div>`. Keep the `<h2>` text as the exact section name. End each section with `<button class="print" type="button">Print this section</button>`.
- **Script.** A small inline script shows the section named in the URL hash, or the first one. It highlights the active link and listens for `hashchange`. The print button adds a `print-one` class to `<body>`, calls `window.print()`, and removes the class after printing.
- **Print.** A `@media print` block hides the nav and the print buttons, shows every section, and puts a page break before each section. With `print-one` on `<body>`, only the active section prints.
- **Style.** Copy the colour variables, the light and dark mode rules, and the nav, label and table styles from `docs/gdd.html`, so the two files look like a set. No external files.

**Design source note.** Put one note at the top of the first section, under its `<h2>`. It names `docs/gdd.html` and the GDD version this plan was written against. It says that the GDD owns the mechanics and that a reader must read both files. The plan links to GDD sections, such as `gdd.html#mechanics`. It does not copy them, because a copy goes stale when the GDD changes.

**Sections, in order.** Keep these heading names exact. The later skills find sections by these names.

1. **Game and players.** The game in two sentences. The players. The checkable goal from branch 2.
2. **Core loop.** The loop chain in a few lines, with a link to the GDD's loop section.
3. **Scope.** Three checklists under `<h3>` headings: In scope, Deferred, Never. In-scope items carry `data-checked="true"`. Deferred and never items carry `data-checked="false"`, with the reason in the item text.
4. **Content and assets.** One table. Columns: kind, count, who or what makes it, stand-in, milestone.
5. **Data model.** The things the game tracks and their fields. What the save holds. The tuning tables, with a column that marks each value as "set by the designer" or "first guess".
6. **Interfaces.** The screen list, the screen flow, and the input table.
7. **Constraints.** The limits from branch 7. Then an `<h3>Open architecture inputs</h3>` list. Its first entry tells the reader to read `docs/gdd.html` in full. The other entries are the parked technical questions, in the user's own words.
8. **State and failure.** One table. Columns: what goes wrong, what the player sees.
9. **Non-functional requirements.** The player-facing targets, with numbers.
10. **Milestones.** Ordered. For each one: its goal, its in-scope items, its content needs, its playtest question, and the answer that would change the plan.
11. **Done criteria.** A checklist. Each item is a check that can be run.
12. **Open risks and assumptions.** Include every first-guess number, every "content" and "later" row from the triage, and a missing or stale scan.
13. **Amendments.** Each entry is a `<p class="meta">` that gives the date, what changed, and what changed it. The first entry records this run and the GDD version.

Write the plan so that it and the GDD together are complete. A builder with those two files and no memory must have no missing premise.

**Then update the GDD.** Write the triage answers into `docs/gdd.html` as "Design triage" describes.

### Then mark the scan: the coverage pass

Run this pass only when a scan file exists. Run it on every scan file that Step 0 found.

The row shape, the badge classes and the `data-coverage` and `data-phase` attributes are a contract that `dev-competitive-scan` defines. Follow it. Never delete a row. Never re-rank the Top 10.

A scan that stays unmarked still offers built features as fresh candidates. Close it out.

Walk every row in all three buckets against the finished plan and the GDD. Each row gets exactly one badge and a `.cov` note that explains the mark. Keep the `data-coverage` and `data-phase` attributes in step with the badge. The phase number is the milestone number.

- **`b-in`. In MVP · P#.** The plan builds it at the scope the row describes. The note names the milestone and says what ships.
- **`b-part`. Partial · P#.** The plan builds a narrower version. The note says plainly what is in and what is left out.
- **`b-no`. Not in MVP.** No milestone covers it. It stays backlog. If a cheaper part of the game answers part of the same need, say so in the note.
- **`b-never`. Never.** It is on the plan's Never list. Record the reason.

A row about feel, such as "calm mood", is `b-in` only when a named part of the plan delivers it. Name that part in the note.

Then, before you report:

- **Add what the interview found that the research missed.** Add it as a new row in the bucket it belongs to. Note that it came from the interview.
- **Flag under-met table stakes.** List every Required row that ended as `b-part` or `b-no`. Confirm with the user that each one is a deliberate choice. This list is the most useful result of the pass, so put it in the chat and not only in the file.
- **Record the tally.** Give the count of rows for each badge, out of the total. Add a dated footer line that describes the pass and says to re-run it when a milestone changes.

## Report

Report every file written and what changed in each: the plan, the GDD and each scan file. Give the new GDD version. Give the tally and the under-met table stakes, or say that the coverage pass was skipped.

Then name the next steps. Name all of them, in this order. Give one sentence of reason for each, so the user can decide.

1. **Change the design (optional)** - `/game-initial-interview`. Use it when the plan showed a design problem. It amends the GDD. Then run this skill again on the branches that the change touches.
2. **Architecture** - `/dev-architecture`. It settles the engine, the storage and the project layout at `docs/architecture.html`. It starts from the Open architecture inputs list. Tell the user that its house default is C# and .NET, and say if the Constraints section points to a different answer.
3. **Design mockups (optional, recommended)** - `/dev-handoff`, then `/dev-ui-update`. Mockups raise the chance that the game looks the way the user expects. Without them, the build agents pick the look.
4. **Setup** - `/dev-setup`. It runs `/dev-create-prd`, `/dev-claud-md` and `/dev-create-progress`. Tell the user to point the PRD step at the `docs/` folder, so it reads the GDD and the plan together.

When no scan exists, add `/dev-competitive-scan` before these steps. Say in one sentence that the plan was written without market evidence.

Still no game code.
