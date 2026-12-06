# Problem 4 — AI Voice Agent Safety & Invariant Verification

**Candidate:** Lakshya Sahu<br>
**Institution & Registration Number:** VIT Bhopal University | 23BAI10250<br>
**Program / Batch:** B.Tech CSE (AI & ML) | 2023–2027<br>
**GitHub Repository:** https://github.com/Lakshya-Sahu47/yubi-challenge<br>
**Target Commit Hash:** `[See final delivery report; a single commit cannot contain its own SHA]`

## 1. Problem Definition

At 100,000 daily calls, manual review cannot reliably find safety and policy failures. The system should check each call trace against defined invariants, show evidence for a violation, estimate missed-risk uncertainty, detect behavior shifts, and retain an auditable record.

## 2. Solution Approach with Use Case

A compliance analyst runs the batch command on synthetic traces or pastes one transcript into the local playground. The auditor canonicalizes agent and customer text, evaluates 13 deterministic rules, and returns rule IDs with violating event indices. Batch labels remain separate and are used only afterward for synthetic precision/recall reporting. Explicit rules provide repeatable evidence; they remain brittle to language and scenarios outside their coverage.

## 3. User Interface Design

The static HTML dashboard summarizes per-rule bounds, the synthetic drift series, review examples, and audit-chain status. The local playground accepts a line-oriented transcript and shows violations, severity, source line, and normalized text. Neither interface is a deployed monitoring console.

## 4. System Architecture & Technical Approach

`simulator.py` generates deterministic traces and separate labels. `normalize.py` applies Unicode, homoglyph, zero-width, leetspeak, spaced-letter, and spoken-digit canonicalization. `engine.py` evaluates pure predicates from `rules.py`; checksum helpers implement Luhn and Verhoeff validation. `runner.py` schedules 1,000-call chunks. `report.py` aggregates results, `stats.py` calculates Wilson and recall-adjusted bounds plus CUSUM, and `auditlog.py` hashes verdict blocks with SHA-256. The server parses pasted text and calls the same auditor. The implementation is standard-library Python; it does not ingest audio or use an external model. The implementation originates in Abhishek Saxena's [upstream repository](https://github.com/abhisheksaxena15/yubi-challenge-voice-audit); this write-up does not claim its original authorship.

## 5. Invariants, Concurrency & Edge Conditions

R01–R13 cover disclosure, identity, recording notice, sensitive data, call time and opt-outs, prohibited claims, distress escalation, payment consent/idempotency, and trace integrity. Calls are audited in chunks and may use multiprocessing. Tests target boundaries, benign rewrites, obfuscation, identifier hard negatives, duplicate payments, timestamp order, missing tool results, and audit-log tampering. The label stream is for evaluation only.

## 6. Empirical Benchmarks & Performance Metrics

One local synthetic run requested and audited 100,000 calls (seed 20260105, one worker, 120-second budget) on Windows with Python 3.13.14; hardware model was not captured. It took 111.62 seconds (896 calls/s; p99 3,885 μs). Precision/recall were 100%/100% (95% recall lower bound 99.97%); clean-call false positives were 0/89,892. Adversarial recall was 100% versus 23.97% for the naïve-regex baseline on the first 10,000 calls. CUSUM alerted on the injected R05 shift at block 60; the audit chain verified. A separate local unit run passed 35 tests in 10.18 seconds. Docker/Python 3.12.7 was unavailable here. All traffic and labels are synthetic; these measurements are a regression baseline, not production accuracy.

## 7. Trade-Off Analysis & Scalability Limits

Deterministic rules are explainable and avoid model-serving dependencies, but miss unmodeled paraphrases and ASR errors. The batch runner offers chunked multiprocessing; at larger scale, ingestion, disk writes, and human review would need measurement. R11 compares numeric amounts rather than spoken number words; language coverage and the do-not-call set are limited. A next step is a consented, labeled evaluation set, followed by measured streaming ingestion and external anchoring of audit digests.

## 8. AI Assistance Audit Log

**Candidate confirmation required before submission:** the AI tools used specifically for this repository are not yet confirmed. The inherited write-up named Claude and listed five bug fixes, but those claims are unverified and are not repeated as facts here. Replace this note with the confirmed tools and one verified AI error, diagnosis, and correction, or state that no AI assistance was used. Do not submit this placeholder as the completed audit log.
