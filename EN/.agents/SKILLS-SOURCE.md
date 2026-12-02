# Connected project skills

**Source:** [chris-madsen/Hybrid-RAG](https://github.com/chris-madsen/Hybrid-RAG/tree/main/.agents/skills), including an exact copy of Matt Pocock Skills **v1.3.2**, upstream commit **d1478fcb140db0b93c0c8df17bcfd311844749d0**.

Repository skills for coding agents are installed in this project:

- **grill-me** → invokes the shared **grilling** skill;
- **grill-with-docs** → combines **grilling** and **domain-modeling**;
- **grilling** → asks questions in rounds along the decision tree and does not treat a recommended answer as confirmed;
- **domain-modeling** → maintains the domain glossary and records infrequent, difficult-to-reverse decisions in ADRs.

The files were transferred **without changing their contents** from the specified repository; permission and attribution are preserved in [LICENSE-MATTPOCOCK-MIT.txt](../../.agents/LICENSE-MATTPOCOCK-MIT.txt).

**Installation boundary:** these files are available to an agent that actually discovers skills in the project directory (for example, through the relevant coding-agent configuration). They **do not mean** automatic installation of an external Skill tool in the current ChatGPT chat.

**Within this exercise:** the fictional company does not answer questions. The [QUESTIONS.md](../docs/QUESTIONS.md) register stores recommended answers with approval not obtained, rather than approved decisions. An interactive GrillMe session was not run.
