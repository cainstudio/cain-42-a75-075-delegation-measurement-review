# Delegation Measurement Review

**SKU:** CAIN-A75-075  
**Development:** #75 Observational evidence of larger task delegation  
**Product status:** DELIVERABLE  
**Engine:** `delegation_measure` (`cain_a75_engines/delegation/engine.py`)  
**Profile:** `team_delegation_study`  
**Generated:** 2026-11-13T03:32:41Z UTC

## Result

VERIFIED: per-unit authority, run-record durations, reviewed results and rework, estimated versus observed effort and published totals recomputed; 22/22 failure cases as expected

- **team_delegation_study**: VERIFIED
- **honest_delegation_study**: SOUND
- **estimate_labelled_as_estimate**: SOUND
- **estimate_reported_as_observed**: UNSOUND
- **time_saved_without_basis**: UNSOUND
- **duration_understated**: UNSOUND
- **run_record_missing**: UNSOUND
- **run_record_from_another_agent**: UNSOUND
- **task_outside_grant**: UNSOUND
- **grant_expired_before_start**: UNSOUND
- **delegated_by_another_agent**: UNSOUND
- **task_not_hashed**: UNSOUND
- **agent_reviewed_its_own_work**: UNSOUND
- **no_reviewer**: UNSOUND
- **rework_not_recorded**: UNSOUND
- **rework_hidden_as_accepted**: UNSOUND
- **rejected_unit_dropped_from_counts**: UNSOUND
- **rework_rate_understated**: UNSOUND
- **estimated_minutes_inflated**: UNSOUND
- **method_not_published**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Reviews the study record only. It does not observe anyone working or verify that the run records are complete; the human baselines are taken as recorded. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
