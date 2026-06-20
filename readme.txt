================================================================================
ICCAD 2026 FloorSet Challenge -- Team 5 Final Project
A Multi-Flow Competitive Solver for Data-Driven SoC Floorplanning
================================================================================

Team 5:  楊孟儒 (R14943186),  黃柏霖 (R14K41043)
National Taiwan University -- EE5026 Physical Design for Nanometer ICs


--------------------------------------------------------------------------------
1. DIRECTORY STRUCTURE
--------------------------------------------------------------------------------
5_finalproject/
  report.pdf                       Final report (PDF).
  readme.txt                       This file.
  cost.py  utils.py  visualize.py  liteLoader.py  litetestLoader.py
  lite_dataset.py  lite_dataset_test.py  prime_dataset.py
                                   FloorSet data-loader / cost / visualization
                                   support modules. The evaluator adds this
                                   top-level directory to its import path, so
                                   these files MUST stay here (do not move them
                                   into iccad2026contest/).
  models/                          Pre-trained GNN soft-prior checkpoints.
    floorset_soft_prior_eval_base.pt   (loaded by default)
    floorset_soft_prior_h384_mp6.pt
    floorset_prior.pt
    floorset_prior_seed.pt
  iccad2026contest/
    my_optimizer.py                OUR SOLVER (entry point: class MyOptimizer.solve).
    iccad2026_evaluate.py          Official contest evaluator / data loader.
    optimizer_template.py          Contest-provided B*-Tree SA baseline (for comparison).
    requirements.txt               Python dependencies.
    README.md                      Original contest README (organizers').
    training_example.py            Example of the prior-training pipeline.

NOTE: my_optimizer.py looks for the GNN checkpoints in  ../models/  relative to
itself (i.e. 5_finalproject/models/). Keep the models/ folder where it is.


--------------------------------------------------------------------------------
2. ENVIRONMENT SETUP
--------------------------------------------------------------------------------
Requirements: Python 3.9+  (the solver runs on CPU; a GPU is optional and only
accelerates GNN inference).

  cd iccad2026contest
  pip install -r requirements.txt

Dependencies (from requirements.txt):
  torch>=2.0.0, numpy>=1.24.0, shapely>=2.0.0, matplotlib>=3.7.0,
  tqdm>=4.60.0, requests>=2.28.0


The 100-case validation dataset is downloaded automatically by the evaluator
from Hugging Face on first run, so an internet connection is required the first
time. (See iccad2026contest/README.md for dataset details.)


--------------------------------------------------------------------------------
3. HOW TO RUN / REPRODUCE RESULTS
--------------------------------------------------------------------------------
All commands are run from inside the  iccad2026contest/  directory.
IMPORTANT: invoke with "python3" (not "python") on most systems.

(a) Evaluate a SINGLE test case (test-id = block_count - 21; valid ids 0..99):

      cd iccad2026contest
      FLOORSET_RANDOM_SEED=42 python3 iccad2026_evaluate.py \
          --evaluate my_optimizer.py --test-id 99 --output result_t99.json

    This runs our solver on the case, scores it with the official cost
    function, and writes the per-case result to result_t99.json.

(b) Reproduce the FULL 100-case Total Score (seed 42):

      cd iccad2026contest
      for tid in $(seq 0 99); do
        FLOORSET_RANDOM_SEED=42 python3 iccad2026_evaluate.py \
            --evaluate my_optimizer.py --test-id $tid \
            --output result_t$tid.json
      done

    Each result JSON reports: block_count, is_feasible, hpwl_gap, area_gap,
    violations_relative, runtime_seconds, and cost. The Total Score is the
    exp((n-120)/12)-weighted average of the per-case costs (Eq. in the report).

We fix FLOORSET_RANDOM_SEED=42 for deterministic, reproducible runs.


--------------------------------------------------------------------------------
4. EXPECTED RESULTS (official 100-case validation suite, seed 42)
--------------------------------------------------------------------------------
  Method                          Total Score   Avg Cost   Feasibility   Runtime
  ------------------------------  -----------   --------   -----------   -------
  B*-Tree SA (contest template)      9.9988      9.7867      100/100      2.56 s
  B*-Tree + soft-repair              4.2392      3.8046      100/100      4.47 s
  Shelf-area greedy (baseline)       2.9942      2.9517      100/100      2.85 s
  Proposed (full portfolio)          1.7437      1.8867      100/100     11.15 s

  -> 100/100 hard-feasible; -41.8% vs shelf-area greedy, -82.6% vs B*-Tree.

Per-case runtime is hardware dependent; scores are deterministic given the seed.


--------------------------------------------------------------------------------
5. OPTIONAL CONFIGURATION (environment variables)
--------------------------------------------------------------------------------
  FLOORSET_RANDOM_SEED      random seed (default 404; use 42 to reproduce above).
  FLOORSET_SOFT_PRIOR_PATH  override the GNN checkpoint path (default: auto-detect
                            in ../models/). If no checkpoint is found, the solver
                            falls back to a classical heuristic prior and still
                            produces hard-feasible layouts.
  FLOORSET_FLOW_FILTER      comma-separated list of generator flows to enable
                            (default: the shipped 13-flow portfolio).

Hardware used in the report: Intel Core i9-13900K (CPU-only solve), 188 GB RAM;
an RTX 4090 was used only for offline GNN training/inference.
================================================================================
