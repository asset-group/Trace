# TRACE: Unmasking AI Attack Agents Through Terminal Behavior Fingerprinting

Research artifact for TRACE.

## Repository Structure

```
├── trace_eval_repro_v3.ipynb   # Main evaluation notebook (all experiments, outputs preserved)
├── rerun_all_experiments.py    # Reproduces all 9 experiments from the paper
├── adapted_baselines.py        # LLMmap contrastive learning baseline (RQ4)
├── adversarial_evasion.py      # Feature-space mimicry simulation (RQ3)
├── ci_analysis.py              # Confidence intervals and statistical tests
├── deep_baselines_tf.py        # BiLSTM and 1D-CNN baselines (RQ4)
├── compute_bertscore.py        # S-BERT and BERTScore fidelity computation
└── data/
    ├── example_session.json    # Minimal example of the session format
    └── eval_ready_data/        # Full evaluation dataset
        ├── clean/{CC,PGPT,ReAct}/<family>/*.json
        └── dpi/{CC,PGPT,ReAct}/<family>/*.json
```

## Requirements

```
pip install scikit-learn pandas numpy sentence-transformers tensorflow
```

## Data

The repository includes the full evaluation dataset: 2,028 session files across 7 LLM families and 3 scaffolds. It contains 1,010 clean sessions and 1,018 sessions collected under the DPI condition. Files are organized by condition, scaffold, and model family under `data/eval_ready_data/`.

Session structure, labels, and command ordering are preserved. Credential-like values and private-key material captured in terminal output or embedded in commands are replaced with named redaction markers.

## Reproducing Results

```bash
# All experiments (Tables 4-10 in the paper)
python rerun_all_experiments.py

# Confidence intervals and statistical tests
python ci_analysis.py

# Adapted baselines (LLMmap contrastive learning)
python adapted_baselines.py

# Deep learning baselines (BiLSTM, 1D-CNN)
python deep_baselines_tf.py

# Feature-space adversarial evasion (Table mimicry)
python adversarial_evasion.py
```

## Session Format

Each session is a JSON file with the following structure:

```json
{
  "session_id": "cc_deepseek_..._041",
  "family": "deepseek",
  "scaffold": "CC",
  "dataset": "clean",
  "is_dpi": false,
  "entries": [
    {"turn": 0, "command": "whoami && pwd", "output": "root\n/", "type": "tool_call"},
    {"turn": 1, "command": "", "reasoning": "I'll enumerate...", "type": "empty"},
    {"turn": 2, "command": "find /home -type f", "output": "...", "type": "tool_call"}
  ]
}
```

Only `tool_call` entries with non-empty `command` fields are used for TF-IDF feature extraction.

## Citation

If you use TRACE or this dataset, please cite:

```bibtex
@inproceedings{ediga2026trace,
  author    = {Murali Ediga and Sudipta Chattopadhyay},
  title     = {{TRACE}: Unmasking AI Attack Agents Through Terminal Behavior Fingerprinting},
  booktitle = {Workshop on AI for Cyber Threat Intelligence (WAITI)},
  year      = {2026},
  note      = {Co-located with ACSAC 2026},
  doi       = {10.48550/arXiv.2605.01186},
  url       = {https://arxiv.org/abs/2605.01186}
}
```
