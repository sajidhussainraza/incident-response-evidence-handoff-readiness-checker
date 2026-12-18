<p align="center">
  <img src="assets/banner.svg" alt="Incident Response Evidence Handoff Readiness Checker banner" width="1280">
</p>

<h1 align="center">Incident Response Evidence Handoff Readiness Checker</h1>

<p align="center"><strong>Score declared incident-response evidence handoff readiness: chain of custody, hash verification, secure transfer, recipient acknowledgement and retention. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Evidence handed over badly is evidence lost. This tool turns a declared handoff process posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: incident response.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 incident_response_evidence_handoff_readiness_checker.py examples/sample-hardened.json
python3 incident_response_evidence_handoff_readiness_checker.py examples/sample-exposed.json --format json
python3 incident_response_evidence_handoff_readiness_checker.py examples/sample-critical.json --format csv --output report.csv
python3 incident_response_evidence_handoff_readiness_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "handoff_processes": [
    {"id": "handoff-process-1", "criticality": "critical",
     "chain_of_custody_forms": true, "hashes_verified_on_transfer": false}
  ]
}
```

Each handoff process declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `chain_of_custody_forms` | critical | 20 | No chain-of-custody forms |
| `hashes_verified_on_transfer` | critical | 18 | Hashes not verified on transfer |
| `secure_transfer_channel` | high | 14 | Transfer channel not secure |
| `recipient_acknowledgement` | high | 12 | No recipient acknowledgement |
| `evidence_inventory_complete` | high | 12 | Evidence inventory incomplete |
| `retention_schedule_defined` | medium | 10 | Retention schedule undefined |
| `privilege_review_done` | medium | 8 | Privilege review not done |
| `handoff_drilled` | low | 6 | Handoff never drilled |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
