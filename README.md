# NodCast

**An interactive, agent-assisted scientific reading environment for the terminal.**

NodCast is a keyboard-driven, text-based reading platform designed for focused engagement with articles and scientific papers. Instead of treating reading as passive scrolling, it invites readers to interact with each segment through short written signals called **nods**: acknowledgments, expressions of uncertainty, questions, and other immediate reactions.

Originally started in 2020, NodCast is an existing Python terminal-reading project being revived with a new vision: a human-centered AI reading agent and an open research platform for understanding how people make sense of scientific text.

## What already exists

- **Interactive reading:** Navigate text using the keyboard and respond to individual sentences or segments with affirmative or reflective nods.
- **Custom feedback:** Create personal nods, ask questions, and annotate difficult or interesting passages.
- **Reading-time signals:** The current code records a per-word elapsed-time estimate and updates a running average when nods are recorded on repeated encounters with a segment.
- **Structured documents:** The article data model organizes text into sections, fragments, and sentences, with fields for nods, questions, notes, and reading statistics. Example articles are included in the repository.
- **Read aloud:** Google Text-to-Speech support for listening while reading.
- **Terminal interface:** A Python/curses, keyboard-centric reading experience.

These are capabilities found in the existing codebase; compatibility and installation on current Python environments still need to be tested during the revival.

## Vision: from a reader to an AI reading agent

Most AI tools for scientific papers focus on answering questions or producing summaries. NodCast aims to support the *process of reading itself*, preserving the relationship between the reader, the original text, and the reader's evolving understanding.

The proposed agent will work alongside the reader, not replace the act of reading. A session will consist of repeated, small, explicit interactions (reading transactions): present a passage, observe the reader's chosen response, offer optional help, and continue or revisit the passage. The reader remains in control of the pace and can read without AI assistance.

### Proposed agent-assisted workflow

1. Open a scientific paper or other document and organize it into sections and meaningful reading units, with stable references to the original source.
2. Read at your own pace, acknowledging, questioning, marking uncertainty, or taking notes using short keyboard interactions.
3. Ask the agent to explain a term, equation, assumption, methodology, or a connection to an earlier passage when needed.
4. Receive a source-grounded explanation, a simpler paraphrase, or a follow-up question; distinguish the original text from AI-generated material.
5. Revisit unresolved ideas, optionally check understanding, and continue with the original document.
6. Resume later with a persistent reading state, personal glossary, annotations, and unresolved questions.

Potential interfaces include a command-based agent in the TUI and optional natural-language conversations tied to the current passage. Model-provider adapters, including OpenAI APIs, should allow experimentation without making basic reading dependent on any particular provider.

## Scientific and research opportunities

NodCast's distinctive contribution is the combination of fine-grained reading interactions and text-aligned human feedback. With informed consent and an appropriate study design, it could support research in human-computer interaction, readability, cognitive science, education, scientific communication, and human-AI collaboration.

### How humans understand text

Instead of relying only on a post-reading questionnaire or a whole-document readability score, researchers could study how comprehension evolves across individual passages:

- Which sentences or passages are read quickly, revisited, skipped, or marked as difficult?
- Where do readers pause, ask questions, express uncertainty, or change their interpretation?
- How do reading patterns differ with domain expertise, language proficiency, reading purpose, and document structure?
- Which linguistic or conceptual properties make a scientific explanation feel coherent, fluent, and accessible?
- How do definitions, examples, paraphrases, and AI explanations change subsequent feedback and comprehension?

Timing and nods are imperfect behavioral signals, not direct measurements of understanding or cognitive ability. A long pause may reflect distraction or careful reflection rather than confusion. Research should account for such confounders and validate interpretations against independent measures, such as voluntary comprehension questions.

### Readability, writing feedback, and adaptive assistance

Aggregated, consented feedback could help authors identify passages where readers encounter unclear terminology, missing transitions, ambiguous claims, or reasoning gaps. Controlled studies could compare alternative explanations of the same concept, while agent-assisted reading could personalize help to the reader's needs without silently altering the source text.

