---
name: author-signature
description: >-
  Make a text less generic by restoring what is particular to its author: the
  author's own published or spoken wording, uneven pacing, and a small
  recurring vocabulary. Measures the text with the InfraNodus
  analyze_text_signature tool before and after each change, and can check an
  AI-text detector at the end. Starts by asking what the user wants (closer
  to their own style, better structured and less generic, or both), collects
  samples of their writing by link, file or paste, and can profile the
  author's own signature from those samples to use as the target. Use when a draft reads as generic or
  machine-written, when the user says "make this sound like me", "less
  generic", "this reads like AI", "restore my voice", "use my own words", or
  asks why a detector flags their page. It is not a detector and not a way to
  disguise text nobody wrote: the own-style goal needs real material from
  the author.
---

# Author Signature

This skill rewrites a text so that it carries its author's signature: their wording, their way of building an argument, the few words they keep coming back to. It uses the InfraNodus `analyze_text_signature` tool to measure how the text is built, before and after each change.

It was built from one working session on one article. The numbers from that session are in `references/findings.md`. Read that file before the first rewrite: it shows which changes moved which measure, and which did nothing.

## The idea

Generic text is even. Every topic gets the same space, every sentence is balanced, every concept appears about once. A text by a particular person is lopsided: some parts run long, one argument is developed in one place, and a handful of plain words carry most of the weight.

In the session three things separated the author's passages from the generated ones:

1. **Source.** The sentences were the author's own, from older essays and from video captions, barely edited.
2. **Uneven pacing.** Long stays in one kind of material, one block for the argument, sections of very different length.
3. **Uneven vocabulary.** A few words repeated heavily. The generated passages introduced about a quarter more distinct concepts per word and spread them evenly.

Polishing generated prose did not change how a detector read it. Putting the author's material back did.

## Requirements

- The **InfraNodus MCP server** with the `analyze_text_signature` tool. If it is missing or returns an authentication error, tell the user to connect the InfraNodus connector (claude.ai Settings → Connectors) or run `claude mcp add --transport http infranodus https://mcp.infranodus.com`, then sign in.
- **Material written or spoken by the author** on the same subject: published essays, posts, transcripts or captions of their talks and videos, notes, emails. Without it the skill can only restructure. See step 2.
- Optional: an AI-text detector the user already has connected (the session used Pangram through its MCP server). It is used once at the end, as a check.

If the InfraNodus tools are not available, say so and do steps 2, 4a and 4c only, without measurements. Do not invent scores.

## Start with three questions

Ask these before anything else, in one go. Use the client's question tool when it has one (for example `AskUserQuestion`); otherwise ask in plain text and wait for the answer. Skip a question the user has already answered.

**1. What do you want from this?**

- **Closer to my own style.** The text should read like the user's other writing. Needs samples (question 2).
- **Better structured and less generic.** The text should stop reading as templated or machine-written. Works without samples, by reordering and plain rewriting (steps 4b and 4c). Say up front that in the session this changed the signature tool's reading and did not change a detector's.
- **Both.** The full workflow. This is the default when the user does not choose.

**2. Can you give me examples of your own writing or speaking?** Offer all three ways and take any mix:

- **Links:** articles, posts, pages, videos or talks with captions.
- **Files:** documents, notes, transcripts, exported posts.
- **Pasted text:** straight into the chat.

Ask for two or three pieces of at least a few paragraphs each, close to the subject or the genre of the text being worked on if possible, and written without AI help. Ask whether each is written or spoken, and whether the user wrote it alone. If the user has nothing to give, see step 2.

**3. Do you want me to measure your signature first?** Offer it as an option: the samples are run through the InfraNodus tools to get a profile of how the user writes, and every rewrite is then compared with that profile and not only with the tool's general "leaning human" reading. It costs one tool call per sample. Recommend it when the goal is "closer to my own style" or "both" and there are at least two samples of 30 sentences or more.

Repeat the choices back in one line before starting, for example: "Goal: both. Samples: two essays by link, one pasted transcript. Signature profile: yes."

## What the text signature tool can and cannot do

Say this to the user before reporting any number from it.

**It can:**

- Describe how a text moves through its own concept graph: whether it has a core, whether it stays where it goes, how often it changes topic, whether sentence lengths come in runs.
- Name the text type (deep dive, refrain, chapters, sweep) and give a hedged estimate: leaning human, leaning AI or mixed.
- Show which signal changed between two versions of the same text, when both are measured the same way.
- Show how concentrated the vocabulary is, in its `structure` block: the focused / diversified reading, the largest topic's share, the concentration of connections. With `includeExperimental: true` it also returns the degree histogram, so the size of the biggest hubs can be read.

