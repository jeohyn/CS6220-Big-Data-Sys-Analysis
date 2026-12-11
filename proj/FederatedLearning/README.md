# Backdoor Attacks and Robust Learning Rate (RLR) Defense in Federated Learning on FEMNIST

A PyTorch notebook that simulates **federated learning** on the FEMNIST dataset, injects **backdoor (trigger) attacks** from a few malicious clients, and evaluates how well the **Robust Learning Rate (RLR)** defense mitigates them.

- Jupyter Notebook: `FederatedLearning.ipynb`
- Reference: Ozdayi et al., _Defending against Backdoors in Federated Learning with Robust Learning Rate_, AAAI 2021

## Overview

| Item              | Details                                                                                            |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| Dataset           | [`flwrlabs/femnist`](https://huggingface.co/datasets/flwrlabs/femnist) (62 classes, 3,597 writers) |
| Clients           | 10 (assigned by writer)                                                                            |
| Malicious clients | 2 (clients 0 and 1)                                                                                |
| Model             | 2-layer CNN (Conv 32 → Conv 64 → FC 128 → FC 62)                                                   |
| Aggregation       | FedAvg (sample-weighted average), RLR                                                              |
| Training          | 70 rounds, 3 local epochs, batch size 32, SGD, initial lr 0.04 (×0.985 per round)                  |
| Quick-run subsets | Up to 1,000 samples per client, 5,000 test samples                                                 |

### Data Partitioning

- Samples are grouped by `writer_id`, and whole writers are assigned to clients, producing a **Non-IID** setting.
- Each writer's data is split 80% train / 20% test (649,981 train / 164,296 test samples).
- An **IID** setting (randomly shuffled data) is also run for comparison.

### Attacks

- **Backdoor attack**: A trigger (the region `[26:28, 26:28]` set to 0) is stamped onto images and the label is changed to the target class. Malicious clients poison 20% (`POISON_RATE = 0.2`) of their non-target samples.
- **Label flipping attack**: Malicious clients relabel every class `A` sample as `h` during training.

### Metrics

- **Clean Accuracy**: accuracy on clean test data
- **ASR (Attack Success Rate)**: share of triggered, non-target-class test samples predicted as the target class

### RLR Defense

For each parameter, if the absolute sum of client update signs `|Σ sign(Δ)|` is at least the threshold θ, the server learning rate is `+server_lr`; otherwise it is `-server_lr`. This reverses update directions driven by a small number of malicious clients.

## Notebook Structure

1. Setup and FEMNIST loading
2. Non-IID client partitioning, Dataset/DataLoader construction
3. CNN model, local training (`local_train`), `fedavg`, `evaluate`
4. Backdoor implementation (`add_trigger`, `PoisonedDataset`, `BackdoorTestDataset`, `evaluate_asr`) and the RLR aggregation function
5. Target class **A** (Non-IID): baseline → backdoor attack → RLR defense → comparison
6. Result analysis: per-sample success/failure visualization, ASR by original label, target-confidence distribution
7. RLR threshold sweep (θ = 1–5)
8. Repeated experiments for target classes **A** (IID), **g** (Non-IID / IID), and **1** (Non-IID / IID), plus Non-IID vs IID comparison
9. Label flipping attack (Non-IID / IID)

## Key Results (Target Class A, Non-IID, 70 rounds)

| Method              | θ   | Clean Acc (%) | ASR (%) | Loss  |
| ------------------- | --- | ------------- | ------- | ----- |
| FedAvg (no defense) | -   | 79.68         | 94.02   | 0.726 |
| RLR                 | 1   | 79.04         | 90.84   | 0.733 |
| RLR                 | 2   | 79.02         | 88.72   | 0.731 |
| RLR                 | 3   | 76.78         | 0.40    | 0.809 |
| RLR                 | 4   | 76.58         | 0.06    | 0.812 |
| RLR                 | 5   | 71.76         | 0.00    | 1.144 |

- The attack-free FedAvg baseline reaches about 79.9% accuracy.
- Small thresholds (θ = 1–2) barely help, while θ ≥ 3 drives ASR to nearly 0%.
- Larger θ lowers clean accuracy, so there is a **trade-off between defense strength and accuracy**; θ = 3–4 looks like a good balance in this setup.
- RLR (θ = 4) blocked about 94% of the samples that were successfully attacked under plain FedAvg.
- For target classes **g** and **1**, the FedAvg model's ASR stayed near 0%, so attack success varied strongly with the chosen target class.

> Numbers come from the outputs saved in the notebook and may vary with seeds and hardware.

## How to Run

```bash
pip install torch torchvision datasets matplotlib pandas numpy openpyxl
jupyter notebook FederatedLearning.ipynb
```

- A CUDA GPU is used automatically if available (Google Colab is recommended).
- FEMNIST is downloaded from Hugging Face on first run.
- Run cells top to bottom; later experiments depend on earlier variables (`initial_state`, `poisoned_client_loaders`, etc.).
- The notebook repeats many 70-round experiments, so a full run takes a long time.

## Generated Files

| File                                      | Description                           |
| ----------------------------------------- | ------------------------------------- |
| `femnist_fedavg_baseline.pth`             | FedAvg baseline model                 |
| `femnist_backdoor_model.pth`              | Model after backdoor attack           |
| `attack_checkpoints.pth`                  | Per-round global model snapshots      |
| `femnist_rlr_model.pth`                   | Model trained with RLR                |
| `fedavg_baseline_results.xlsx` and others | Per-round results and analysis tables |

## Notes

- This project is intended for studying and reproducing security vulnerabilities and defenses in federated learning.
- The test data comes from splitting the Hugging Face `train` split by writer.
