# Story selection, real failure evidence, and link routing

This is a required pre-draft stage, not a style checklist. A polished generic post must not pass because it sounds natural.

## A. Reconstruct the real story (do not fabricate)

When the idea comes from a user's project, inspect its **current** README, implementation, tests, verification notes, commits and release/setup state before authoring. When source access is unavailable, flag the missing proof rather than treating an earlier draft as evidence.

Make an internal **claim ledger** with each claim labeled:
- **Verified artifact** — what file, commit, test or reproducible procedure proves it?
- **User-reported experience** — an anecdote, not automatically a verified benchmark.
- **Inferred implication** — a plausible reason it matters, not measured impact.
- **Unverified or future** — omit from publication or state it as an aspiration.

Extract four elements before writing: (1) the specific friction or failure; (2) the technical boundary or unexpected trade-off; (3) what is actually implemented and tested; (4) the remaining limitation. If you cannot identify both friction and a differentiating mechanism, **HOLD** and propose a proof step.

**No universal memory overclaim:** A same-checkout recent-context hook is not multi-device synchronization, arbitrary worktree search, complete conversation memory, or proof of successful real-task continuation. Recovery of a synthetic marker proves transfer in that fixture, not overall engineering productivity.

## B. Reader-value and novelty gate before drafting

Ask: *What can a knowledgeable target reader learn, test, reproduce or disagree with that is not in a vendor README?* Choose exactly one strong unit: a demonstrated failure recovery; a reproducible implementation boundary; a defensible trade-off; a precise measurement and its limitations; or a newly useful tool/workflow with explicit scope.

**README-substitution test:** If the post is essentially “I built X; it does Y; here is the link,” adding a relatable intro is not sufficient. Add actual mechanism and an honest failure/limitation, or HOLD.

**Reader-context test:** Assume the reader has never heard of the project. Give enough context to understand the problem **and** why the cited action solves part of it. A one-liner about double-counting purchases or sharing context is not enough if readers don't understand the boundary that causes it.

**Adversarial test:** Find the strongest objection and explicitly prevent misleading impressions. Do not use synthetic success statistics as claims of user impact.

## C. Produce distinct story maps for channels

Write a **private** one-line story map per candidate platform before prose. These are not publishable drafts:
- LinkedIn: experienced friction → specific implementation choice → evidence and caveat → why another engineer should care. Prefer an accessible but precise story, not product marketing or a resume update.
- X: one immediately useful implementation insight or failure result, with minimal setup and a usable link. If the issue cannot be understood with necessary context in one post, use a thread only when each addition brings a new fact; otherwise HOLD instead of compressing away all explanatory value.
- Blog: original reproducible method, architecture, failure modes, security assumptions, comparisons, and verification, not a longer announcement.

**Multi-platform:** Assess all three independently. Two platforms may both be PUBLISH if there is a genuinely differentiated native story and recent publishing cadence does not create undue repetition. Do not impose an invented universal 48-hour cooldown. Don't output cross-post clones.

## D. Choose one justified link

Determine the reader's primary job: **understand/audit**, **install/use**, or **review experiment**.
- Use the **canonical GitHub README** when setup has extra steps, security details, important caveats, verification evidence, or the directory listing is unverified. A GitHub repo can also serve as the evidence link.
- Use an **exact independently verified skills.sh listing** only when it's live, correctly names the package, and its instructions lead to a usable setup. A valid `npx skills add` command does not prove that directory listing is indexed or visible.
- Use an explicit installation command in the copy only when the target platform can accommodate it and readers benefit more from an immediately actionable command than a source link.
- For external destinations, inspect the target before claiming that it's live or works. Never invent a skill listing, installation result, metrics or a universal link-performance rule.
- Prefer one primary link per social post. Do not claim links are algorithmically suppressed without current evidence. Don't force the link into the first sentence if it obscures the takeaway.

## E. Pre-flight check and decision

Return to the editor (not the public framework repo):
```text
Verified source: exact path and timestamp/ref
Reader + unmet need:
Friction → tested mechanism → remaining limitation:
What this adds beyond the README:
Strongest technical objection:
Link goal + verified destination:
LinkedIn story map + PUBLISH/ADAPT/HOLD/SKIP:
X story map + PUBLISH/ADAPT/HOLD/SKIP:
Blog story map + PUBLISH/ADAPT/HOLD/SKIP:
Missing material proof:
```

Only after that pass should the skill draft requested channels. **Do not inflate a weak idea's /40 score**, and never call a draft publish-ready when a material hard gate is unresolved. No engagement guarantee, no virality claim. Keep all real post text, private cases and content records in chat or an approved private workspace—**never the public repository**.
