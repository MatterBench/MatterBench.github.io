# MatterBench Leaderboard

Public read-only static leaderboard for **MatterBench** — evaluating autonomous scientific agents on 109 finalized research workflows spanning 11 material systems (`M1–M11`) and 8 research activities (`T1–T8`) under strict **Outcome-Only 0/1** verification.

## Features

- **Outcome-Only 0/1 Formal Scoring**: Pass rates, repeat coverage, and solve-time Pareto frontiers across evaluated agent systems.
- **Two-Dimensional Task Taxonomy (`M1–M11` × `T1–T8`)**: Filter overall rankings, capability heatmaps, and task cards by Material System (`M1–M11`) or Research Activity (`T1–T8`).
- **Anti-Contamination**: This public leaderboard contains only scrubbed summary metrics, taxonomy metadata, and task abstracts. Full prompts, input datasets, reference solutions, and independent verifiers are maintained in the private benchmark repository.

## Local Preview

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`.