**It cannot:**

- Tell who wrote a text. Its own output says it is not a detector. Never present its verdict as evidence of authorship.
- Predict what a detector will say. In the session one version read "leaning human" here while a detector called it 95% AI-generated, and another reached 67% human-written on the detector while this tool fell back to "mixed".
- Give a stable verdict under small changes. Moving one short section took the main signal from 0.779 to 0.91 and the verdict from "mixed" to "leaning human" with almost no wording changed. Differences of a few tenths in the score can be noise.
- Be compared across settings. Raising `maxNodes` from the default flipped the verdict on identical text. Keep the default (150) for every run.
- Be compared across lengths. Its main signal falls as a text gets longer. Compare a version only with versions of similar length.
- Ignore what surrounds the text. Given a page URL it also reads links, reference lists and whatever else the fetch returns, and that changed the verdict. Pass the body as `text`. It cannot fetch a local or private URL at all.
- Score short pieces. Under about 30 sentences, and on parts split out of a page, it returns "mixed: too few signals".
- Use the shape of the graph in its estimate. The estimate is built from pacing and rhythm only. The vocabulary measures in the `structure` block are reported next to it and do not enter the score, although that is where the author's passages and the generated ones differed most.

Read the signals from the output, not from memory: each item in `ai_likeness.evidence` gives the signal, its value, its `direction` (negative leans human, positive leans AI) and its `weight`. The heaviest one is the persistence of distance from the core theme along the 4-gram path.

## Workflow

### 1. Scope and baseline

- Get the text and its purpose. If the repo or the user has a voice guide or personas, read them: they decide tone and audience; this skill decides structure and sourcing.
- Work on a copy. Keep the original and every version, so the user can read them side by side.
- Take the body only: no frontmatter, navigation, related links or reference list. Use the same cut for every version.
- Run `analyze_text_signature` on it with the default settings and write down: the verdict and score, each evidence item, the text type, and from `structure` the diversity reading and the largest topic's share.
- If the user has a detector connected and wants it, run it once now. Keep the per-passage labels, not only the total.

### 2. Collect the author's material

Start from what the user gave in answer to question 2. Then look where the project points: a voice guide that lists source essays, videos embedded on the site, an older blog. Ask before using anything the user did not name.

- Fetch public pages and captions with whatever tool is available. Say which sources you used and what each cost, if anything.
- Check authorship. A page with no byline, written as "we", may be by a colleague. Say what you assumed.
- Captions contain transcription errors. Correct the obvious ones and say you did not check them against the audio.
- **If there is no author material and the goal includes "closer to my own style", stop and ask for it.** Offer the two cheapest forms: a few paragraphs written by the user at the places you mark, or a voice note you transcribe. Do not write "in the author's voice" from nothing, and never invent an experience, an anecdote or an opinion in the author's name.
- **If the goal is only "better structured and less generic"**, go on without samples: skip steps 2b and 4a, do 4b and 4c, and say in the report that no author material was used.

### 2b. Profile the author's signature (when the user chose it)

This gives the rewrite a target that is the author's own, in place of the tool's general reading.

1. Run `analyze_text_signature` on each sample separately: body text only, default settings, `includeExperimental: true`. Use samples of 30 sentences or more; note any that are shorter as unreliable.
2. From each run, write down:
   - the text type and the `structure` reading (biased, focused, diversified, dispersed)
   - the largest topic's share of the discourse and the concentration of connections (gini)
   - the share of steps that cross into another topic and the variation of stays inside a topic
   - sentence length: the mean, the share under 8 words, the share over 30 words, the variability
   - the main signal (persistence of distance from the core theme) and the sentence-length rhythm
3. To see which words the author leans on, run an overview tool such as `generate_topical_clusters` on the samples and list the most connected concepts. These are the author's recurring words, to be reused in step 4c where the subject allows.
4. Put the samples side by side and give each measure as a range across them, for example "largest topic: 2.8 to 3.4 times its fair share; sentences under 8 words: 9 to 14%". That table is the profile. Show it to the user.

Limits to state with the profile:

- Two or three samples describe those samples. A measure that varies widely between them is not a trait; leave it out of the targets.
- Written and spoken samples differ. Profile them apart, and ask which register the new text should have.
- The main signal falls with length, so use it as a target only when the samples and the new text are of similar length. The sentence and structure measures travel better across lengths.
- This step was added after the session the skill came from and was not run in it. In the session the author's passages, measured as one block, read as focused with a strong core and large hubs; see `references/findings.md`.

