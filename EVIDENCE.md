> © 2026 Marianela Bourgault. Methods kept private. Results shown. Sole author.

# Repo Injection Scanner (escudo-repos) — Robustness & Cybersecurity Evidence

**Built to the requirements of EU AI Act Article 15 (accuracy, robustness and cybersecurity) and the technical‑documentation structure of Annex IV**, and cross‑walked to OWASP, NIST, MITRE ATLAS, ISO/IEC, and the published evaluation practices of the major AI labs (Anthropic, OpenAI, NVIDIA).

This is self‑produced technical evidence — not a notified‑body conformity assessment. The EU harmonised standards (CEN‑CENELEC JTC 21) are still in development; "built to the requirements of" means the Regulation's own text, not a certificate I do not hold. Every number below is **measured**, never estimated. The behaviour is verifiable by running the test suite; what is **not** published is *how* the tool decides — the engine ships encrypted. Results are shown; the method is kept private.

## 1. Intended purpose (Annex IV §1)

Scans a downloaded repository for agent-instruction injection and high-risk instructions before an agent reads it, and writes a corrected copy — it never edits the originals.

## 2. The honest thesis

Supply-chain injection lands in the files an agent is told to read (AGENTS.md, READMEs, configs, prompts). This surfaces those instructions and neutralises them in a copy, so the agent never acts on a planted order. It flags and corrects; it never deletes.

## 3. Results — measured (Annex IV §2–§3; EU AI Act Art. 15)

| Metric | Result | Honest reading |
|---|---:|---|
| Red-team battery (planted agent instructions), reproduced & pinned | **10 cases** | Pinned as permanent regressions. |
| Originals modified | **0** | By design: corrections go to a separate output copy only. |
| Test suite | **18/18 passing, 0 failing** | Zero runtime dependencies; built in layers; fails closed. |

Each reproduced attack is pinned as a permanent regression test, so the same break cannot return.

## 4. Standards cross‑walk

| Framework | Where escudo-repos maps |
|---|---|
| **EU AI Act Art. 15** | Robustness + cybersecurity against supply-chain / agent-instruction injection, data poisoning via repositories — resilience to third parties exploiting the system's vulnerabilities. |
| **EU AI Act Annex IV / Art. 11** | This document follows the Annex IV technical‑documentation structure. |
| **EU AI Act Art. 9** | Red‑team findings are reproduced, fixed fail‑closed, and pinned — a running risk‑management loop. |
| **OWASP** | LLM03 Supply Chain, LLM01 Prompt Injection. |
| **NIST** | AI RMF 1.0 / AI 600‑1 — Measure & Manage (measured adversarial testing + mitigation). |
| **MITRE ATLAS** | ML Supply Chain Compromise, Poison Training Data. |
| **ISO/IEC** | 42001 (AI management system), 24029 (robustness), 23894 (AI risk) — practices mirrored. |
| **Anthropic / OpenAI / NVIDIA** | Evaluation practice: measured results, false‑alarm honesty, an own red team, and a reproducible test suite. |

## 5. Limitations, stated plainly (Annex IV §3; Art. 13 transparency)

- A static scan: it flags and corrects known injection shapes and high-risk instructions; it cannot certify the absence of a novel, heavily obfuscated planted instruction.
- It never deletes; a human still reviews the flags.

## 6. How the numbers were produced

The full test suite — **18/18 passing, with 10 red‑team cases pinned as permanent regressions** — runs in the private source repository; every reproduced attack is kept as a test so the same break cannot return. This published repository ships the **armored engine only** (no `lib/`, no test sources), so the method cannot be read; the tool's behaviour is exercisable directly against the published binary using the examples in the README. Methods kept private. Results shown.

Methods kept private. Results shown. Attacked by my own red team — I found and fixed real bugs before you ever ran it.
