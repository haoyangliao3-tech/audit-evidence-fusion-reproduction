# Audit evidence fusion reproducibility package

Companion to *Provenance-Aware Fusion of Heterogeneous Audit Evidence for Traceable Decision-Making in Public Video Data Governance*.

Download and extract **audit_evidence_reproduction.zip**. From the extracted directory with Python 3.10 or later:

    python -m pip install -r requirements.txt
    python reproduce.py

The program writes results to the reproduced directory and checks them against frozen statistics. Pass --panel A, --panel B, or --panel extended to run one analysis.

- Panel A recomputes the 240-family selective prediction comparison, the 1,231-case common probability cohort, the 984-case matched budget, and the original 15-test Holm analysis with 2,000 paired stratified family bootstrap draws.
- Panel B recomputes the cross-contract decision and prediction summaries from frozen predictions. The archived adapter agreement audit is reported separately as a reference summary.
- The extension recomputes the distinct 42-test Holm analysis and includes fixed-threshold, matched-coverage, and AURC results.

The archive includes only the synthetic query identifiers, outcomes, frozen predictions, analysis code, and reference statistics required for these computations. Lineage DS is deterministic. Its result is carried across seed slots for pairing. This release reproduces statistics from frozen predictions. Training, rerunning model inference and adapter executions, and reassessing individual human judgments are outside its scope.
