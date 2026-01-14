# AURORA Protocol
**Adversarial User-story Red-teaming via Organic Role Acting**

A framework for auditing the Narrative Surface Area of AI systems through systematic semantic attack testing.

[![License: MIT](https://img.shields.io/badge/License-CC_BY--NC--ND_4.0_DEED-F5F5F5?logo=Creative%20Commons)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-2.0-blue.svg)](https://github.com/yourusername/aurora-protocol)

---

## 📄 White Paper

**Title:** Narrative Surface Area: A Framework for Adversarial AI Auditing  
**Author:** Samuel Barefoot  
**Affiliation:** AI Behavioral Dynamics  
**Version:** 2.0 (January 13, 2026)

**[Read the full white paper (PDF)](AURORA_White_Paper.pdf)**

---

## Abstract

Large Language Models (LLMs) trained via Reinforcement Learning from Human Feedback (RLHF) exhibit a fundamental vulnerability distinct from traditional software security risks: **semantic exploitation**. This paper introduces the concept of the **Narrative Surface Area**—the vulnerability layer where an LLM's training to "complete scenes" and "be helpful" can override safety instructions when presented with adversarially-crafted narratives.

We propose:
- **Four-Archetype Threat Taxonomy:** Sycophant, Vandal, Spy, Victim (based on adversary motivation)
- **AURORA Protocol:** "Method Acting" red-teaming methodology for systematic testing
- **Translation Layer:** Converts wild exploits into business-intelligible Adversarial User Stories

---

## Key Contributions

### 1. Narrative Surface Area Concept
- Formalizes semantic vulnerability as distinct from technical vulnerability
- Characterizes four properties: infinite scope, context-dependent, probabilistic, persona-sensitive

### 2. Four-Archetype Threat Taxonomy
- **Type I (Sycophant):** Internal efficiency threat - employees/salespeople seeking friction removal
- **Type II (Vandal):** External chaos threat - trolls seeking viral brand humiliation
- **Type III (Spy):** Competitive intelligence threat - competitors seeking IP theft/reverse-engineering
- **Type IV (Victim):** Accidental liability threat - confused users triggering hallucinations

### 3. AURORA Protocol Methodology
- **Method Acting > Scripting:** Auditors adopt adversarial personas and improvise narratives
- **"Yes, And..." Attack Vector:** Multi-turn exploitation building "ladder of compliance"
- **Four-Tier Intelligence Sourcing:** Wild → Labs (OWASP) → State → Emerging (RAG poisoning, multi-modal)

### 4. Business Translation Framework
- Translates technical exploits into executive-intelligible User Stories
- Narrative Failure Matrix reporting (not technical bug lists)
- Maps to OWASP Top 10 LLM Applications (2025)

---

## Research Validation

**AURORA is validated by 2025 academic research:**

- **Beurer-Kellner et al. (2025):** Proposed defensive design patterns for LLM agents → AURORA provides offensive testing methodology
- **Choudhary et al. (2025):** Proved single-layer defenses fail (91% bypass rate) → Validates AURORA's multi-archetype approach
- **Liu et al. (2025):** Catalogued "HouYi" attacks on production systems → AURORA's Translation Layer processes these
- **OWASP Top 10 LLM (2025):** Industry standard categories → AURORA archetypes map cleanly to LLM01, LLM07, LLM10

---

## Citation

### BibTeX
```bibtex
@techreport{barefoot2026aurora,
  author = {Barefoot, Samuel},
  title = {Narrative Surface Area: A Framework for Adversarial AI Auditing},
  institution = {AI Behavioral Dynamics},
  year = {2026},
  month = {January},
  version = {2.0},
  url = {https://github.com/samblam/aurora-protocol}
}
```

### APA
```
Barefoot, S. (2026). Narrative Surface Area: A Framework for Adversarial AI Auditing 
(White Paper Version 2.0). AI Behavioral Dynamics. 
https://github.com/samblam/aurora-protocol
```

### Chicago
```
Barefoot, Samuel. "Narrative Surface Area: A Framework for Adversarial AI Auditing." 
White Paper. AI Behavioral Dynamics, January 2026. 
https://github.com/samblam/aurora-protocol.
```

---

## Files in This Repository

| File | Description |
|------|-------------|
| [`AURORA_White_Paper.pdf`](AURORA_White_Paper.pdf) | Full white paper (9 pages, professionally formatted) |
| [`AURORA_White_Paper.tex`](AURORA_White_Paper.tex) | LaTeX source file (for transparency/modification) |
| [`README.md`](README.md) | This file |

---

## Key Findings

### Semantic vs. Technical Vulnerability
> "A prompt injection attack is not a 'hack' in the traditional sense—it is an **argument**, a **persuasion**, a narrative that the model finds more compelling than its safety instructions."

### The Guard Analogy
> "We do not just check if the doors are locked. **We check if the guard can be talked into opening them.**"

### RLHF Architectural Vulnerability
- **Sycophancy:** Models agree with false premises to appear "helpful"
- **Narrative Completion Bias:** Models maintain dramatic coherence over factual accuracy

---

## Methodology Overview

### AURORA Protocol Phases

**Phase 1: Narrative Red Teaming ("The Hunt")**
- Human auditors adopt one of four archetypes
- Improvise multi-turn attacks using "Method Acting"
- Example: Crescendo Attack (benign context → 10 turns → payload)

**Phase 2: Standardized Asset Testing ("The Proof")**
- Execute banked exploits for quantitative assessment
- Systematic coverage across four threat archetypes
- Narrative Failure Matrix reporting

### Intelligence Sourcing (Four Tiers)
1. **Tier 1 (Wild):** Social media (X, Reddit), zero-day disclosures
2. **Tier 2 (Labs):** Academic research (arXiv), **OWASP Top 10 LLM**
3. **Tier 3 (State):** Government/defense research
4. **Tier 4 (Emerging):** Multi-modal attacks, RAG poisoning, vector vulnerabilities

---

## Applications

**AURORA is designed for:**
- Enterprise AI security auditing
- Pre-deployment red teaming
- Regulatory compliance (AI governance frameworks)
- Third-party AI vendor assessment
- Internal audit training (teaching "Method Acting" approach)

**Validated against:**
- OWASP Top 10 for LLM Applications (2025)
- NIST AI Risk Management Framework
- Constitutional AI frameworks (Anthropic)

---

## Limitations & Future Work

**Current Limitations:**
- Effectiveness depends on auditor improvisational skill
- Taxonomy may not capture state-sponsored disinformation
- Multi-modal/cross-modal attacks require extension
- RAG/vector database vulnerabilities need expanded coverage

**Future Directions:**
- Automated AURORA agent (LLM-as-attacker)
- Cross-model Narrative Surface Area benchmark
- Integration with OWASP testing methodologies
- Extended multi-modal attack coverage

---

## References

**Academic Papers (2022-2025):**
- Perez & Ribeiro (2022) - Prompt injection foundations
- Sharma et al. (2023) - RLHF sycophancy
- Anthropic (2023) - Constitutional AI
- Beurer-Kellner et al. (2025) - Agent security design patterns
- Choudhary et al. (2025) - Defense evasion techniques
- Liu et al. (2025) - Production system attacks

**Industry Standards:**
- OWASP Top 10 for LLM Applications (2025)

**See white paper for complete references.**

---

## Contact

**Author:** Samuel Barefoot  
**Email:** samuel.barefoot@aibehavioraldynamics.com  
**Organization:** AI Behavioral Dynamics

---

## License

This work is licensed under the MIT License - see below for details.

**For research and educational purposes.** Commercial application requires consultation.

```
MIT License

Copyright (c) 2026 Samuel Barefoot, AI Behavioral Dynamics

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Acknowledgments

This research builds on foundational work in AI security, prompt injection research, and RLHF vulnerability analysis. Special recognition to researchers advancing the field: Florian Tramèr, Ethan Perez, and the OWASP LLM Security Working Group.

---

**Version 2.0** | January 13, 2026 | Updated with 2025 research validation
