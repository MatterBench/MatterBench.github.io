# MatterBench Leaderboard

Public read-only static leaderboard for **MatterBench** — evaluating autonomous scientific agents on 120 container-verified materials science and chemistry research workflows spanning 11 material systems (`M1–M11`) and 8 research stages (`T1–T8`), including 51 multi-stage coupled investigations and 14 interactive host-mediated feedback-oracle and archived experimental-replay workflows under strict deterministic **Outcome-Only 0/1** verification.

## Resources

- **Paper PDF (Hugging Face)**: [MatterBench_Paper.pdf](https://huggingface.co/datasets/MatterBench/MatterBench/blob/main/MatterBench_Paper.pdf)
- **Hugging Face Repository**: [huggingface.co/datasets/MatterBench/MatterBench](https://huggingface.co/datasets/MatterBench/MatterBench)
- **Live Leaderboard**: [matterbench.github.io](https://matterbench.github.io/)
- **GitHub Organization**: [github.com/MatterBench](https://github.com/MatterBench)
- **arXiv**: Under review (coming soon)

## Features

- **Outcome-Only 0/1 Formal Scoring**: Pass rates, repeat coverage, and solve-time / domain-breadth / Pass@3 Pareto frontiers across evaluated agent systems.
- **Two-Dimensional Task Taxonomy (`M1–M11` × `T1–T8`)**: Filter overall rankings, capability heatmaps, and task cards by Material System (`M1–M11`) or Research Activity (`T1–T8`), paired with authentic `M1–M11` crystal and molecular specimen structures.
- **Community Task & Model Submissions**: Open guidelines for contributing active research problems and submitting models for controlled evaluation (`matterbench@outlook.com`).
- **Anti-Contamination**: This public leaderboard contains only scrubbed summary metrics, taxonomy metadata, and task abstracts. Full prompts, input datasets, reference solutions, and independent verifiers are maintained in the private benchmark repository.

## Contribute Tasks & Submit Models

Send submissions to `matterbench@outlook.com` with your affiliation, contact person, and contact details using:

- `[Task Submission] <Research Topic>` — problem scope, inputs/tools, deliverables, multi-stage dependencies, held-out verification split, and acceptance criteria for valid alternatives.
- `[Model Evaluation] <Model Name & Version>` — model name/version, access or deployment method, recommended client harness, inference configuration, and API or local deployment instructions.

## Organizing Teams

- **FIB Lab** — Future Intelligence Lab, Department of Electronic Engineering, Tsinghua University
- **AIMATRY** — AI Chemistry and Materials Research Institute, Department of Chemistry, Tsinghua University
- **Prof. Hongxia Hao Group** — Shanghai Artificial Intelligence Laboratory

In collaboration with contributing research groups across Tsinghua University, Shanghai Artificial Intelligence Laboratory, Peking University, and partner institutions.

## Citation

```bibtex
@article{zhao2026matterbench,
  title={MatterBench: Benchmarking AI Agents for Open-Ended Materials Science Research},
  author={Ruotong Zhao and Yaowen Hu and Hongshuai Wu and Guanyi Liu and Yunlong Wang and Ziyi Yang and Guiyu Deng and Tianyi Zhang and Lei Liu and Jiawei Li and Sanzhong Luo and Yi-Lin Niu and Liang Shen and Zheng Li and Xiang Chen and Qiang Zhang and Chong Liu and Chaozhi Xiong and Qingyi Hu and Xi Chen and Anchao Feng and Xiaowei Wang and Lei Liu and Qi Tang and Xiaofeng Sui and Jinying Yuan and Zhongyang Zhang and Huanping Zhou and Jing Wei and Chenxiao Zhou and Ze Xu and Xianxian Cai and Wanting Cao and Jiaxin Liu and Ke Wang and Yuqi Jiang and Hongxia Hao and Hao Lyu and Omar M. Yaghi and Yong Li and Fengli Xu},
  year={2026},
  note={Preprint, arXiv under review},
  url={https://matterbench.github.io/}
}
```

## Local Preview

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`.
