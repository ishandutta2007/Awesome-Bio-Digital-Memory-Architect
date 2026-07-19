# 10. System Design / Speculative Case Studies

Open-ended, extended-discussion scenarios synthesizing themes across the whole repo. As with the neural interface repo's equivalent section, there's no single correct answer — evaluate reasoning quality, intellectual honesty about uncertainty, and whether ethical/safety considerations are integrated throughout rather than bolted on.

---

### 10.1 🔴 You're asked to scope a 5-year research roadmap for a well-funded team entering this speculative field from scratch. What would the roadmap actually contain, given everything discussed throughout this repo?

**What a strong answer covers:**
- Should explicitly reject the framing of building toward "the full bio-digital memory vision" as a 5-year goal, given the scientific gaps discussed throughout categories 1, 3, and 5 — a credible roadmap needs to be honest about timescale.
- A defensible early roadmap likely centers on: (1) foundational neuroscience research narrowly targeting specific, well-defined open questions about engram structure/distribution (category 1), not attempting decoding at all yet; (2) separately, continued investment in the real, tractable molecular storage technology (category 2), which doesn't require any neuroscience breakthrough to advance; (3) the "version 1" achievable system discussed in category 6.16 — life-logging/interoperability tools augmented with validated physiological signals, explicitly not claiming memory-content capability.
- Should include dedicated, resourced tracks (not afterthoughts) for the safety/ethics/regulatory-science work discussed in categories 7 and 8, proceeding in parallel with technical work, not after it.
- A strong answer explicitly states what will NOT be attempted in this timeframe (any write capability, any claim of semantic content decoding) and why, referencing the risk analysis from category 7.

---

### 10.2 🟡 A well-funded startup claims to have a working prototype that can "digitize and store a specific childhood memory with 90% fidelity." You're asked to technically evaluate this claim. Walk through your evaluation process.

**What a strong answer covers:**
- Should immediately apply the skepticism framework from category 3.18 — asking what "fidelity" is actually measured against, given the ground-truth problem established throughout categories 1, 3, and 5.
- Should ask for the actual experimental methodology: was this tested against a known, controlled stimulus (closed-set, per category 1.14), or an actual pre-existing childhood memory with no independently verifiable ground truth?
- Should flag that "childhood memory" specifically is a red flag given systems consolidation (category 1.4) — old memories are the LEAST likely to have any accessible, stable hippocampal-dependent trace to target, making this an especially implausible specific claim.
- Should ask about peer review, independent replication, and whether the claim has been published with sufficient methodological detail for scrutiny, versus being a purely internal/commercial claim.
- A strong answer would conclude this claim, as stated, is very likely either significantly overstated, describing something much narrower than it sounds (e.g., decoding among a small known set of options), or not well-supported by rigorous evidence — and would say so clearly and specifically rather than hedging noncommittally.

---

### 10.3 🔴 Design the ethical review and oversight structure you would want in place before any human research participant is involved in even the earliest-stage, most narrowly-scoped research in this field (e.g., testing improved neural recording resolution using already-established BCI hardware, adjacent to but not directly attempting memory decoding).

**What a strong answer covers:**
- Should draw directly on existing human subjects research infrastructure (IRB, informed consent per category 8.7) as the mandatory baseline, not skip past it because the research seems "not yet" high-risk.
- Should propose supplementing standard IRB review with dedicated additional expertise given the field's novel risk profile: psychological/mental health expertise (category 7.9), and someone specifically tasked with evaluating whether informed consent is actually achievable given current scientific uncertainty (category 7.7).
- Should include the escalation/halt authority structure discussed in category 7.11, established before any research begins, not retrofitted later.
- Should specifically address the "least capability sufficient" principle (category 7.12) — confirming the proposed research is genuinely as narrowly scoped as it claims, and that scope creep is guarded against.
- A strong answer recognizes that even "adjacent, not directly memory-related" research in this space carries elevated informational/dual-use sensitivity (category 8.4) and should be reviewed with that in mind, not treated as routine BCI research.

