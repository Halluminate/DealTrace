# DealTrace

DealTrace is a benchmark for agentic financial reasoning. An agent analyzes a real private-equity or M&A deal package, made up of a confidential information memorandum or management presentation, the deal team's Excel model and supporting disclosures, in five stages: extract the facts that matter, reconcile the narrative against the model, rebuild a masked forecast, assess market context, and recommend. Every clause of the recommendation cites the stage that produced it, and knockout and repair interventions measure which stages the recommendation depends on.

Across six frontier models, three scaffolding conditions and a panel of four model judges, forecasting is the decisive stage: it is the strongest correlate of judged quality, the costliest stage to remove, and the only repair that improves every model.

- Paper: [DealTrace: Localizing and Intervening on Failures in Agentic Financial Reasoning](https://aclanthology.org/2026.finnlp-1.52/), FinNLP 2026
- Blog post: [halluminate.ai/blog/dealtrace](https://www.halluminate.ai/blog/dealtrace)

## This repository

[`models/`](models/) holds three mock deal packages that show the kind of input DealTrace works with: a financial model in Excel and the documents an analyst would receive with it. They are invented, are not part of the paper's dataset and produced none of its results; see [`models/README.md`](models/README.md). The paper's deal packages are confidential and are not distributed.

## Citation

```bibtex
@inproceedings{hyk-2026-dealtrace,
    title = "{D}eal{T}race: Localizing and Intervening on Failures in Agentic Financial Reasoning",
    author = "Hyk, Alina",
    booktitle = "Proceedings of the 11th Workshop on Financial Technology and Natural Language Processing",
    month = oct,
    year = "2026",
    address = "Budapest, Hungary",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.finnlp-1.52/",
    doi = "10.18653/2026.finnlp-1.52",
    pages = "611--631"
}
```
