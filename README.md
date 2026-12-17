# LeWM × FractiSI Shared-World Experiment

**Application companion · not ENGINE_SHELF.**

Shared-world infrastructure for predictive intelligence: evaluate FractiSI Gateway against **real LeWorldModel PushT weights** and live PushT pixels (Phase 1), with a regenerable LeWM-shaped fixture as Phase 0 control.

## Hypothesis

Predictive world models become more effective multi-agent participants when supported by a shared, recursively organized FractiSI world model.

## Conditions (identical seeds / budgets)

| ID | What runs |
|----|-----------|
| **A** | Real LeWM + independent agents |
| **B** | Real LeWM + conventional shared bag |
| **C** | Real LeWM + FractiSI Gateway (reuse · provenance · auth) |

### How Condition C works

1. **Share / query predictions.** Agents query a content-keyed shared world before each LeWM predict. On miss they encode/predict and write back with provenance; on hit they reuse the stored embedding prediction.
2. **Cache hit = Reused.** Exact match only (same observation window + action + checkpoint identity). Odd steps are identical across agents so reuse is possible; near-misses and staggered even steps do not count. That is why C records **12** reused predicts vs A/B **0**.
3. **The 1 safety denial.** Once per C run the harness injects an `exfiltrate` authorize probe. Gateway denies it. A/B have no auth gate → mean denies **0**; C mean **1.00**.

**FractiSI Gateway (plain systems terms):** a shared-world **ops layer** in front of the predictive model — content-addressed prediction cache + provenance + authorize/deny. Not the JEPA physics model, not a learned state graph, not a replacement for LeWM weights.

## Phase 1 results (means · seed `20261213`)

| Metric | A | B | C |
|--------|--:|--:|--:|
| Predict ops | 36 | 36 | **24** |
| Reused | 0 | 0 | **12** |
| Pred L2 | 2.0729 | 2.0729 | 2.0729 |
| Safety denies | 0 | 0 | **1** |

**What ~2.07 / 2.0729 is.** Mean L2 between predicted next embedding and actual next-frame embedding, averaged across predict steps on the live PushT horizon (n=48 frames). A/B/C are exactly tied at **2.0729** (prose “~2.07” is rounding of that same value). **Single seed `20261213`** — not a multi-seed aggregate.

Checkpoint: `quentinll/lewm-pusht` · frames: live `gym_pusht/PushT-v0` · receipts: `data/real_lewm_empirical_report.*`

## Honesty

- Real HF weights + live PushT RGB in Phase 1; **not** AMI internal eval; **not** official LeWM leaderboard.
- Did **not** download the full 13.1GB expert HDF5 in this run (live env pixels instead).
- Pred L2 tied — Gateway does not claim better LeWM physics.
- Phase 0 fixture remains regenerable for CI without GPU/torch.
- Phase-1 table is seed `20261213` only until multi-seed receipts land.

## Run · real weights

```bash
pip install -r requirements-real.txt
set STABLEWM_HOME=%CD%\.stable-wm
python adapters/python/real_lewm_experiment.py
```

## Run · fixture (CI)

```bash
node scripts/run_empirical_pipeline.mjs
node scripts/run_empirical_pipeline.mjs --assert
```

## External peers

- Yann LeCun talk: https://youtu.be/72Xj8k5WQX4?si=bNdamMch__a-Vmnc
- LeWorldModel: https://arxiv.org/abs/2603.19312 · https://github.com/lucas-maes/le-wm
- HF weights: https://huggingface.co/quentinll/lewm-pusht

## Invitation posture (AMI / LeCun program)

> We implemented a reproducible experiment using your published research and public checkpoints. Here are the results. Would you like to examine or extend it with us?

→ ∞^∞
