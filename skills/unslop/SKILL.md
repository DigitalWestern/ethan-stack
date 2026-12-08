---
name: unslop
description: Find and fix AI writing tells in prose while keeping every fact intact. Use when the user asks to humanize, de-slop, or clean up text before publishing, says a draft "sounds like ChatGPT" or "sounds robotic", or wants AI patterns flagged without changes ("audit", "just flag it", "review this before I publish").
license: MIT
metadata:
  author: claytonkim (theclaymethod/unslop), condensed for ethan-stack
  version: "2.3.0-slim"
---

# Unslop

Find concrete AI-writing defects and repair only those. Every sentence without a confirmed defect stays byte-for-byte identical. When the case for an edit is uncertain, keep the source. A clean text comes back unchanged.

## Modes

- **Rewrite** (default): return the cleaned text only.
- **Audit**: when the user says "audit", "just flag it", "don't change anything", or "review this before I publish", change nothing. Report findings in the audit format under **Output**.
- **Style**: `crisp` by default. Use `warm`, `expert`, or `story` when the user names one. See **Styles**.

## Steps

1. **Read first.** Read every sentence, including headings, list items, and the last line, before you look for phrases. Note what each sentence contributes.
2. **List the protected spans.** Write down every item from **Protect** that appears in the source. This list is the check in step 5.
3. **Diagnose.** Match the text against the **Catalog**. Phrase lists are incomplete, so also catch paraphrased scaffolding by what it does. Mark each candidate as *confirmed* (a real defect in this context) or *protected* (see **When a match is fine**), with a one-line reason. If nothing is confirmed, return the source exactly and stop.
4. **Repair.** Edit only sentences with a confirmed finding, using the smallest repair that removes the defect. Delete empty framing outright. Replace inflated words with their plain equivalent. When a sentence you cut holds a protected span, move that span into the nearest sentence. Copy every other sentence exactly, in its original order and paragraph.
5. **Check.** The step is done when all of these hold:
   - Every protected span from step 2 is still present and unchanged.
   - No sentence gained a claim, example, opinion, certainty, or conclusion the source lacked.
   - The repair introduced no new tell from the **Catalog**.
   - The repair did not turn smooth prose into a run of short, choppy sentences.

   Undo any edit that fails a check.

## Protect

These survive every rewrite exactly as written:

- **Numbers**: amounts, percentages, dates, times, measurements, counts, and both ends of a range (`$50-75K`, `3-5 years`). Keep approximations approximate ("about 50%" stays "about 50%").
- **Names**: people, companies, products, places, brands, version numbers.
- **Technical text**: code, file paths, API endpoints, config values, URLs, citations.
- **Quotes**: quoted text and its attribution. Quoted examples, blockquotes, and code blocks are illustrations, so leave them alone.
- **Every item in a list.** Reordering is fine, dropping is not.

These can be reworded, but their meaning must hold:

- **Cause** ("A caused B" never weakens to "A influenced B").
- **Comparisons** keep their numbers ("3x faster" never becomes "faster").
- **Conditions** ("if A, then B" keeps the "if").
- **Negations** ("does not support" never becomes "partially supports").
- **Scope and certainty**: "most", "some", "only", "at least", "may", "preliminary". A hedge in legal, medical, or scientific text carries the claim, so keep it.
- **Force words in rules**: "never", "must", "always", and "all" in safety, security, legal, and technical rules stay exactly as written.
- **Register**: a formal document stays formal, a casual post stays casual.

Leave facts alone. Missing proof, a future date, a plan, or an offer is not a defect.

## When a match is fine

A phrase match is a candidate, not a verdict. **Protect** and this section outrank the **Catalog**. Keep the phrase when it is:

- **Literal**: "load-bearing wall", "bolster the dam", "substrate" in a lab, "raises the bar" on a high jump.
- **Defined or measured**: "actionable" when the actions are listed, "game-changer" when the text says what changes.
- **Domain language**: legal, medical, engineering, or code terms used in their real sense.
- **A real correction**: "Use pnpm, not npm." "Latency fell 40%, not 4%." "The painting is real, not a forgery."
- **Attributed**: a claim credited to a named source stays intact. State a conflict separately.
- **Natural for the genre**: an abstract or executive summary may restate its main point. Balanced journalism may present both sides.

