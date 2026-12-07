# Prompts and findings: Andrea Levy pilot

Pilot testing of a local model (Mistral 7B via Ollama) against Google NotebookLM on a small corpus of five publicly available documents relating to Andrea Levy's Fruit of the Lemon:

- Article 1: scholarly article
- Article 2: comparative scholarly article
- Interview 1: published interview with Andrea Levy
- Review 1 and Review 2: book reviews

Source documents are not included in this repository for copyright reasons.

Setup: Mistral 7B run locally via Ollama with default settings (context window: 4096 tokens).

---

## Test 1: Single-document summary

Prompt:

> Provide a 2-3 sentence summary of the following document:
> [document text]

Run separately on each of the five documents.

Findings:

| Document | Result |
|---|---|
| Article 1 | Content broadly accurate, but the length constraint was ignored (five paragraphs instead of 2-3 sentences) |
| Article 2 | Complete task substitution: instead of a summary, the model returned the article's bibliography reformatted in APA style. Likely cause: input exceeded the context window, so only the end of the document was processed |
| Interview 1 | Accurate and substantive, but still one long paragraph rather than 2-3 sentences |
| Review 1 | Accurate, including detail not present in NotebookLM's summary |
| Review 2 | Accurate, but foregrounded bibliographic context over the emotional and psychological arc that NotebookLM captured |

Key observations:
- Reliability varied across documents within the same corpus
- Explicit length constraints were consistently ignored
- On short sources, both tools performed adequately; flattening appeared more likely with longer, more complex material

---

## Test 2: Cross-document themes and motifs

Prompt:

> Based on the following documents, extract the key themes and motifs that appear across them:
> [all five documents pasted together]

Findings:
- NotebookLM: a substantive thematic synthesis (memory, hybrid identity, displacement, historical interconnectedness, racism and resistance), with some interpretive nuances omitted. Failure mode: interpretive flattening.
- Mistral 7B: no synthesis at all. It produced a fluent, confident summary of an unrelated novel not present in the corpus. Failure mode: hallucination, likely due to context overload.

---

## Test 3: People, places and relationships

Prompt:

> Identify the people, places, and relationships mentioned in the following document:
> [all five documents pasted together]

Findings:
- Mistral 7B repeated the same hallucinated novel from Test 2.
- It noticed Andrea Levy's name in the input but used it to reinforce the fabrication, asserting she was not the author, rather than correcting itself.
- This suggests the hallucination is repeatable under the same conditions, and that it can absorb fragments of the real input in ways that make it harder to detect.

---

## Implications

- Local does not mean safe: local deployment helps with data protection but brings its own risks, including silent task substitution and fluent hallucination.
- Context management matters: document-by-document (chunked) processing is preferable to whole-corpus input for 7B-class models.
- Failures are not always visible: outputs can look complete and plausible while being wrong, which makes expert human review necessary in archival workflows.
- Different tools fail differently: NotebookLM's flattening is a gap an expert can spot and fill, while Mistral's fabrication can mislead an unsupervised reviewer entirely.