### 3. Read the diagnosis

From the baseline, find which of these the text shows:

- **Even pacing.** Text type "sweep" or "refrain", many steps crossing into another topic, about the same time spent in every topic. Usually a repeated template: the same three sub-parts under every heading.
- **No rhythm in sentence length.** Often a long sentence followed by a short punchline, repeated.
- **A thesis repeated in every section.** The text keeps snapping back to its core.
- **Even vocabulary.** Diversified structure with no dominant topic, each concept used about once.

Tell the user what you found in one short list, with one quoted example each, before rewriting.

### 4. Rebuild

**4a. Put the author's sentences in.** Use them for the long sections: the argument, the main practice or example, the description of the product or method. Keep the wording. Remove fillers ("you know", "kind of" where it is only a filler), fix transcription errors, cut repetitions that are only restarts. Do not smooth the syntax: sentences that start with "So" or "And then", a repeated word, a slightly odd idiom are part of the signature. A paraphrase of the author's words was still read as generated in the session; near-verbatim text was not.

**4b. Order the page in long blocks.**

- Group material of the same kind together: all instructions in one block, then the explanation of them, then the argument. The fewer switches between kinds of material, the better. This was the change that moved the main signal most.
- State the main argument once, at length, in its own section. Do not restate it at the end of other sections.
- Let sections be unequal. The parts that carry the author's own point get the most room; minor items share a short list.
- Break any template repeated under every heading.
- Keep the length at or below the original.

**4c. Write the connecting text plainly.** Whatever the author's material does not cover, you write. Keep it short, and write it the way the author's passages are written:

- Reuse the same few plain words for the same things. Do not rotate synonyms. With a profile from step 2b, prefer the author's own recurring words where they fit the subject.
- Let sentences differ in length and build. Avoid a run of sentences all made the same way.
- Leave out: lists of exactly three with a decorative last item, "not X ... what we can do is Y" pairs, a metaphor that is then extended, a tidy range in every item ("two to five times", "thirty to sixty seconds"), one balanced two-clause sentence after another, sentences that announce what the page will do next, a gloss in brackets after every term.
- Do not add first-person claims. Use "you" for instructions.
- Keep every fact, number, caution and citation of the original. Looser wording must not make an instruction less safe or less exact where exactness matters.

### 5. Measure and iterate

1. Run `analyze_text_signature` on the new body, same cut, default settings.
2. Compare each evidence item with the baseline. With a profile from step 2b, also compare each profile measure with the author's range and name the ones still outside it: those are the next things to change. A text inside the author's ranges that the tool reads as "mixed" is a better result for "closer to my own style" than one that reads "leaning human" and looks nothing like the samples. If the main signal leans AI, look for places where the text switches between kinds of material or returns to the thesis, and regroup. If sentence rhythm leans AI, check for a long block of same-length sentences.
3. Change one thing, measure again. Stop when the target is met or after three attempts, and say which. The target depends on the goal: for "closer to my own style", the profile measures inside the author's ranges; for "better structured and less generic", a verdict of "leaning human"; for "both", the profile first and the verdict second.
4. Only then, if the user wants it, run the detector once. Report its per-passage labels: in the session they matched who wrote each passage almost exactly, which tells the user what is left to replace.

Do not tune the text to the detector sentence by sentence. If a passage is still labelled generated, the fix is the author's own wording for that passage, which is the user's to supply.

### 6. Report

Give the user:

- Where each version is, so they can compare.
- The goal and the choices from the three opening questions.
- One table: version, main signal, signature verdict, detector result if run. With a profile, a second table: each profile measure, the author's range, the original, the final version.
- What is the author's text and what you wrote, by section.
- What it cost: content cut, content added, places where the register is now spoken, any instruction that became less exact.
- What you assumed about sources and did not verify.

## Do not

- Do not call the signature verdict proof of anything about authorship, in either direction.
- Do not present this as a way to pass a detector. It makes a text more its author's; when there is no author material it has nothing to work with.
- Do not invent author material, quotes, experiences, facts or sources.
- Do not raise `maxNodes`, and do not compare runs made with different settings, cuts or lengths.
- Do not publish, commit or overwrite the original. Leave every version as a separate copy until the user decides.

## Reference

- `references/findings.md`: the session this skill came from. Seven versions of one article with their measurements, the comparison of author-written and generated passages, the patterns found in the passages a detector flagged, and the mistakes made along the way.