---

### 10.4 🟡 A patient advocacy group for dementia patients and their families is excited about this field's potential and asks you to explain, honestly, what realistic near-term (10-year) benefit they might actually expect. How do you have that conversation?

**What a strong answer covers:**
- Should resist both dismissiveness (which would be unkind and unhelpful to a group facing a genuinely difficult condition) and overpromising (which would be actively harmful, given the identity/psychological stakes discussed in category 9 and 7).
- Should clearly distinguish real, achievable near-term technology (structured life-logging/memory-support tools, per category 6.13 and 6.16, and continued improvement of conventional dementia care and any real pharmacological/cognitive interventions) from the deeply speculative "read/write memory" technology this repo explores, being explicit that the latter is not a realistic 10-year expectation.
- Should communicate this with genuine warmth and respect for the group's real concerns (echoing the tone/communication principles around difficult topics), not with cold, purely technical hedging.
- A strong answer might mention that even the achievable near-term tools (life-logging, structured memory support) could provide real, meaningful value for this population without needing to invoke the more speculative technology at all — reframing the conversation toward genuinely deliverable help.

---

### 10.5 🔴 Two team members disagree: one believes the team should pursue read-only capability research now, arguing it's meaningfully more tractable and lower-risk than write capability (per category 6.2); the other argues that even read-only research risks normalizing the field and creating pressure/expectation for write capability to follow, and that the team shouldn't pursue either until governance frameworks (category 8) are much further developed. How would you think through this disagreement?

**What a strong answer covers:**
- Should take both positions seriously as genuinely reasonable, rather than obviously favoring one — this mirrors real debates in adjacent dual-use research fields (echoing the DURC discussion in category 8.4).
- The first position's strongest case: read-only research is more tractable, could deliver real (if narrow) scientific and clinical value, and delaying indefinitely for perfect governance may mean governance never catches up if no one does the underlying work that governance frameworks need to be informed by.
- The second position's strongest case: technology development often creates its own momentum and normalization pressure regardless of original intent (a well-documented dynamic in other dual-use technology fields), and this field's risks (per category 7) are severe and poorly characterized enough that "we'll figure out governance as we go" may be an unacceptable risk given the potential severity and irreversibility discussed in category 7.5.
- A strong answer might propose a middle path: extremely narrowly-scoped read-only research (per the "least capability sufficient" principle) conducted specifically and transparently in coordination with the emerging regulatory/neurorights policy community discussed in category 8.6, rather than either full pursuit or full halt — but should acknowledge this middle path also has real risks and doesn't fully resolve either team member's concern.
- Should reference the organizational safeguards against overconfidence discussed in category 7.13 as relevant to how this disagreement itself should be resolved (via genuine, structured debate and possibly external input, not just internal consensus).

---

### 10.6 🟡 You're asked to write the "Limitations" section of a hypothetical grant proposal or paper describing a narrowly-scoped research project in this field. What would a genuinely rigorous, non-self-serving limitations section include, and why does this matter more here than in typical research writing?

**What a strong answer covers:**
- Should include honest acknowledgment of the ground-truth/validation problem (categories 3.12, 5.2, 5.15) — being explicit about what the specific research can and cannot actually claim to validate.
- Should explicitly flag the gap between the narrow finding being reported and any broader "memory reading/writing" framing that might be tempting to invoke in a paper's introduction or discussion sections, actively guarding against exactly the kind of overstatement discussed in category 3.15 and 3.20.
- Should acknowledge dual-use and psychological/ethical risk considerations relevant even to a narrow finding (category 7), not just conventional technical limitations.
- A strong answer explains why this matters more here than in typical research: given the field's susceptibility to hype and the severity of potential harms from overstatement (misleading patients, informing poor policy decisions, contributing to premature or unsafe technology deployment), rigorous self-limitation in research communication is itself a genuine safety practice in this field, not just conventional scientific modesty.

---