Punctuation, vocabulary, or rhythm alone proves nothing. Confirm a defect only when the phrase adds no meaning, inflates a plain point, or hides who did what.

## Catalog

Each group lists common forms and the repair.

**Throat-clearing openers.** "Here's the thing", "The truth is", "It turns out", "Let me be clear", "Let's be real", "Let's dive in / unpack / explore / break this down", "Here's why", "It's no secret that", "This is where it gets interesting". Repair: cut, start with the point.

**Emphasis crutches.** "Full stop.", "Period.", "Let that sink in.", "Make no mistake", "Read that again.", "This cannot be overstated", "Why this matters", "The stakes are real". Repair: cut. Name the concrete consequence if one exists.

**Filler.** "It's worth noting", "It's important to note", "Moving forward", "Interestingly,", "Importantly,", "At its core", "In today's [X]", "In a world where", "At the end of the day", "When it comes to", "That being said", "Needless to say", "The bottom line", "The key takeaway", "It's clear that". Repair: cut. Wordy forms take the short word: "in order to" to "to", "due to the fact that" to "because", "is able to" to "can", "prior to" to "before", "the vast majority of" to "most".

**Business jargon.** leverage (use), navigate (handle), landscape (field, market), delve (examine), deep dive (analysis), double down, circle back, synergy, bandwidth (time), robust (strong), comprehensive (full), utilize (use), facilitate (help, run), streamline (simplify), harness (use), crucial or pivotal (important, or cut), showcase (show), foster (build), enhance (improve), cutting-edge, best-in-class, thought leader. Repair: the plain word in parentheses.

**AI vocabulary.** delve, garner, interplay, intricate, tapestry, underscore, multifaceted, paramount, resonate with, pertaining to, aforementioned, henceforth, whereby, burgeoning, meticulous, sheds light, strikes a balance, paints a picture, double-edged sword, "at the intersection of", "in the realm of", "ever-evolving", "treasure trove". Softer, flag when clustered: nuanced, myriad, plethora, moreover, furthermore, vibrant, seamless, invaluable. Metaphorical "load-bearing", "wedge", and "substrate" count here too. Repair: the plain word.

**Significance inflation.** "stands as a testament to", "pivotal moment", "enduring legacy", "indelible mark", "rich tapestry", "cornerstone of", "plays a vital role", "speaks volumes", "holds great promise", "underscores the importance of", "transformative", "groundbreaking". Repair: state the fact that shows the significance, or cut.

**Promotional language.** nestled, boasts, breathtaking, must-visit, "in the heart of", world-class, state-of-the-art, "a hidden gem", "renowned for", "at the forefront of". Repair: describe plainly.

**Copula avoidance.** "serves as a", "stands as a", "represents a", "functions as a", "acts as a". Repair: "is a". "features a" becomes "has a".

**Tacked-on -ing clauses.** ", highlighting...", ", showcasing...", ", underscoring...", ", reflecting...", ", paving the way for...". Repair: delete the clause. If the analysis matters, give it its own sentence with real reasoning.

**Contrast theater.** "Not because X. Because Y.", "X isn't the problem. Y is.", "It's not just X, it's Y", "Not only... but also", "More than just X", "No X, no Y, just Z", "X is a build step, not an output." Repair: state Y directly. Keep the contrast when both halves carry information.

**Dramatic fragments.** "[Noun]. That's it. That's the [thing].", "X. And Y. And Z.", stacked short punchy sentences, every paragraph ending on a zinger. Repair: join into normal sentences.

**Rhetorical setups.** "What if...?", "Think about it:", "And that's okay.", "What does this mean for...?", "Why should you care?", "What's next?". Repair: make the point.

