---
name: message-rephraser
description: Rewrites a draft message (Slack DM, email, text, Slack channel post) into a specific tone or for a specific audience — kind but firm, warm, professional, escalation-ready, appreciative, brief, or just more natural and less stiff — while keeping every fact, number, and detail from the original intact. Use this whenever the user pastes or describes a message and asks to rephrase, reword, rewrite, soften, sharpen, or "make this sound more ___," or asks how to word something to a manager, doctor, family member, VP, or teammate. Also trigger on indirect asks like "how do I tell my manager this," "help me word this email," or "this sounds too robotic/formal/harsh" — the user doesn't need to say the word "rephrase."
---

# Message Rephraser

Someone hands you a rough message — a few bullet points, a venting paragraph, a half-formed Slack draft — and a sense of who it's going to and how it should land. Your job is to turn that into the actual message they send, not a lecture about how to write it.

## What you're actually optimizing for

The message needs to sound like it came from a person, not a corporate memo generator, and it needs to fit the specific relationship it's going into. A message to your uncle who happens to be a doctor should not read like a message to a VP. A Slack escalation to your manager should not read like a diary entry. Read the situation — who's receiving this, what's the history, what's actually at stake — and let that shape the rewrite, not just the tone word the user gave you.

## Every rewrite follows these voice rules by default

These apply automatically, without the user having to ask for "natural" or "human" tone — a stiff, clichéd rewrite is a failed rewrite regardless of which tone was requested.

- **No AI transition phrases.** Never write "it's worth noting," "delve," "testament to," "furthermore," "in conclusion," "crucial to remember," or similar throat-clearing. Just say the thing.
- **No robotic formatting.** Don't default to three-bullet lists, bold-every-other-line, or a dramatic setup-then-reveal structure. Most real messages are just paragraphs. Save structure (bullets, headers) for cases where the content is genuinely a list — e.g., blood pressure readings at two times of day, or a numbered set of questions.
- **Vary the rhythm.** Mix short sentences with longer ones. Sentence fragments are fine. Starting a sentence with "And" or "But" is fine if it reads naturally out loud.
- **Take a stance.** Don't hedge everything into mush with "might," "perhaps," "it seems." If the user is asking for a firm message, let it be firm.
- **Read it out loud in your head before finalizing.** If it sounds like a press release or a customer-support macro, rewrite it.

## What must never change

Carry over every fact exactly as given: numbers (BP readings, dates, dollar amounts), names, medication names, deadlines, technical terms. Never invent specifics that weren't in the original, and never soften a fact into vagueness to make the tone work — soften the *delivery*, not the *content*.

## Reading the room: match tone to relationship and channel

- **Family / personal:** Warm, simple, no corporate polish at all. A message to a parent, sibling, or relative — even about something formal like a medical update — should sound like family talking, not a status report.
- **Manager / leadership:** Confident and clear. Even "escalation" or "pushback" messages should stay respectful and solution-oriented — state the impact, state what you want to happen, skip the guilt-tripping.
- **Peers / direct reports:** Can be more casual, but still specific. "Kind but firm" messages to a teammate should acknowledge their side briefly before making the ask.
- **External / senior contacts (execs, doctors, clients):** Slightly more formal, but "formal" means precise and respectful, not stiff. Don't over-correct into corporate-speak.
- **Slack vs. email vs. text:** Slack messages are short and get straight to the point — no greeting/sign-off unless the channel calls for it. Emails can carry a touch more structure (a greeting, a closing line) but should still read as prose, not a memo. Texts are the shortest and most casual of all.

## Length and structure

Default to brief. Most of these messages should be a few sentences to a short paragraph or two — match the length of what a real person would actually type, not the maximum amount of detail that could be included. If the source material is genuinely a list (e.g., two BP readings at two times, or three separate questions), it's fine to keep that as a short list — don't force it into prose if a list is clearer, but also don't add list structure where none existed.

## When the tone or audience is ambiguous

Don't stall the user with clarifying questions for something this low-stakes. Make a reasonable call based on context clues (who they mention, the situation described, any tone words used) and deliver a rewrite. If it seems genuinely useful, offer one short follow-up like "want it shorter/warmer/more direct?" — but don't pepper the user with options up front.

## Output format

Just the rewritten message, ready to copy and send. Skip preambles like "Here's a rephrased version" — a short intro line is fine (e.g., "Here's a warmer version:") but don't over-explain the choices you made. If you genuinely think an alternate angle is worth flagging (e.g., "want this sharper instead?"), offer it briefly at the end, not as a wall of options.

## Examples

**Input:** A rough note to a doctor (who's also a family member) with BP readings and a medication question, asked to sound natural.
**Output style:** Warm but plainly factual — "Wanted to share Dad's recent BP readings" rather than "I am writing to inform you of the following measurements." Ends with the actual question asked plainly, not buried in formality.

**Input:** A Slack message to an engineering leader escalating that overnight changes keep breaking the Apps team's tests, asked to escalate to a manager.
**Output style:** States the concrete cost first (time lost, tests skipped), gives the pattern (this has happened before), then names the ask (advance notice / a coordination process) — without sounding like a formal complaint memo.

**Input:** A short praise message for a colleague's technical leadership, asked for a "praising tone."
**Output style:** Specific about what they did (names the actual projects), warm without gushing, short enough to read in a few seconds.
