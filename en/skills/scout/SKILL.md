---
name: scout
description: Competitor / product research — analyzes how others solve the same problem in order to make a decision, producing an HTML report with screenshots and a judgment framework. Trigger when the spec has several approaches still undecided, when building a new feature and wanting to know how the industry solves it, or when the user says "competitor research", "competitive analysis", "find competitors", "how do others do this", "check Mobbin for references", or "product research". Not for hunting visual inspiration, and not for looking up what a particular screen in a particular product looks like.
---

# Scout

Purpose: **Find the assumption behind a design, test whether that assumption holds in our context, and if it does, work out how to transform it.**

Not to look at what others look like, and not to lift what others built. A descriptive feature-comparison table can't drive a decision, because it doesn't explain why. Only conclusions that carry assumptions, applicability conditions, and failure scenarios can be argued against — and tied back to our own spec for testing.

**Whether to use this skill**: You have a spec or requirement in hand, and several approaches are still undecided → use it. Hunting for layout or visual inspiration → don't; that's a different activity. Wanting to know what some screen in some product looks like → that's a lookup; just search.

## Steps

1. **Read the material, place the references**
   Read the spec (Notion / SPEC.md / ticket) and any screenshots or links the user provided. Identify — out loud, on the spot — which product a screenshot shows: the user often doesn't know what they pasted, and that image's role will steer the entire search direction.

2. **Ask before searching — searching without asking is the biggest waste**
   The cost of searching in the wrong direction far exceeds the cost of four questions. Ask them all in one AskUserQuestion call, and give every question a "this is exactly what I want to see how competitors solve" option, so the user can throw the question back to the research:
   - What role does the reference you provided play? (build it like this / just an example, find something better / I want to know whether this is any good) — these three lead to completely different searches.
   - Which undecided spot in the spec should this research answer? Research without a target turns into generalities.
   - Who is the user — and who is it **not**? One sentence of "who it's not" deletes an entire class of irrelevant competitors.
   - Platform scope and hard constraints? (desktop / mobile / both, count limits, whether the backend can play along)

   **When to switch to `/interview`**: if the answers reveal the fuzziness lives at a deeper level — the user themselves can't articulate whose problem they're solving, or the requirement is really several sub-projects that should be split, or three of the four questions come back "not sure" — stop, and run `/interview` first to settle the skeleton layer; don't go searching while fuzzy. A report searched under fuzziness looks rich but yields not a single usable conclusion.

