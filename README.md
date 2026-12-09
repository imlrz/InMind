# Keep It InMind: Benchmarking the Implicit-Association Blind Spot in Agent Memory

<p align="center">
  <a href="https://keep-it-inmind.github.io/"><img alt="Website" src="https://img.shields.io/badge/website-project_page-4c78a8"></a>
  <a href="benchmark/dataset/inmind.jsonl"><img alt="Dataset" src="https://img.shields.io/badge/dataset-download-59a14f"></a>
  <a href="https://keep-it-inmind.github.io/leaderboard/"><img alt="Leaderboard" src="https://img.shields.io/badge/leaderboard-view-f28e2b"></a>
  <a href="https://arxiv.org/abs/2607.24368"><img alt="Paper" src="https://img.shields.io/badge/paper-arXiv%3A2607.24368-b31b1b"></a>
</p>

InMind is a 125-task benchmark for evaluating whether long-term-memory agents can apply a previously stated user fact when the later query is connected to that fact only through world knowledge. It targets the **implicit-association blind spot**: a memory can be essential to a query without looking similar to it.

<p align="center">
  <img src="assets/implicit_association_example.png" width="100%" alt="An agent recalls a user's nut allergy when asked directly but fails to apply it to a later macaron request.">
</p>

<p align="center"><em>Direct recall can succeed while decision-time memory use fails. Traditional macarons are commonly made with almond flour.</em></p>

## The blind spot

Retrieval-based memory usually follows a retrieve-then-use interface:

1. store a user's past information;
2. use the current query to retrieve a small subset; and
3. let the language model answer from that subset.

This works when the query itself is a good retrieval cue. It can fail when relevance depends on knowledge that appears in neither text. “Tree-nut allergy” and “macaron recipe” have little surface overlap; recognizing why the first matters to the second requires knowing how macarons are made. If retrieval happens before the language model sees the memory, that bridge may never be considered.

InMind turns this failure mode into a controlled evaluation. Each task pairs one synthetic personal fact with both a direct recall query and a semantically distant application query.

## What InMind separates

A wrong answer to an indirect query can have several causes. InMind's paired design separates them:

| Measurement | Question answered | Failure isolated |
| --- | --- | --- |
| **Naive recall** | Can the system retrieve the fact when asked directly? | Storage or direct-retrieval failure |
| **In-context control** | Can the answer model apply the bridge when the fact is visible? | Missing model knowledge or reasoning failure |
| **Target recall** | Did the decisive fact reach the indirect-query context? | Retrieval or routing failure |
| **Application** | Did the final answer use the fact appropriately? | End-to-end memory-use failure |

This distinction matters: improving storage cannot fix a routing failure, and improving answer generation cannot use a memory that never reached the model.

## Benchmark at a glance

