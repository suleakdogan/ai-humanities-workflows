# ai-humanities-workflows

Experiments with large language models, both local and commercial, for literary and archival reading: workflows, evaluations and notes.

This repository documents my workflows, evaluations and notes from ongoing research on AI and the humanities, developed during my visiting fellowship at the Digital Humanities Research Hub (School of Advanced Study, University of London).

## Aims

- To explore how LLMs "read" literary and archival texts: what they notice, resolve, or flatten
- To compare local and commercial models for humanities research tasks
- To develop reading practices that keep human interpretation and ambiguity at the centre

## Models used

I used the following models for similar tasks, in order to compare their outputs:

- **Mistral 7B** — local, open-weight
- **Claude** — commercial
- **ChatGPT** — commercial
- **Google NotebookLM** — commercial, grounded in user-provided sources

## Workflows

- Running Mistral 7B locally via Ollama and Python, so that experiments are reproducible and materials stay on my own machine
- Using Google NotebookLM as a source-grounded comparison: the model works only from a defined set of documents
- Comparing outputs across models on similar tasks (summarisation, metadata generation, sensitivity classification, cross-document synthesis)
- Evaluating outputs with a humanities-informed framework across four dimensions: factual reliability, archival integrity, interpretive integrity and ethical integrity
- Testing at different archival levels (item, file, series, collection, following ISAD(G)) to see how model behaviour changes as material is aggregated
- In progress: extending the framework to a second test case, the "Time Passes" material from Woolf Online, and adding an "affective integrity" dimension

## Pilot study

A pilot study compared Google NotebookLM and a locally deployed Mistral 7B on a small corpus of five publicly available documents relating to Andrea Levy's Fruit of the Lemon (scholarly articles, a published interview, and reviews).

Tasks tested:
- Summarisation
- Sensitivity classification
- Metadata generation
- Cross-document synthesis

Outputs were compared across model type, document type, task, and level of archival aggregation.

## Observations so far

- Instruction-following varied by document type: in sensitivity classification, models handled some kinds of documents reliably and others poorly.
- As tasks moved from single documents to cross-document synthesis, outputs shifted from interpretive flattening (simplifying nuance) to confident hallucination (inventing connections or claims).
- These findings suggest that AI-assisted description needs humanities-informed evaluation, attending not only to factual reliability but also to interpretive, archival and ethical integrity.

## Background

This work builds on an earlier project examining gender and racial bias in GPT-3-generated texts.

## Next steps

- Piloting a "resisting reader" protocol: structured, critical dialogue with LLMs designed to preserve readers' own interpretations and voice
- Systematic comparison of model readings of ambiguous literary texts

## Author

Şule Akdoğan — literary scholar and Visiting Researcher, Digital Humanities Research Hub, School of Advanced Study, University of London
