# From Eckart–Young to LoRA

**Low-rank approximation and adaptation on BERT-Tiny**  
Raaj Patre and Rachana Adhikary  
Newton School of Technology (S-VYASA)

An accessible mathematics research paper connecting classical matrix approximation to low-rank adaptation (LoRA), with experiments on movie-review sentiment classification.

## Read the research

- **[Read or download the paper](research-paper.pdf)** — the complete manuscript, including the mathematical explanation, experiments, references and appendices.
- **[Read or download the one-page visual summary](visual-summary.pdf)** — a quick introduction to the idea and key results.
- **[View the summary as an image](visual-summary.png)** — convenient for sharing.
- **[Explore the interactive Colab companion](explore-the-paper.ipynb)** — explanations, a rank slider, parameter comparisons and the paper's saved results. Everything is embedded in this one notebook.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/raajpatre/From-Eckart-Young-to-LoRA/blob/main/explore-the-paper.ipynb)

Open the notebook in Colab using the button above. Use a standard CPU runtime and choose **Runtime → Run all**. No source ZIP, model download or training setup is needed. The included default graphs can also be browsed without running it.

## Main finding

Useful low-rank corrections exist in this setting, while the training recipe affects how well LoRA learns them. Matrix approximation quality and prediction accuracy measure different things. The evidence is exploratory: one small model and one task, with validation revisited during revisions.

The paper contains the full qualifications and study details. Author and title metadata are provided in [CITATION.cff](CITATION.cff).

<img src="visual-summary.png" alt="One-page visual summary showing the LoRA matrix update, final experimental comparisons and study limitations" width="760">