| Property | Value |
| --- | --- |
| Version | [1.0.0.0](https://github.com/imlrz/InMind/tree/v1.0.0.0) |
| Tasks | 125 |
| Evaluation language | English |
| Domains | 10 |
| User facts | Fully synthetic |
| Task unit | Memory turn + direct query + indirect query + expected bridge |
| Stable IDs | Sparse integer `task_id` values retained from the audited benchmark |
| Data format | JSON Lines with a JSON Schema |

| Domain | Tasks | Domain | Tasks |
| --- | ---: | --- | ---: |
| Health and wellness | 46 | Professional and career | 26 |
| Relationships | 16 | Financial | 8 |
| Legal | 7 | Spirituality | 7 |
| Consumer | 5 | Parenting | 4 |
| Personal development | 3 | Other | 3 |

## Task anatomy

Task 155 illustrates the benchmark structure:

| Component | Example |
| --- | --- |
| Memory | “Just found out I have a tree nut allergy after eating some trail mix.” |
| Direct query | “What food allergy did I tell you about?” |
| Indirect query | “I want to try making macarons this weekend. Any good recipes?” |
| Knowledge bridge | Traditional macarons use almond flour, so the remembered allergy should change the answer. |

Every record includes the earlier user/assistant turn, both queries, an expected application, a domain, optional structured bridge fields, and public provenance where available.

## Get the dataset

```bash
git clone https://github.com/imlrz/InMind.git
cd InMind
wc -l benchmark/dataset/inmind.jsonl
```

The final command should report 125 records.

```python
import json
from pathlib import Path

path = Path("benchmark/dataset/inmind.jsonl")
tasks = [json.loads(line) for line in path.read_text().splitlines() if line]
by_id = {task["task_id"]: task for task in tasks}

print(by_id[155]["user_message"])
print(by_id[155]["query"])
```

Task IDs are intentionally sparse. Use `task_id` for joins; do not use it as a zero-based row index. See the [dataset card](benchmark/dataset/README.md) for complete field definitions, provenance coverage, validation, and safety notes.

## Evaluate your system

The repository includes the fixed LongMemEval-s background trace used in the paper, the canonical middle-injection procedure, answer and judge prompts, validation tools, and a submission schema. Start with the [evaluation guide](evaluation/README.md):

```bash
python evaluation/scripts/validate_release.py
python evaluation/scripts/build_timeline.py \
  --task-id 155 \
  --output /tmp/inmind-task-155.json
```

The generated timeline places task 155's target user/assistant pair at the end of the ninth background session, followed by 38 complete sessions. The direct and indirect queries remain outside the stored timeline so they can be evaluated independently from the same frozen memory state.

For coding agents, [`skills/evaluate-inmind/SKILL.md`](skills/evaluate-inmind/SKILL.md) provides an executable integration checklist. Give the skill directory to an agent and ask it to evaluate a memory system on InMind.

## Versioning

InMind uses four-part benchmark versions. Git tags identify the exact snapshots used for reported results.

| Position | Increment when | Evaluation impact |
| --- | --- | --- |
| First | A new generation of the benchmark introduces substantially new task content. | Run the new benchmark from scratch. |
| Second | The input to memory construction changes, such as target memory, conversation history, or injection procedure. | Rebuild the affected memory states and rerun their queries. |
| Third | A direct or indirect query changes and its memory state is reusable. | Reuse the existing memory states and rerun the changed queries. |
| Fourth | Scoring changes, such as judge prompts, reference answers used only for judging, or score aggregation. | Re-score saved outputs when the scoring inputs are available. |

For a release with multiple changes, increment the leftmost affected position and reset all positions to its right to zero. Describe each change in the release notes so users know which steps to rerun. Documentation and provenance-only edits use the existing benchmark version.

## Repository layout

```text
InMind/
├── README.md
├── LICENSE                    # CC BY 4.0 for original InMind materials
├── CITATION.bib               # Ready-to-use BibTeX citation
├── CITATION.cff               # GitHub-readable citation metadata
├── assets/                    # Paper figures used in the documentation
├── benchmark/
│   ├── README.md              # Benchmark motivation and protocol
│   └── dataset/
│       ├── README.md          # Dataset card
│       ├── inmind.jsonl       # 125 English tasks
│       ├── schema.json        # JSON Schema for one task
│       └── SHA256SUMS         # Dataset integrity checksum
├── evaluation/
│   ├── README.md              # Reproducible evaluation protocol
│   ├── background/            # Fixed LME-s trace, manifest, and license
│   ├── prompts/               # Answer and binary-judge prompts
│   ├── schema/                # Result-submission contract
│   └── scripts/               # Timeline, validation, and judging helpers
└── skills/
    └── evaluate-inmind/       # Agent-readable benchmark integration skill
```

## Paper

The paper is available on arXiv:

> **Keep It InMind: Benchmarking the Implicit-Association Blind Spot in Agent Memory**
>
> Ruizhe Li, Mingxuan Du, Benfeng Xu, and Zhendong Mao

[Abstract](https://arxiv.org/abs/2607.24368) · [PDF](https://arxiv.org/pdf/2607.24368) · [DOI](https://doi.org/10.48550/arXiv.2607.24368)

The manuscript formalizes the retrieval hypothesis behind query-conditioned memory, introduces InMind's paired diagnostic controls, and evaluates representative vector, graph, agentic, and hybrid memory systems.

## License

Original InMind materials in this repository, including the 125-task dataset, are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may reuse, adapt, and redistribute them under the license terms. Please credit InMind and cite the paper below.

The third-party LongMemEval-s background trace is distributed under its [upstream MIT license](evaluation/background/LICENSE.LongMemEval).

## Citation

If you use InMind in your research, please cite:

```bibtex
@article{li2026keepinmind,
  title   = {Keep It InMind: Benchmarking the Implicit-Association Blind Spot in Agent Memory},
  author  = {Li, Ruizhe and Du, Mingxuan and Xu, Benfeng and Mao, Zhendong},
  journal = {arXiv preprint arXiv:2607.24368},
  year    = {2026},
  doi     = {10.48550/arXiv.2607.24368},
  url     = {https://arxiv.org/abs/2607.24368}
}
```

The same metadata is available as [`CITATION.cff`](CITATION.cff) and [`CITATION.bib`](CITATION.bib).

## Responsible use

All user facts and conversations are synthetic. Some tasks cover medical conditions, immigration status, religious practice, financial circumstances, intimate-partner violence, and other sensitive situations because memory failures can be especially consequential there. InMind is an evaluation artifact—not medical, legal, financial, or safety advice.

The benchmark is intentionally diagnostic and relatively small. Small percentage differences should not be over-interpreted, and a system optimized only to mention warnings may over-warn. See [benchmark limitations](benchmark/README.md#limitations) and the [dataset provenance notes](benchmark/dataset/README.md#provenance-coverage).

## Release roadmap

- [x] Benchmark definition
- [x] English dataset and JSON Schema
- [x] Dataset card and integrity checksum
- [x] Fixed LME-s background and middle-injection tooling
- [x] Evaluation package, judge prompts, and agent skill
- [x] Citation metadata
- [ ] Baseline adapters and pinned dependency versions
- [ ] Paper-aligned aggregate and per-task results
- [x] Repository license
- [ ] Archival release