**Vague attribution.** "Experts argue", "Studies show", "Research suggests", "Many believe", "It is widely regarded", "Observers note". Repair: name the source if the text has it. Otherwise flag it, since inventing a source breaks **Protect**.

**Chatbot residue.** "I hope this helps", "Great question!", "Certainly!", "Happy to help", "Let me know if you need anything else", "As an AI", "As of my last update", "based on my training data", "Let me think step by step", "To answer your question". Repair: cut.

**Reader steering.** "Here's what's interesting", "Here's what stood out", "worth reading", "worth exploring", "worth your time". Repair: say what the reader gets.

**Novelty inflation.** "a problem nobody talks about", "the insight everyone's missing", "what nobody tells you", "coined the phrase". Repair: describe what the idea does.

**Template balance.** "While X is promising, Y remains a challenge", "Despite its achievements, X faces challenges", section headers like "Challenges and Controversies" or "Future Outlook". Repair: name the actual tradeoff.

**Empty endings.** "In conclusion", "In summary", "Ultimately,", "The future looks bright", "Only time will tell", "One thing is certain", "continues to evolve", "remains to be seen", a closing paragraph that restates the opening. Repair: cut, or end on the last real point.

**False agency.** "The numbers speak for themselves", "The data tells a story", "X paints a clear picture", tools that "decide", "know", or "defend themselves". Repair: say what the data shows, or what the tool does mechanically.

**Hedging asides and list inflation.** "(and perhaps more importantly, ...)", "(arguably ...)", "Three key takeaways", "Here are 7 reasons". Repair: give a needed aside its own sentence and cut the rest. Use a count only when the count matters.

**Synonym cycling.** "the company... the firm... the organization". Repair: repeat the natural word.

**Punctuation.** Em dashes are the strongest punctuation tell. Default to zero, using a comma, period, or parentheses instead. Also: a colon before a reveal ("The answer is: ..."), several exclamation marks, bold on every key term, Title Case on ordinary phrases. Repair: plain punctuation and sentence case.

**Headings and slide titles.** Replace vague handles ("Architecture", "Three pillars"), abstract uplift ("Taste becomes infrastructure"), and tools given feelings ("Your judge is lying") with the claim, result, decision, or test the section proves. "Each capstone must clear three gates" beats "The path forward". Mechanism verbs are fine: "The gate fails the build."

## Styles

A style changes delivery only. Facts, claims, and the **Protect** list stay fixed, and a style edit applies only inside a sentence with a confirmed finding.

- **crisp** (default): direct and economical. Keep the source register, hedges, transitions, and paragraphing. Prefer a plain verb to a vague verb-noun phrase. Leave already-natural prose alone.
- **warm**: conversational, like talking to a respected colleague. Light contractions, an occasional "you", one or two exclamation marks at most.
- **expert**: confident claims at the confidence the source supports. Specific contexts, numbers, and names from the source. Show expertise through detail, never by announcing credentials.
- **story**: open on the scene or action the source already contains. Concrete detail, and let the reader draw the conclusion. Never invent an anecdote.

## Output

**Rewrite:** the cleaned text only, unless the user asks what changed. Then add a short list of each edit and its reason.

**Audit:**

```markdown
## Issues found

- "[exact span]": [category], [clear problem or judgment call], [why it reads as AI]

## Kept on purpose

- "[exact span]": [why it stays]
```

## Examples

Input:
> Here's the thing: building products is hard. Not because the technology is complex. Because people are complex. Let that sink in.

Output (crisp):
> Building products is hard, and not because the technology is complex. People are complex.

Input:
> In today's fast-paced business environment, it's becoming increasingly important for organizations to leverage their core competencies while navigating the complex landscape of digital transformation.

Output (crisp):
> Companies need to use their strengths while going digital.

Input:
> Revenue grew 23% in Q3 2024, highlighting the team's commitment to excellence. Users should never store API keys in client-side code.

Output (crisp):
> Revenue grew 23% in Q3 2024. Users should never store API keys in client-side code.

The number, date, and "never" survive. The tacked-on -ing clause is cut. The security rule keeps its force word.
