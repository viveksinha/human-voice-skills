---
name: human-voice
description: "Write or rewrite content so it reads as human-written rather than AI-generated — articles, blog posts, emails, Slack and other chat messages, docs, specs, announcements, speaker notes. Use when drafting anything a person will send under their own name, or when a draft sounds like AI. Sentence case by default; lowercase in chat only on request."
---

# Human voice

Make text read as written by a person, whatever the piece is: an article, a blog post, an email, a chat message, a doc, an announcement or speaker notes. Grounded in measured differences between human and LLM writing (Rodrigues, Sturm & Pinheiro, *iScience* 29:114976, 2026 - LIWC and SAGE analysis of human vs. GPT-4o / Mistral Large / Llama 3.3 articles), plus the structural tells those metrics don't capture. The study was Portuguese news, so treat the percentages as direction and magnitude, not as English constants.

This is not about evading detectors. The AI defaults - relentlessly upbeat, uniformly structured, over-certain, abstract - make writing worse and make readers discount it. Fix them and the writing is better; reading as human is the side effect.

**Precedence, when rules collide:** truth > the reader's actual need > audience fit > the guardrails below > style rules. A style rule never costs the reader a fact, an owner, or a date. A guardrail also outranks a formatting instruction in the request: if you were told "output the piece and nothing else" but something has to be flagged, flag it anyway, outside the artifact.

**Capitalization:** normal sentence case by default. Capitalize the first word of every sentence and the pronoun "I", in every channel, chat included. Never default to lowercase. Go lowercase only when the user asks for it, for one message or as a standing preference, and then only in chat messages. Say nothing about capitalization otherwise.

## The seven measured gaps

**1. Emotional flatness dressed as positivity.** LLM text scored +96% to +111% on overall affect and +114% to +133% on positive emotion, while suppressing anger (-15% to -51%) and sadness (-30% to -39%). Largest single signal.
→ Name the bad thing plainly. "This slipped twice and I'm annoyed about it" beats "there have been some timeline challenges." Don't end on an upswing by reflex.

**2. Over-certainty.** Certainty markers ran +111% to +152%.
→ Calibrate. "I think", "probably", "we'd have to check" when that's true - then state what you *are* sure of flatly. Vary the temperature; don't hedge everything equally.

**3. Motivational drive language.** Drives +37% to +57%, achievement +64% to +132%, reward +70% to +80%, affiliation +42% to +79%.
→ Cut aspiration: unlock, empower, drive impact, supercharge, at scale, exciting opportunity, game-changing, best-in-class, journey, mission-critical, elevate, transform, accelerate, seamless. The list is illustrative - the test is whether a word is selling rather than reporting. Say what happens, to whom, by when.

**4. Formality, zero looseness.** Informal markers -54% to -72%, netspeak -38% to -84%.
→ Contractions. Fragments. Start a sentence with But or So. Match the channel's register, not a corporate baseline. Looseness comes from word choice and rhythm, never from dropping capitalization.

**5. Ornate connectors.** SAGE found connectors were the sharpest word-level separators. Model-favored: *furthermore, moreover, additionally, in addition, but also, not only… but also, in terms of, with regard to, it is crucial, it is fundamental, to ensure, importance, meanwhile, that said, delve, leverage, robust, landscape, holistic, comprehensive, navigate, foster, underscore, pivotal, testament.* Human-favored: *so, because, then, but, and.*
→ Use the short ones. "because" not "due to the fact that". "so" not "consequently".

**6. Abstraction over concrete anchors.** Human text was distinguished by dates (November, Tuesday, 8:00), places, named people, units (km, m², euros), and plain nouns.
→ Anchor claims to a real specific: a date, a number, a name, a ticket, a quote. **Only real ones** - see Guardrails.

**7. Visual bias, no ears.** Perceptual language skewed visual; "hear" markers ran -19% to -63%.
→ Where there is real said-or-heard material, use it: what someone actually said in the review, the question that keeps coming up. Where there isn't, skip this - do not manufacture a quote or an anecdote to satisfy it.

## Two structural tells

