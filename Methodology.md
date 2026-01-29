# Methodology

**Research Standards and Verification Protocols**

---

## Overview

oddXian apologetics employs rigorous methodology to ensure intellectual honesty and epistemic responsibility. This page documents the standards applied to all research.

---

## Sanity Check Protocol

*Full document: [SANITY_CHECK_PROTOCOL.md](https://github.com/jdlongmire/oddxian-apologetics/blob/main/arguments-frameworks/SANITY_CHECK_PROTOCOL.md)*

### Purpose

Verify actual completion vs. claimed completion after each research track. Mitigate AI-assistant overconfidence and premature claims.

### Quick Checklist

Before claiming any work "complete":

1. **Build Verification** — Does the work actually compile/run?
2. **Proof Verification** — Are theorems real proofs or placeholders?
3. **Import Verification** — Is the work integrated into the project?
4. **Axiom Count Reality** — Did axiom count increase while claiming to "prove"?
5. **Deliverable Reality Check** — Documentation only, scaffolding, or actual proof?
6. **Professional Tone Verification** — Academic standard, not marketing
7. **Experimental Literature Cross-Check** — Do predictions match actual data?
8. **Simulation Reality Check** — Are simulations validated against known results?
9. **Peer Checkpoint** — Would an expert find this credible?

### Professional Tone Standards

**Red Flags:**
- ❌ Excessive enthusiasm (🎉 COMPLETE! AMAZING!)
- ❌ Premature celebration
- ❌ Marketing language ("revolutionary", "paradigm shift")
- ❌ Overconfident claims ("definitively proves")

**Acceptable Tone:**
- ✅ Technical and measured ("results suggest")
- ✅ Explicit about limitations ("pending verification")
- ✅ Professional restraint
- ✅ Academic standard (arxiv preprints, not press releases)

---

## Citation Standards

### Primary Source Priority

- Always attempt to locate and quote primary sources directly
- Do not settle for secondary characterization when primary is accessible
- If primary is inaccessible, document the attempt

### Citation Integrity

- Never cite secondary as primary
- Use "as cited in" format when accessing primary through secondary
- When quoting a reviewer's paraphrase, cite the reviewer

### Confidence Signaling

| Level | Meaning |
|-------|---------|
| HIGH | Verified primary source, direct quotation |
| MEDIUM | Secondary source with page numbers, appears reliable |
| LOW | Paraphrase without page numbers, tertiary source |
| UNCERTAIN | Cannot determine if claim originates with primary or secondary |

---

## Hermeneutical Method

### Scripture Interpreting Scripture (WCF 1.9)

> "The infallible rule of interpretation of Scripture is the Scripture itself"

- Clearer passages constrain less clear passages
- The whole canon is the context
- Systematic coherence is expected

### Good and Necessary Consequence (WCF 1.6)

> "The whole counsel of God... is either expressly set down in Scripture, or by good and necessary consequence may be deduced"

- Entailment must be necessary, not merely possible
- Derivation must not require premises external to Scripture

### Warranted Non-Assertion

When three conditions are met, a claim is warranted NOT to be asserted:
1. Text does not explicitly assert it
2. Asserting requires importing assumptions not supplied by text
3. Asserting would create tension with clearer teaching

---

## Lakatosian Evaluation

Research programmes are evaluated by Lakatos's criteria:

### Hard Core

- Protected assumptions that define the programme
- Not questioned when problems arise

### Protective Belt

- Adjustable auxiliary hypotheses
- Absorb conflicting data while preserving core

### Progressive vs. Degenerating

**Progressive:**
- Generates novel predictions subsequently confirmed
- Core commitments lead to expect findings before they occur

**Degenerating:**
- Only explains after the fact
- Relies on post-hoc protective adjustments

### Symmetrical Application

Both naturalism and Christian Designism have hard cores they protect. The question is not whether a programme protects its core — all do — but whether it does so progressively or degeneratively.

---

## Multi-LLM Consultation

For important arguments, multiple AI models are consulted:
- Claude
- GPT-4
- Gemini
- Grok

### Purpose

- Identify weaknesses
- Challenge assumptions
- Synthesize improvements
- Avoid single-model bias

### Documentation

Consultations are documented in `multi-llm-consultations/` folders with synthesis reports.

---

## Confidence Levels

Arguments are assigned confidence percentages:

| Range | Meaning |
|-------|---------|
| 95-100% | Performatively undeniable (denial is self-refuting) |
| 85-90% | Strong deductive argument with minimal controversial premises |
| 70-85% | Sound argument but depends on contested framework |
| 60-70% | Suggestive but not decisive; confirmatory role |
| <60% | Interesting but insufficient for warrant |

These represent epistemic warrant for rational belief — not absolute certainty.

---

## Circularity Checking

Mandatory for proofs, derivations, and arguments:

### Types

- **Logical:** Conclusion appears in premises
- **Definitional:** Term requires itself for definition
- **Computational:** Output feeds back as input
- **Parametric:** Derived value used in its own derivation
- **Validation:** Procedure presupposes result it claims to test

### Procedure

1. Trace dependency graph; confirm acyclic
2. Audit all definitions for self-reference
3. Document parameter sources explicitly
4. Trace data flow from inputs to outputs
5. When parameters are claimed as "derived," verify they were not fitted to outcome

---

## Further Reading

- [About oddXian](About)
- [Christian Designism](Christian-Designism)
- [Covenant and Communion](Covenant-and-Communion)
- [Glossary](Glossary)

---

*Source: [SANITY_CHECK_PROTOCOL.md](https://github.com/jdlongmire/oddxian-apologetics/blob/main/arguments-frameworks/SANITY_CHECK_PROTOCOL.md)*
