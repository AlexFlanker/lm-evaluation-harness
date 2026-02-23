# Tractatus-Eval

### Paper / Project

Title: `Tractatus-Eval: A Benchmark for Spatial Embodied Logic in Large Language Models`

Project Page: https://github.com/AlexFlanker/tractatus-eval

Tractatus-Eval evaluates whether LLMs can reason about hard physical constraints —
walls, obstacles, and grid boundaries — that any embodied agent would trivially
learn through real-world interaction. Inspired by Wittgenstein's *Tractatus
Logico-Philosophicus*, this benchmark quantifies the gap between linguistic competence
and embodied spatial understanding.

Each sample presents a 5×5 grid navigation problem with 3 impassable obstacles.
The model must select the shortest valid path (computed via A* search) from 4
multiple-choice options. Distractors are physics-engine validated to guarantee
0% data contamination (no alternate valid paths are scored as wrong).

Dataset: https://huggingface.co/datasets/AlexFlanker26/tractatus-eval

### Citation

```bibtex
@misc{tractatus_eval_2026,
  title={Tractatus-Eval: A Benchmark for Spatial Embodied Logic in Large Language Models},
  author={Tianjie Sun},
  year={2026},
  url={https://github.com/AlexFlanker/tractatus-eval}
}
```

### Groups and Tasks

#### Groups

* Not part of a group yet.

#### Tasks

* `tractatus_eval`: Multiple-choice spatial navigation on a 5×5 grid (1,000 samples, 0-shot).

### Checklist

For adding novel benchmarks/datasets to the library:
* [x] Is the task an existing benchmark in the literature?
  * [x] Have you referenced the original paper that introduced the task?
  * [x] If yes, does the original paper provide a reference implementation? If so, have you checked against the reference implementation and documented how to run such a test?
    * Reference implementation: https://github.com/AlexFlanker/tractatus-eval

If other tasks on this dataset are already supported:
* [x] Is the "Main" variant of this task clearly denoted?
* [x] Have you provided a short sentence in a README on what each new variant adds / evaluates?
* [x] Have you noted which, if any, published evaluation setups are matched by this variant?
