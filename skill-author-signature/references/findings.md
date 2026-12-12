# Findings from the session this skill came from

One article, seven versions, one working session in December 2026. This is a single case: it shows where to look, and it is not a benchmark.

## The material

- **The article:** a how-to page of about 2,500 words on a product website, listing eleven exercises. Every exercise used the same three-part template (how to do it, what it does, when to use it), 14 times in all.
- **The author's material:** two essays from the author's older site (2017 and 2019) and the captions of two of the author's videos on the same subject.
- **The tools:** the InfraNodus `analyze_text_signature` tool at its default settings, and an AI-text detector (Pangram, through its MCP server).
- **What was measured:** the article body only, from the H1 to the end of the last content section. No frontmatter, related links or reference list.

## The seven versions

"Main signal" is the persistence of distance from the core theme along the 4-gram path, the heaviest input to the signature's estimate. A negative score leans human, a positive one leans AI.

| Version | What changed | Main signal | Signature verdict | Detector: human-written |
| --- | --- | --- | --- | --- |
| Original | | 0.82 | mixed, -0.03 | 0% |
| 1 | Regrouped by mechanism, template removed, all prose newly written | 0.732 | leaning AI, 0.29 | 0% |
| 2 | Instructions first, thesis stated once, same length as the original, one passage taken word for word from the author's essay | 0.825 | leaning human, -0.49 | 4.5% |
| 3 | Long sections built from the author's essays and captions, barely edited | 0.756 | mixed, 0.09 | 67% |
| 4 | Version 3 reordered into one instruction block and one argument block | 0.91 | leaning human, -0.55 | 70% |
| 5 | Version 4 plus about 170 newly written words of explanation | 0.852 | leaning human, -0.75 | 66% |
| 6 | Version 5 with the newly written passages loosened and their vocabulary concentrated | 0.878 | leaning human, -0.48 | not run |

## What moved the detector

- **Who wrote the sentences, and little else.** Versions 1 and 2 were restructured and cleaned of the usual generated-text habits, and stayed at 0% and 4.5%. The 4.5% in version 2 was exactly the one passage copied from the author's essay.
- **Near-verbatim worked, paraphrase did not.** In version 2 a paragraph paraphrased from the author's video was still labelled generated, with low confidence. In version 3 the same material with only fillers removed was labelled human-written with high confidence.
- **The labels followed authorship passage by passage.** In versions 3 to 5 every passage from the author was labelled human-written and every newly written passage generated. The remaining generated share (30 to 34%) was the exercise instructions and the connecting paragraphs.
- **Reordering did nothing to it.** Version 4 is version 3 in a different order, slightly shorter: 67% became 70%, and the gain came from cutting newly written text.

## What moved the signature

- **Fewer switches between kinds of material.** Version 4 was reached in two attempts. The first put all instructions in one block and the argument in another: main signal 0.779, verdict "mixed". The second moved one short closing section into the instruction block, so the page switched between instruction and argument only once: 0.91, "leaning human". Almost no wording changed between the two.
- **Stating the thesis once.** Version 1 repeated the main argument in four sections and scored worst (0.732, text type "refrain"). Version 2 stated it once and recovered to 0.825.
- **Length.** Version 1 was about 25% longer than the original, and the tool says its main signal falls with length.
- **Sentence rhythm.** The original alternated a long sentence with a short punchline in nearly every paragraph: 0.468, read as no rhythm. Rewritten prose with runs of short and runs of long sentences reached 0.69 to 0.74. A block of uniform short instruction sentences pulled it back down (0.579 in version 4), and loosening those into medium-length sentences pulled it down further (0.466 in version 6).

## Where the signature misled

- **A different node cap flipped the verdict.** The original body at a cap of 500: "leaning human", -0.5. The same text at the default 150: "mixed", -0.03.
- **Page furniture flipped it the other way.** The live page fetched by URL, with its links and reference list: "leaning AI", 0.37.
- **It did not track the detector.** Version 2: "leaning human" here, 95.5% generated there. Version 3: "mixed" here, 67% human-written there.
- **Its best-scoring version is not its most "human" by its own main signal.** Version 5 has the strongest score (-0.75) and a lower main signal than version 4.
- **Most verdicts came with low confidence.** Only three runs reached medium.

## Author-written against generated passages

Version 5 was split by the detector's labels and each part measured separately, with the experimental fields on. The scored signals did not separate the parts: both came back "mixed: too few signals", and on the main signal and on sentence rhythm the generated part read slightly more "human". The difference was in the graph.

| Measure | Author-written part | Generated part |
| --- | --- | --- |
| Structure | focused, has a core | diversified, no core |
| Topic clusters | 9, the largest with 3.1 times its fair share | 11, the largest with 2.0 times |
| Degree of the most connected concepts | 67, 65, 52, 45, 39 | 34, 31, 30, 27, 27 |
| Concentration of connections (gini) | 0.350 | 0.318 |
| Mean distance from the centre | 0.866, read as anchored | 0.908 |
| Variation of that distance | 0.348 | 0.256 |
| Core concepts returning (betweenness alpha) | 0.60 to 0.62, in bursts | 0.48 to 0.50, at random |
| Distinct concepts | 306 in about 1,600 words | 203 in about 830 words |

Cautions: the author-written part was twice as long, and hub sizes grow with length. It was argument, while the generated part was mostly instructions. The gini, the cluster share and the betweenness figures depend less on length.

After the generated passages were rewritten to lean on a few recurring words (version 6), the whole page moved the same way: 414 distinct concepts against 446 in a text about 440 words longer, gini 0.407 against 0.375, largest topic 3.4 against 2.6 times its fair share. Whether a detector responds to that was not tested.

None of these structure measures enter the signature's estimate.

## Patterns in the passages the detector flagged

All were newly written. Nine habits recurred:

1. Uniform imperative sentences: verb first, one action, five to ten words.
2. A tidy range in every item: "two to five times", "thirty to sixty seconds".
3. Lists of three with a decorative last item: "a window, a plant, the grain of a table".
4. Deny, then assert: "The choice is not arbitrary." "We cannot ... What we can do is ..."
5. A metaphor that is then extended over the next paragraph.
6. Balanced two-clause sentences, one after another.
7. Systematic coverage: one sentence for each item, in order, none skipped.
8. Signposting: sentences about what the page will do next.
9. Glosses and disclaimers after most terms and claims.

The author's passages did the opposite: they repeated words freely, started sentences with "So", "And then" and "But also", contained small irregular idioms, hedged in a spoken way ("maybe", "more or less"), and put a 60-word sentence next to a 4-word one.

Two things about the detector's boundaries: a short sentence takes the label of its neighbours (one of the author's sentences was labelled generated because it followed a generated block), and the borderline cases were short linking sentences.

## Mistakes worth not repeating

- Rewriting the whole page before measuring anything.
- Raising the node cap on the first run because the parameter description suggested it for long texts.
- Measuring a URL in one run and pasted text in another, then comparing them.
- Regrouping the content without cutting any, which left the topic switching unchanged.
- Merging a three-part template into paragraphs, which kept the switching inside each paragraph.
- Not looking for the author's existing material until the third version.
- Assuming an unsigned essay on the author's site was written by the author.