3. **Work in parallel: bare derivation + multi-angle search + existing-code inventory**

   **Bare derivation (write it before the search starts — this is the anti-copying foundation)**: Pretend there are no competitors to look at, and write three to five lines of "how we would reason through this problem ourselves" from our spec, hard constraints, and the job the user is trying to get done. This first-principles baseline must never be deleted — competitor material may only **correct** it (which assumption was wrong, which constraint was missed), never replace it. Search first and derive later, and the cases will anchor you: the whole report ends up starting from "what others built" instead of "our problem".

   **Search**: Split the same requirement into at least four to six angles and search each separately; don't throw the whole requirement in as one query. Generic angle types —
   - Entry point (where this capability gets invoked from)
   - State presentation (how "enabled / in progress" is made visible)
   - Long-running or async behavior (how things that take a long time are handled)
   - Invocation and input methods (slash, mention, keyboard shortcut)
   - Progress and result display (how the system reports what it did)
   - Narrow-screen degradation (what mobile sacrifices first)
   - Permissions and settings source (who decides what users can use)

   Tool division (requires the [Mobbin](https://mobbin.com) MCP connector; when it isn't installed, fall back to web search plus screenshots from product sites and review articles — the rest of the steps stay the same): `search_screens` for single screens, `search_flows` for multi-step flows, `search_sections` for website sections. Search desktop and mobile separately; don't assume mobile is desktop shrunk down. **Explicitly ask for cases that contradict each other** — total agreement means you've only found the convention, and convention tells you what's common, not why.

   **Breadth floor (apply unless the user asked for a quick look)**:
   - Sources span at least four types, with every type represented: (1) live product screens (Mobbin, official docs, hands-on use); (2) academic papers or user research, to answer "what users actually do" rather than "what the product looks like"; (3) industry reports or first-hand articles (official blogs, a design team's own write-up of its approach); (4) adjacent fields — a different industry solving the same problem (for a knowledge-base question, look at news explainers, data journalism, library search).
   - Case count: 20 or more, in 5–7 groups; each group has at least 3 cases, at least 1 of them a counterexample or an opposite approach. A report with 8–10 cases only shows the convention.
   - Group by "which of the user's questions it answers", not by product category or company. The same product can appear in more than one group.
   - Stop at saturation: stop only when new cases keep fitting existing groups and overturn no group's conclusion. If new groups are still appearing, keep searching.

   **Depth floor (every case)**:
   - Write down to visible detail: the actual on-screen text, numbers, button names and fields — not a summary like "has filtering".
   - An interactive approach needs at least two shots, before and after the action (rest / hover / opened / drilled down), with the state named in the caption. With only one steady-state shot, all dynamic behavior is labeled inference.
   - Papers and reports are cited to a specific finding (a number, what participants did, who was studied), with its scope of applicability stated; citing only a title is not a source.
   - Where a product can be used hands-on, use it and take the screenshot yourself rather than relying on second-hand shots.

   **Code inventory** (do it whenever there's a repo — this is the step most easily skipped): In parallel, dispatch an Explore agent to inventory the existing code, requiring an "already exists / net new" comparison table as output. This step often flips the conclusion from "build the whole thing" to "most of the parts already exist", directly changing the scope assessment. Without it, the report stops at "how others do it" and never reaches "how much we should build".

4. **Build the judgment framework — before writing the report**
   Once the material is collected, produce three things before writing any section:
   - **The one-sentence problem**: what are these products actually solving for the user? (e.g. "not a settings problem — an expectation-calibration problem")
   - **Mental models**: the two to four ways users might imagine this problem, and their axes of divergence (e.g. "who decides" and "scope of effect"). Draw it as one diagram.
   - **Journey moments**: slice the experience into moments; for each, mark the question in the user's head, and whether we can currently answer it.

   ⚠️ **Re-derive the mental models every time.** Last time's set grew out of last time's problem; new problem, new set. Reusing the old ones is where this skill breaks most easily.

5. **Place the cases into the framework**
   Every approach gets the same four-line annotation:
   - What it assumes is going on in the user's head
   - Where in the journey it speaks up
   - How it breaks when the assumption fails
   - In our context: whether the assumption holds and on what evidence; if it holds, how to transform it (what changes, what stays, and why); if it doesn't, say plainly that it is not adopted

   Case-card field names are "On screen / Design assumption behind it / Does it fit us / How to transform it". Don't use fields or headings like "what to borrow" or "worth borrowing" — they let the reader skip "does it fit" and go straight to lifting it.

   There is no absolute better or worse in design. An approach holds only when "the mental model it assumes" matches "the one our users actually hold". Every conclusion must come with "under what conditions to switch to the other approach".

   Cases are **evidence about assumptions**, not a menu of options: the report may not contain "do what X does"-style conclusions — only "X bets on assumption P; P holds / does not hold in our context, and the evidence is …". An approach becomes a direction only after its assumption survives the test; what can't be tested gets labeled "unverified".

6. **Counterexample pass (mandatory before delivery — don't wait to be asked)**
   Take your strongest, most settled-looking conclusion and actively hunt for counterevidence: does any product deliberately do the opposite? How do they handle the problems you listed? If no counterexample turns up, state which directions you searched — **failing to find one does not count as confirmation**. The most fragile part of the report is usually the "everyone does it this way, so it must be right" passage — and it reads as the most persuasive.

   Run two checks at the same time:
   - **Label observation vs. inference separately.** Mobbin provides static screenshots; inferring dynamic or temporal behavior from a single image ("the input box is locked while it's running") is actually speculation. Competitor research is where the rule "a single steady-state screenshot cannot support temporal inferences" gets violated most easily, because all the material is static.
   - **Falsifiability.** Pick a conclusion at random and ask "what fact would it take to overturn this?" If there's no answer, that passage has no content — rewrite it.

7. **Produce the report**
   A single HTML file saved in the project's `docs/`, skeleton from `assets/report-skeleton.html` (four block types: framework blocks, case cards, direction cards, edge-case checklist; plus an evidence-label legend and in-page screenshot zoom). The skeleton defines only styling; **the section structure is determined by the problem — don't copy the previous report's outline**.

   Every report embeds the **comment layer** + a footer "copy all feedback" exit: use the ready-made snippet `assets/html-comment-layer.html`, embedded per the three steps at the top of the snippet. The reader's per-section feedback is the most valuable thing this research brings back; no comment box means throwing it away.

   Opening structure: three short paragraphs — Background / Tension / Conclusion — stating which decision this report serves and what it concludes, followed by a "How to read this report" block explaining the evidence labels.

   Screenshot rules:
   - Always download into a same-named `-assets/` folder. Source URLs are short-lived; hotlinking will rot.
   - Clicking an image enlarges it in the page (lightbox: click or Esc closes, Enter also opens). **It must not navigate to an external page.** The reader needs the image next to the analysis; leaving the page breaks that. The skeleton has this built in — don't wrap images in links.
   - The original source is a text link on the product name in the caption; the image itself is not a link.
   - Images must be large enough to read the interface text; beyond two columns you start sacrificing detail — widen the layout instead.
   - Keep live screenshots and your own drawings apart: anything you drew, and any sample data, is labeled "Illustration" with a note that it is not a live screen.

   Evidence-label rules:
   - Every conclusion carries one of three labels: Source / Inference / Illustration. A Source has a link, and the page was actually opened and checked, with the check date given.
   - An Inference says which sources it connects.
   - What wasn't found or isn't verified yet (no interviews done, no quantitative data, no public material on a product) gets its own section. Don't leave it out.

   Required content: judgment framework first; every section leads with its conclusion; three directions from "embarrassingly small" to most complete, with pros/cons and a recommendation — **the first line of every direction card must be "the assumption it bets on + the result of testing that assumption in our context" (citing our spec or our users' evidence); competitor cases may appear only from the second line on, as supporting evidence — "product X does it this way" is not a reason**; an edge-case checklist (count limits / truncation / empty states / insufficient permissions / mid-flight cancellation / state conflicts); the existing-code comparison table; and a **search log** (which angles were used, how many screens were scanned, which directions were discarded; plus how many sources of each of the four types, how many cases in total, and how many groups).

8. **Pre-delivery self-check**
   - Are there cases that contradict each other? Total agreement means the search was too narrow.
   - How many "but", "unless", "not applicable when"? Zero means collection without judgment.
   - Does every approach have its four-line annotation? Does the fourth line say how to transform it, or that it is not adopted — rather than only describing someone else?
   - Does every conclusion carry Source / Inference / Illustration? Is there a section for what wasn't found?
   - Was the counterexample pass done?
   - Enough breadth? All four source types, 20+ cases, at least 3 per group including 1 counterexample. If not, go back and search, or state at the top that this is a reduced-scope version.
   - Enough depth? Pick three cases at random: is the actual on-screen text or a number written down, and do interactive ones have before and after shots?
   - The word scan is only a symptom check: if "copy", "replicate", "worth copying", "borrow", "worth borrowing" show up, the reasoning chain in that passage is broken — swapping the word doesn't fix it. Every recommended direction must be able to answer three questions — what assumption does it bet on? Why do we believe that assumption holds in our context? What evidence would overturn it? Directions that can't answer get deleted, or explicitly downgraded to "unverified".
   - Is the bare-derivation baseline still in the report? Say exactly which of its lines the competitor material corrected — a baseline with zero corrections means the search brought back no information; a baseline discarded wholesale means the cases anchored you.
   - Are all screenshots local, enlarging in the page on click without navigating away, with the source link in the caption and legible text?
   - Was it actually opened in a browser? (When verifying via screenshot, first confirm the scroll position is at the top or use a full-page capture — otherwise you'll capture the blank area below the content and misjudge the page as broken)

9. **Hand off**
   After the report is delivered, the user picks a direction. Once picked:
   - Needs a spec → `/kickoff` (this report's direction comparison and edge-case checklist are exactly the material for kickoff step 4 and the unknowns list)
   - Edge-case items that need the user's call → `/interview`

## Principles

- **Ask before searching.** Four questions cost far less than a search in the wrong direction.
- **Hunt contradictions, not consensus.** Conflicting cases carry information; agreeing cases are just convention.
- **Re-derive the mental models every time.** The old set is the product of the old problem.
- **Static material cannot support inferences about dynamic behavior.** When you infer, label it as inference.
- **Conclusions must be falsifiable.** A sentence that can't be argued against says nothing.
- **Competitors are an evidence base for assumptions, not a menu of solutions.** Conclusions are derived from "our problem + assumptions that survived testing"; competitors are cited only as evidence, never as the reason.
- **Describing others is not the goal.** Every passage must be able to answer "so what should we build, and why".
- **Read the image without leaving the page.** Screenshots enlarge in place; the source link lives elsewhere.
- **Breadth comes from source types, depth from visible detail.** More of the same kind of source is still just convention; a case without concrete text, numbers, or before/after states is just a list entry.
