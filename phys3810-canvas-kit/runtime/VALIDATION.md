# Canvas kit validation evidence

This kit matches the teaching route for recording and Canvas delivery; it is not a public release.
Source commit: `f5ec2e4649de34ed567f7694c497dfc874e14584`.

## Recorded source execution

The caller supplied these measured results; the export builder does not execute notebooks.
CPython: 3.12.15. Platform: Linux-7.0.0-43-generic-x86_64-with-glibc2.43.
Environment: **reused**. Reused pinned Ubuntu 26.04.1 x86_64 application environment with existing CPython 3.12.15; numerical and notebook source unchanged. Separate reused lint environment.

Passed source inventory: **228 tests, 13 notebooks, 85 nonempty code cells, 32 PNGs**.
The 5 demonstrated notebooks are QRNG, Bell, QFT, QPE, and HHL.
All 13 notebooks remain in the kit, including 3 earlier guided notebooks as support material.
Grover and the compiled N=15 Shor example remain optional exploration.
Setup targets 15–20 minutes; total video duration is flexible. Delivery is through Canvas.
All canonical algorithms retain their documented bounds.

Commands run:

```text
python scripts/validate_classroom.py --profile all
python -m ruff check src scripts tests teaching/phys3810-fa2026/notebooks notebooks/00_local_statevector_smoke.ipynb notebooks/01_local_aer_smoke.ipynb
bash scripts/smoke_local.sh artifacts/student-support-v03-2026-11-16/smoke
pre-commit run --all-files
```

Results:

- all_profile_validator: passed.
- document_verification: passed: five PDF pages rendered/visually inspected/OCR checked; delivered bytes, commands, metadata and links verified.
- local_smoke: passed.
- pre_commit: passed after correcting stale version assertion and scoped exact-document lint accommodations.
- preservation: all notebook files, numerical source, pins, strict validator and mathematical plans unchanged.
- ruff: passed.

Installed versions:

- ipykernel: 7.4.0.
- jupyterlab: 4.6.5.
- matplotlib: 3.11.2.
- nbclient: 0.11.0.
- nbconvert: 7.17.2.
- nbformat: 5.10.4.
- numpy: 2.5.4.
- pip: 26.2.2.
- qiskit: 2.6.1.
- qiskit-aer: 0.18.2.

## Exact archive verification

The builder checks paths, links, clean notebook sources, and committed bytes.
The final extracted ZIP must additionally pass `python scripts/validate_classroom.py --profile all`
from `runtime/`, with imports confined to that extraction and payload hashes unchanged.
That post-export execution receipt is recorded outside this sealed ZIP; this file does not
claim the builder performed it. The manifest omits itself and the containing ZIP.

## Limits

- Source application environment reused; exact extraction has separate evidence.
- Ubuntu/Linux with existing64-bit CPython3.12; not a new-machine Python installation.
- No new native Windows/macOS, other editor, GPU, IBM Runtime or quantum-hardware validation.
- Prior guided recording test is completed operator-reported evidence; no repeat pilot or private-video inspection.
- Remote merged-head CI and reviewer Debian kernel failures remain separately attributed.
- No public release, new PR, email, Canvas upload or student delivery is performed by this export.
- Post-export execution and payload-immutability receipts are recorded outside this sealed archive.

Installation requires internet. Default lessons run locally without credentials.
Human pacing, unavailable native platforms/editor UI, GPU, Runtime, and hardware are not
established by headless local validation. Worked examples are intentionally complete.
