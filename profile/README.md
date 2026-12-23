# Paperflow

[Paperflow](https://paperflow.hagicode.com) is a TypeScript CLI plus a set of LLM skills. The CLI keeps a study's folders, definitions and the links between research objects in an agreed structure, and checks that the study is complete. The skills take an LLM and the person working with it through the cycle: register a source, draft a hypothesis, split it into questions, freeze the decision rule, build the product, write the report, then write the paper. Paperflow does not judge conclusions.

| Repository | What it is |
| --- | --- |
| [paperflow](https://github.com/paperflow-org/paperflow) | The CLI and the skills |
| [paperflow.docs](https://github.com/paperflow-org/paperflow.docs) | Documentation site: guide, architecture, decisions, FAQ (Astro + Starlight) |
| [paperflow-viewer](https://github.com/paperflow-org/paperflow-viewer) | Docker container that renders a study's results as a static site (Astro) |
| [paperflow-demo](https://github.com/paperflow-org/paperflow-demo) | Simulated associativity study; also the CLI's validation target |
| [paperflow-demo-asr-compressed-audio](https://github.com/paperflow-org/paperflow-demo-asr-compressed-audio) | Demo study: does compressing audio change ASR accuracy, cost and speed? |
