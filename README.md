# Integer orders at polynomial contacts and moving support constraints

Atsuo Sadahiro · [Hexagon 2612.04688v1](https://hexagonmath.org/2612.04688v1) · Verification package v1.0.0

## Run the checks

If reading on GitHub, extract QSPACE-Unification-P2-v1.0.0.zip into an empty directory first. From the extracted directory, use a fresh Python 3.12 environment with assertions enabled.

    python -m pip install -r requirements.txt
    cd anc
    python replay.py --quick
    python replay.py --extended
    OPENBLAS_NUM_THREADS=1 python regenerate.py > regenerated.log
    diff regenerate.log regenerated.log

Quick mode selects six checks. Extended mode covers 28 checks including the six and compares three regenerated CSV files. The separate Section 22 calculation starts without saved coordinates. See anc/README.log for the guide. The tests establish internal consistency. They do not independently verify the proofs.

## Provenance

The package retains all 98 submitted files from the local R2 archive (SHA-256 ea7487da748e29d5ddb2d51114a1644a45fef28d56f0f457ca48eb19ad6aaf92). Six logs stored in anc/diagnostics.json are also expanded to their original paths. Historical RC2 labels and .txt names in diagnostic summaries predate submission packaging. The runner uses .log files. Run sha256sum -c SHA256SUMS at the extracted root to check the files.

The manuscript and most of the mathematics and verification code were generated with ChatGPT. The author reviewed the purpose and principal conclusions. Independent review is pending.

Atsuo Sadahiro (ORCID 0009-0007-0245-0426), 2026. CC BY 4.0. See LICENSE.
