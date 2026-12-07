# Under the Microscope: Testing Multi-Token Attention in Clinical Question Answering

**Published at IJCAI 2025** · [Paper](LINK-TO-PAPER)

**Authors:** Saanidhya Vats, Asheesh Nellutla, Siva Sai Gopaal Praturi, Dr. Divya Chaudhary

**My contribution:** model training and evaluation, including the fine-tuning runs for both experimental configurations and the BERTScore evaluation.

Does a more complex, span-aware attention mechanism actually help a language model answer medical questions? This project benchmarks Multi-Token Attention (MTA) against standard transformer attention on clinical question answering and finds that, in this setting, it doesn't.

## Background

Medical language is full of multi-word concepts, such as "chronic obstructive pulmonary disease" or "coronary artery bypass graft," whose meaning comes from the whole phrase rather than individual tokens. Standard self-attention scores each query-key pair on its own, so it has no built-in way to treat a span as a unit.

[Multi-Token Attention](https://arxiv.org/abs/2504.00927) (Golovneva et al., 2025) addresses this with three additions to standard attention:

- **Key-query convolution:** mixes attention scores across neighboring queries and keys, so a score reflects local context
- **Head-mixing convolution:** shares information across attention heads
- **Group normalization with depth scaling:** keeps training stable in deeper stacks

MTA has shown strong results on long-context retrieval benchmarks. This project tests whether that advantage carries over to medical QA.

## Data

- **Dataset:** MedQuAD, 47,457 expert-verified medical question-answer pairs from 12 trusted sources such as MedlinePlus and the National Cancer Institute (Ben Abacha & Demner-Fushman, 2019)
- **Subset:** 2,000 question-answer pairs, due to compute limits
- **Split:** 80% train, 20% test

## Setup

- **Base model:** Qwen1.5-1.8B (Hugging Face)
- **Metric:** BERTScore F1, which credits answers that are semantically correct even when the wording differs from the reference

The experiment ran in two configurations, each comparing standard transformer layers against MTA layers added on top of the base model.

| | Case 1: Trainable base | Case 2: Frozen base |
|---|---|---|
| Base model weights | Trainable | Frozen |
| Layers added | 1 standard or 1 MTA | 4 standard or 4 MTA |
| Epochs | 20 | 20 |
| Batch size | 3 | 2 (4-step gradient accumulation) |
| Learning rate | 2e-5 | 5e-4, cosine schedule |
| MTA kernels | — | Key-query (6, 11), head-mixing 2 |

## Results

| Configuration | Standard Transformer | MTA | Gap |
|---|---|---|---|
| Trainable base (1 added layer) | **0.9031** | 0.9015 | 0.0016 |
| Frozen base (4 added layers) | **0.8520** | 0.7746 | 0.0774 |

- Standard attention outperformed MTA in both configurations.
- With a trainable base, the two were nearly identical.
- With a frozen base, standard attention led by 7.7 BERTScore F1 points (on a 0–100 scale).

## Interpretation

A likely explanation is that MTA's span-level operations conflict with the token-level representations the base model learned during pretraining. When the base model is frozen, it can't adapt to the new attention pattern, and the gap widens. The takeaway is less about MTA itself and more about method: an architecture with a strong theoretical motivation still has to be tested on the target domain before it's adopted.

## Limitations

- Results come from a 2,000-pair subset, with 400 test examples.
- Each configuration was run once, so the small Case 1 gap may not be meaningful.
- BERTScore measures semantic similarity to a reference answer, not clinical correctness.
- The explanation above is a hypothesis; the experiments didn't isolate the cause.

## Code

The implementation is not included in this repository yet.

## Citation

```
CITATION FROM IJCAI 2025 PROCEEDINGS
```