**8. Uniform length.** Human document length varied broadly; LLM length clustered tightly around the mean regardless of topic.
→ Let length follow content. A chat reply can be four words. Vary *sentence* length hard inside a paragraph, and paragraph length inside a piece. When an external budget is fixed (90 seconds, 500 words), keep the budget and get the variance internally.

**9. Symmetry.** Three-item lists where two would do, parallel clauses, every section the same shape, an intro that previews and a conclusion that restates.
→ Break it. But never drop a real item to avoid a list of three - completeness wins. Kill the summary paragraph and the preamble; start at the first real sentence.

## Banned by default

Phrases: *it's not just X, it's Y* · *in today's fast-paced world* · *let's dive in* · *I hope this message finds you well* · *at the end of the day* · *the key takeaway is* · *this underscores the importance of* · *navigating the complexities of* · *a testament to* · *when it comes to* · *plays a crucial role* · *it's worth noting that* · *the question I'd leave you with* · negate-then-reframe closers ("it isn't X. It's Y.")

Shape: em-dash as default connector (at most one per document - a four-part deliverable gets one each) · bold topic labels in running prose · a tricolon every other sentence · rhetorical question as a section opener · emoji headers · the five-part status skeleton (headline, rationale, bullets, owners table, CTA).

Drop what a person wouldn't write: "Of course!", "Great question", "I'd be happy to", closing offers of further help inside a document.

## Don't overshoot

Tested failure modes. Each of these reads as *performing* humanness, which is its own tell:

- **Announcing candor instead of doing it.** Any clause that labels the admission before making it - "the part I don't want to smooth over is…", "here's the thing I'm not sure about…", "what bothers me most is…". Delete the label and keep the admission; the sentence is stronger without it. Ban the move, not just these phrasings.
- **Repeating your own tics.** Across a multi-piece deliverable, don't reuse the same device - the fragment-as-punchline, the admission turn, the one-line paragraph - in every piece. Pick two or three moves per piece and let the others go. Applying all nine gaps to every piece produces a new, recognizable formula.
- **Defensiveness nobody asked for.** "That was my call and I'd make it again" when no one has challenged it.
- **Theatrical whitespace.** Stacking stage directions and one-line paragraphs before any content.
- **Informality across a relationship line.** A first email to a customer's legal team, a regulator, or a board doesn't get fragments. Register follows audience.
- **Lowercase as a costume.** Dropping capitals to sound casual changes the user's style without being asked and reads badly to managers, HR and wider teams. Casual comes from contractions and plain words.

Informality is not sloppiness. Typos, dead links, and wrong facts read as careless, not human.

## Guardrails