An important research direction is to compare unassisted reading with different forms of AI assistance, distinguishing cognitive effort from genuine improvement in comprehension.

### Human feedback for language models

A future opt-in research dataset could associate text segments with reading actions, expressed comprehension, questions, clarifications, and subsequent responses. This may provide useful human feedback for:

- Evaluating how understandable, coherent, and helpful generated scientific explanations are.
- Learning to detect passages likely to benefit from clarification or additional context.
- Comparing plain-language rewrites and alternative explanations.
- Developing adaptive tutoring and reading agents that respond to uncertainty rather than interrupting unnecessarily.
- Training or evaluating language models with appropriately licensed, consented examples and validated feedback.

Such a dataset does not currently exist as a released research asset. Behavioral traces alone should not be treated as ground-truth preference or comprehension labels.

## Privacy and research ethics

The planned research functionality should be local-first and privacy-preserving. Basic reading should not require sharing reading behavior, documents, or notes.

- Make research participation optional and obtain separate, explicit consent for data collection, sharing, and any model-training use.
- Minimize data collection, provide inspection, export, and deletion controls, and avoid sending entire documents to external models unnecessarily.
- Use pseudonymous participant identifiers, appropriate protections for sensitive notes and behavioral traces, and aggregated reporting when possible. Pseudonymization is not a guarantee of anonymity.
- Share or publish research data only when participant consent, source-text licensing, relevant approvals, and applicable law permit it; respect copyrighted and confidential papers.
- Document data collection, study conditions, uncertainty, limitations, and potential sampling bias. Never infer a reader's ability or comprehension from timing alone.

## Proposed development roadmap

| Phase | Goal |
| --- | --- |
| 1. Revival | Restore reliable installation, establish automated tests, audit dependencies and packaging, and preserve the original keyboard-driven workflow. |
| 2. Reading transactions | Introduce stable passage identifiers and a versioned, local event format for visits, active dwell time, nods, questions, notes, and revisits; distinguish inactivity where possible. |
| 3. Agent integration | Add modular AI providers, source-grounded explanations, persistent session context, reader-controlled assistance, and cost-aware API usage. |
| 4. Research toolkit | Add opt-in study modes, consent controls, anonymization safeguards, export tooling, baseline comparisons, and reproducible evaluation methods. |
| 5. Open research | Conduct carefully designed pilot studies, document findings and limitations, and release code, protocols, and eligible datasets under appropriate terms. |

The AI agent, research event schema, consent workflow, and dataset are **planned capabilities**, not claims about the existing release.

## Installation and existing examples

NodCast was primarily developed for Linux. Windows support is experimental, and current installation compatibility has not yet been revalidated.

```bash
pip install nodcast
nodcast
```

The packaged examples under [nodcast/docs/examples](nodcast/docs/examples/) illustrate the original interactive reading format.

Project website: [NodCast](https://puraminy.github.io/nodcast/).

## Support and collaboration

NodCast is seeking collaborators and open-source support to revive the project and make agent-assisted reading and ethical reading-process research accessible to researchers, students, educators, and developers.

We welcome contributions in terminal UI development, scientific document ingestion, AI agent design, human-computer interaction, readability research, data engineering, and research ethics.

Infrastructure and API-credit support, including from the OpenAI Codex open-source support initiatives, would help maintain and test the codebase, develop the agent integration, evaluate source-grounded explanations, and conduct small reproducible pilots. The project aims to publish openly reusable software and research methods; any research data release would depend on consent and licensing.

If you are interested in supporting or contributing, please open an issue or discussion in the [GitHub repository](https://github.com/puraminy/nodcast/issues).

## License

See the [LICENSE](LICENSE) file (GNU GPL v3). The package metadata currently declares MIT, which conflicts with the repository's license file and needs maintainer review before a new release.
