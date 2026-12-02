# From EPUB to illustration

Book Illustrator looks for scenes where an image helps the reader make sense of a place, an action, or a relationship. For each scene, a brief specifies **who does what, where, and when**. The image should preserve what the reader has yet to discover.

![Book Illustrator pipeline. Preparation assigns paragraph IDs. Candidate scenes get an insertion point. The cast reader, composer, and editor share the prose up to that point. The downstream pipeline reviews briefs, generates and audits images, then exports Color and BOOX EPUBs.](pipeline.svg)

The green block shows the **lab-tested three-pass method** (R15). It is a candidate for the CLI's brief-writing stage. The existing CLI uses its own brief-writing and review process. The R15 evaluation covered the instructions sent to an image model. Image generation with those instructions remains to be validated. [Editable diagram source](pipeline.dot)

## What each pass can read

An EPUB becomes a corpus with stable paragraph IDs. A proposed insertion point sets the cutoff at the end of a paragraph. The lab filters out ineligible XHTML wrappers before building the reading context. A chapter wrapper can appear before its children even when it duplicates prose from much later in the chapter.

Each pass receives the **last 32 eligible paragraphs** and can look up any earlier eligible paragraph by ID. Citations let the next pass check who was present, who performed a gesture, and how old a person was in a memory. A previous detail carries forward when the prose supports its use in the current scene.

| Pass | What it produces |
| --- | --- |
| **Cast reader** | Identifies the moment and who is physically present. Distinguishes who acts, who is acted on, and who observes. Checks the stage of life and cites the relevant prose. |
| **Composer** | Works from the cast and the source. Gives each relevant figure a distinct visual cue, such as a gesture, a position, or a relationship with an object. Records evidence for an exclusion. |
| **Editor** | Checks the exact prompt against the cast and source. Verifies who does what, where, and when. Keeps a sound prompt byte for byte or applies a targeted correction with citations. |

The renderer combines the visual directions with the book's style. Paragraph IDs and citations stay in the review record. In the CLI pipeline, Decisions evaluates the brief before sequence selection. After generation, visual review compares the image with the passage before exporting the color and grayscale BOOX editions.

A nearby later paragraph can clarify a useful detail if it belongs to the same moment and preserves what the reader still has to discover. A separate experiment tested this editorial rule. The R15 confirmation used prose through the cutoff.

## Evaluation

- **Held-out evaluation.** The full method passed 27 of 28 returning-character pairs across eight works. All 28 focal briefs were faithful to the passage, and two blind AI reviews found no spoilers across 56 prompts. In the remaining pair, the second composition left the returning character out of frame.
- **Paired development test.** On the same 28 pairs, adding the editor raised the result from 24 to 25 passes. The editor recovered one material omission and retained the previous 24 passes.
- **Appearance history.** A separate matched comparison passed 21/28 with a record of previous illustrations and 22/28 without one. Both variants could consult earlier prose. The three-pass method can use a character's earlier description even if that character has never been illustrated.
- **Actor attribution.** Two additional blind tests caught the same type of briefing ambiguity that had allowed an image to assign a visible trait or action to the observer. The new prompts clearly assigned the trait or action to the right person. Those tests stopped at the prompt.

## Estimate processing costs

Narrative words drive the text estimate. The number of planned illustrations drives generation and visual review. At the historical production rates, a 7,500-word chapter with five illustrations costs about **USD 0.20** and a 75,000-word book with 50 costs **USD 1.98**. [Per-stage rates and density examples](COSTS.md)

To regenerate the diagram, run this command from the repository root with Graphviz installed.

```sh
dot -Tsvg docs/pipeline.dot -o docs/pipeline.svg
```