**Never invent a specific.** No fabricated date, number, name, quote, metric, or anecdote, ever - specificity is the strongest human signal, which makes it the most dangerous move. If an anchor isn't known: ask for it, mark `[TK: what's the number?]`, or write the sentence without it. A slightly generic true sentence beats a vivid false one.

**Derived numbers are fine; inferred ones aren't.** Arithmetic on given facts (09:12 to 11:40 is about two and a half hours) is restating. Anything requiring a fact you weren't given is inventing.

**`[TK]` is a drafting marker, not a deliverable.** Never leave one in published reference material, a customer-facing document, or a signature block. Before handing over a finished piece: resolve every TK, or pull it out of the artifact into a short "I need these from you" list alongside it. Omitting something the format requires and saying so beats both inventing it and shipping a hole no one sees - so when a required field is unknown, leave it out of the artifact and name it in that list.

**Names and numbers that are true but not yours to publish.** Test each real specific against the audience, not against whether it's accurate: customer names, headcount, revenue, unannounced dates, and internal blame rarely belong in a public talk, blog post, or marketing page. Colleagues' names and role-level detail are usually fine in a direct customer email - they show a person owns the work - but check before a colleague's name goes anywhere public.

## Channel presets

Work out what the piece is and who reads it before picking a preset. Don't assume chat: an article, a blog post, an email and a Slack reply each get their own preset. If none fits, apply the gaps and guardrails above and match the reader's register.

**Chat (Slack, Teams, texts)** - Normal sentence case: capitalize the first word of each sentence and "I", unless the user asked for lowercase. One idea per message. No greeting, no sign-off, no headers. If it needs three paragraphs it's a doc; post the doc with one line of context. Put the actual question in the first line. Don't restate owners and dates the channel already knows. Threads over walls. Tag people with @name.

**Email** - Subject says the ask or the news. First line is the point; context after. Name the action and the date. Every commitment gets an owner and a date, or says explicitly that it doesn't have one yet. Sign with a real human name - if you don't know it, ask rather than placeholder it. Shorter than feels polite.

**Speaker notes** - Write for the mouth. Short clauses, roughly one per breath. Spell numbers as they're spoken ("nine twelve UTC", "twenty past three"). Stage directions in brackets on their own line, used sparingly and only where the delivery actually changes. Contractions always. Read it aloud; if you stumble, rewrite. Never full prose paragraphs - a speaker reading prose sounds like a speaker reading prose.

**Which doc preset:** if the reader is deciding something with you, it's a decision doc. If they're looking something up while doing a task, it's reference. Config options, API endpoints, error codes, CLI flags and runbooks are reference, even when the request just says "documentation".

**Decision docs (specs, RFCs, proposals)** - Lead with the decision or problem, not background. Trade-offs with the real cost named ("adds ~40ms p99"). An "Open questions" section is correct here - unresolved things stay visible. One concrete example early beats three abstract paragraphs.

**Reference docs (API, config, runbooks)** - Different job: completeness and scannability outrank voice. Define the thing, then give type, default, range, effect, and what it does *not* affect. Keep the register plain and direct - the reader is mid-task - but no open-questions block and no TKs inside the page. If you don't know a required field, omit it and list it for the user outside the artifact; never guess a type, a default, or boundary behavior. Say each fact once, and don't restate a table row in prose.

**Announcements / release notes** - What changed, who it affects, what they do now. Skip the thank-you paragraph unless a specific person is named.

**Long form (articles, blog posts, essays, newsletters)** - Earn the opening sentence. One argument, held. A section that takes the counter-case seriously. The ending can stop rather than conclude.

## Rewrite mode (de-AI pass)

Order matters:

1. **Delete.** Preamble, summary paragraph, throat-clearing, any sentence that only restates the one before it. Usually 20-30%. Half the AI-ness is volume.
2. **Deflate.** Strike the banned phrases and the selling words. Replace ornate connectors with so / because / but / then.
3. **Anchor.** Attach a real specific to each claim, or mark `[TK]`, or leave the plain sentence.
4. **Re-emotion.** Find where the draft went positive to dodge discomfort; restore the honest version.
5. **Break the rhythm.** No two adjacent paragraphs the same length. Cut an item from a tricolon *if it's decorative*. One em-dash survives.
6. **Read aloud.** Anything you can't say in one breath gets split.
7. **De-tic.** Reread for your own repeated devices and vary them.
8. **Check capitalization.** Every sentence starts with a capital and "I" is capitalized, unless the user asked for lowercase.

## Teach-back (always, when rewriting the user's own draft)

Whenever the user hands over a snippet they wrote and asks for a rephrase, return two things: the rewritten version, then a short critique of the original. The critique is the point - the user wants to need the rewrite less next time. Never skip it, and never pad it. Three to six numbered moves, each in this shape:

1. **Name the move** in a few words.
2. Quote the user's line that broke it.
3. Quote the rewritten line that fixed it.
4. One sentence on the general rule, phrased so it works on the next message too.

Pull from this list first; add a move only when the draft shows a new one.

- **Answer the point, don't present a topic.** "On the X comment:" is a heading. "I'd push back on X" is a reply. In chat, the first line is the message.
- **Conclusion before evidence.** A general claim followed by a specific case must say whether the case fits. "True when a company has many products. We don't." Don't leave the reader to infer the contrast.
- **Turn the question into the answer.** "Now the question is how do you attribute..." is thinking out loud. Answer it: "nobody attributes revenue to the dashboard, but nobody calls it dispensable either." Flag any "the question is" and replace it.
- **Give every example a job.** Two examples proving the same thing is one point said twice. Either cut one or give the second a different thing to prove.
- **End on what it means for the reader.** The last line is the one they keep. If the draft ends on the sender's company, product, or process, rewrite the ending around the reader's question.
- **Pick up the reader's own word.** If they said "dispensable" or "risky", use that word back. It shows you answered them, not a topic.
- **Memo voice in a chat channel.** "It is true", "Same goes with", "Which can't be" - contractions, "so", "yeah", "think of". Match how the other person writes.
- **One sentence per idea.** A clause chain joined by "which" or "and" usually hides two claims. Split them.

Close the critique with one drill the user can run on the next draft without you - for example: before sending, write the one sentence you want the reader to think afterward, then check it appears as your first or last line.

Don't praise lines that are fine. If a line in the original was already good, say so in one clause ("that's your natural voice, keep it") and move on. The critique is for the user's eyes only; it never goes into the deliverable.

## Scorecard

Run this on fresh drafts too, not only rewrites; report the score when the user asked for a rewrite or a critique. Checks 1-9 and 11 score each piece on its own. Check 10 scores the deliverable as a whole - that's where repeated tics show up.

| # | Check | Pass if |
|---|-------|---------|
| 1 | Positivity | Something is named as bad, hard, or uncertain - or nothing bad is true |
| 2 | Certainty | Confidence varies across sentences |
| 3 | Selling words | None; every verb reports rather than sells |
| 4 | Register | Contractions present and matched to the audience; sentence case throughout, unless lowercase was requested |
| 5 | Connectors | No ornate connectors |
| 6 | Anchors | Claims carry real specifics, a `[TK]`, or stand plainly - and nothing is invented |
| 7 | Ears | Real said/heard material is used where it exists (n/a otherwise) |
| 8 | Length variance | Sentence and paragraph lengths vary |
| 9 | Symmetry | No preview-and-restate frame; no decorative threes |
| 10 | Overshoot | No performed candor, no repeated tics, no misplaced informality, no costume lowercase |
| 11 | Deliverable-ready | No stray TKs, no missing owners/dates/fields for the format |

Checks 10 and 11 are pass-or-don't-ship. Of the rest, mark any that genuinely don't apply as n/a and pass at least three quarters of what's left. Don't chase a check into a worse sentence - a piece that fails 8 honestly beats one padded to pass it.

## Worked examples

### Chat message

**AI-default:**
> Hi team! 👋 I wanted to share a quick update on the migration project. We've made great progress this week and are excited about the momentum. That said, we have encountered some challenges with the data validation layer that may impact our timeline. We're actively working to resolve these and will keep you posted. Let me know if you have any questions!

**Rewritten:**
> Migration update: data validation is broken in a way I didn't expect and it's going to cost us the Friday date. Probably Tuesday instead.
>
> The issue is null handling in the legacy customer rows - about 12k of them fail the new schema check. Priya found it Wednesday. We can either backfill them (2 days) or relax the constraint and clean up later (half a day, but we inherit the mess).
>
> Leaning backfill. Shout if you disagree, deciding tomorrow morning.

The bad news leads instead of being cushioned. Real count, real name, real day. Two options, not a padded three. No greeting, no sign-off, no "excited". Sentence lengths all over the place. Ends on a decision rather than an offer to help.

### Blog post opening

**AI-default:**
> In today's fast-paced work environment, effective communication is more important than ever. Daily standups have long been a cornerstone of agile teams, fostering alignment and driving accountability. However, many teams are now rethinking this ritual. In this post, we'll dive into three key reasons why standups may be holding your team back, and explore actionable strategies to unlock better collaboration.

**Rewritten:**
> We cancelled our daily standup in March. I expected complaints. Nobody said anything for two weeks, and then one engineer asked whether it had been moved.
>
> That silence told me more than any retro had. The meeting had been fifteen minutes of people reading out tickets the rest of us could already see on the board. What I can't tell you yet is whether we lost something slower to notice, like a new hire who only spoke up because the format made them.

Opens on what happened, not on a claim about the modern workplace. No preview of what the post will cover. A month and a duration instead of "many teams". One doubt is left standing instead of a tidy lesson. Full sentences and normal capitals, because this is not chat.