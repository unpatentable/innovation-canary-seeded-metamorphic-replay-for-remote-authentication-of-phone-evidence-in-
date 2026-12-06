# Canary-Seeded Metamorphic Replay for Remote Authentication of Phone Evidence in Disputes

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Dispute Resolution Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=dispute-resolution-systems)

---

### Why We Invented This Technology
Ordinary disputes (custody, protection orders, tenancy, wage and consumer claims) now turn on phone screenshots, chat exports, photos and voice notes, which anyone can fabricate in minutes with consumer AI tools and which a liar can equally dismiss as 'deepfaked'. Those who suffer are mostly self-represented people (plausibly tens of millions of cases a year worldwide; I found no hard prevalence data): abuse victims, tenants and workers whose genuine evidence is doubted, and people facing fabricated evidence, with outcomes as severe as lost custody, eviction or a denied protection order. One 2026 legal-publisher estimate puts a forensic engagement on contested digital evidence at roughly $3,000-$10,000, which most of these litigants cannot pay, so if nothing changes cheap doubt erodes the fact-finding that every other dispute system relies on. It is newly addressable because phone secure enclaves, hardware attestation, content-provenance signing and on-device forensics have matured enough to make low-cost verification at the point of capture or submission feasible, while generative AI has made the problem urgent.

### The Innovation
## Abstract
Metamorphic Replay authenticates phone evidence by stimulating it instead of inspecting it. On the owner's own unmodified phone, an attested capture app records the evidence inside its native app. A verifier issues unpredictable perturbations (time format, time zone, text size, appearance, search, contact alias) and injects a fresh canary message through the real messaging network. A server then checks machine-verifiable relations between frames before and after each perturbation. Edited screenshots, fake-chat generators, pre-rendered video and renamed burner contacts cannot satisfy these relations. An honest owner can, in roughly fifteen minutes (estimate) at near-zero cost. A mirror rule requires anyone alleging fabrication to replay their own copy first, which prices baseless deepfake claims.

## Background & Prior Work
Authentication today follows three routes, each with a gap.

- **Forensic extraction** (Cellebrite- or Magnet-class tools, expert declarations) is credible but costs thousands of dollars and needs the handset.
- **Capture-time provenance** (C2PA, ProofMode, eyeWitness to Atrocities) only protects content recorded with foresight.
- **Certified screen recording** is the closest product. By its own vendor description, [TrueScreen](https://truescreen.io/use-cases/certified-whatsapp-chat/) keeps recording while the user opens the target app, then seals video, SHA-256 hash, qualified timestamp and system log. This proves when a screen was recorded, not that the screen was produced by the genuine client on the real account.

Academic work on online reporting ([arXiv 2506.07041](https://arxiv.org/pdf/2506.07041)) describes a mid-recording interface refresh and scripted scroll and profile views. It names identity verification as an open gap.

Metamorphic Replay differs in three ways: verifier-randomized multi-perturbation probing with automatically checked relations, a canary injected through the live network, and a mirrored-challenge escrow.

## Competitive Landscape & Strategic Edge
E-discovery vendors target law firms with remote mobile collection and per-device pricing. Certified-capture apps sell timestamped recordings. Deepfake detectors classify pixels and lose ground to each new generator. Courts fall back on "show me on your phone."

All share one blind spot: they treat evidence as a static object to be sealed or classified. Malware analysts abandoned static inspection long ago for dynamic analysis, where a sample is detonated under varied conditions and judged by behaviour. Applied here, the phone's app sandbox stops being an obstacle (a third-party app cannot read WhatsApp's database) and becomes a guarantee (the capture app cannot alter what WhatsApp draws). The edge is a free, open, ten-to-fifteen-minute procedure (estimate) that needs no expert and no device surrender.

## Core Concept
**Principle.** A genuine message thread is the live output of a specific program, bound to a network account and reading a structured store. A forgery is usually a static image, a clone app or a mislabelled thread. The two cannot be told apart in one frame, but they respond differently to perturbation. Metamorphic testing (Chen et al., 1998) verifies software without a ground-truth oracle by checking relations between outputs under transformed inputs. Here the relations are checked on evidence in situ. The resulting certificate asserts a bounded, testable claim: within the interval [T1, T2], the genuine client P, logged into account A on an attested device, displayed thread X with counterpart identifier B, and the display obeyed relation set R.

**Trust chain and session.**
1. The capture app proves integrity with Apple App Attest or Google Play Integrity (strong-integrity verdict). It then generates a P-256 session key in the Secure Enclave or StrongBox, bound to the attestation.
2. System-wide capture uses a ReplayKit broadcast extension (iOS) or MediaProjection in full-screen mode (Android). Frames are hardware-encoded to H.264 in 2-second segments.
3. Segments are hash-chained, H_i = SHA-256(H_{i−1} ‖ seg_i ‖ t_i). Each H_i is signed and streamed, and the server rejects sessions whose digest arrival lags by more than 10 seconds. Empty segments are sent as heartbeats when the screen is static.
4. Freshness is bracketed. The session identifier incorporates the latest public randomness-beacon round (drand or the NIST beacon), giving not-before T1. The final chain head receives an RFC 3161 timestamp, giving not-after T2.
5. Probes are auditable. Before starting, the server publishes SHA-256(K). Probe i is c_i = HMAC-SHA256(K, round ‖ sid ‖ i ‖ H_{i−1}), issued only after the frames for probe i−1 arrive. K is revealed afterwards, so any party can confirm the challenges were neither predictable to the user nor cherry-picked by the operator.

**Probe catalogue.** Each c_i selects one probe and its parameters. The user performs it by following on-screen prompts, with a 90-second deadline. The server verifies with OCR and layout analysis (Apple Vision, ML Kit or Tesseract).

- **P1 Scroll.** Random distances away and back. Content must translate rigidly and be identical on return.
- **P2 Time format.** Toggle 12/24-hour. Every visible timestamp changes format with the same instant preserved.
- **P3 Time zone (strong tier).** Select a beacon-chosen zone. All timestamps shift by exactly the offset and day separators re-partition consistently. The device clock itself is never changed.
- **P4 Text size.** Step to a chosen Dynamic Type or font-scale level. OCR text must be invariant (normalized Levenshtein similarity ≥ 0.98, starting threshold) while line breaks and bubble geometry change.
- **P5 Appearance.** Dark/light toggle. Text invariant, palette switches.
- **P6 Search.** The server picks a token from the disputed message, read in the first pass. In-app search must land on that same message, and a nonce query must return nothing.
- **P7 Contact alias.** Open the contact card, which exposes the counterpart's number or handle. Append a three-character nonce to the contact name. The thread header must update, then be reverted. This defeats renamed burner contacts.
- **P8 App identity.** On Android, the foreground package and signing-certificate digest are checked against an allow-list through UsageStatsManager and PackageManager. An accessibility service enumerates windows to detect draw-over overlays. On iOS, the user visits the store page showing the installed state within the same uncut recording.

Five of the eight probes in random order, with parameters, give about 6,720 × 32,768 × 5 × 20 ≈ 2×10^10 scripts (computed from the stated choices; alias alphabet of 32 symbols, five text sizes, twenty zones).

**Network canary.** At a random moment the verifier sends a three-word nonce (about 2^33 possibilities from a 2,048-word list) through the same network to account A. Channels are an SMS gateway for SMS and iMessage users (SMS lands in the same Messages list), the WhatsApp Business Platform, a Telegram bot, or email. The canary must appear in the client's conversation list within 120 seconds, be absent from all earlier frames, and be visible in the same continuous recording as the disputed thread. The words are formatted to avoid one-time-passcode redaction during screen sharing. Only a client actually logged into A can display it. Nothing is ever sent to the opposing party.

**Decision and catalogue.** A session passes only if continuity, attestation, the canary and all selected probes pass. Up to three retries use fresh randomness. Expected behaviours per app and OS version are stored in an open "golden relation catalogue", calibrated on reference devices. This is behavioural allow-listing: signatures of known-good software, not of forgeries.

For photos and recordings the same engine runs in the native gallery or recorder. The probes are the info pane, random neighbour navigation, comparison of the item's position in capture-date order against added-date order, and a fresh nonce-bearing capture that must appear in the same library. A perceptual hash ties the displayed item to the filed exhibit.

**Mirror obligation.** Either party can issue a replay demand against an exhibit. If the challenger was a participant in the conversation, the escrow server releases the proponent's result only after the challenger completes a replay of their own copy. Transcripts are aligned by global sequence alignment over (direction, normalized-text hash, timestamp ± 60 s) tuples, and divergences are localized to specific messages. Refusal or failure by either side is logged for the court to weigh.

## Physics & Logical Feasibility
No new components are required. Attestation, hardware-backed keys, system screen capture, on-device video encoding, OCR, public randomness beacons, RFC 3161 timestamping and business messaging APIs are all shipping technologies. Security rests on the unpredictability of adaptively derived probes and on OS sandboxing, which prevents a non-privileged app from synthesizing another app's frames.

Critical assumptions:
- Attestation verdicts are trustworthy. Jailbroken or rooted devices that evade them are out of scope.
- Canary latency stays within the deadline.
- Catalogue entries match the installed app version.

The method does not detect database-level edits rendered by the genuine client (for example an edited backup that has been restored). It also cannot detect conversations genuinely sent from the counterpart's account by someone else. End-to-end encrypted messengers are cryptographically deniable by design, so no transcript signature exists to verify. Behavioural proof plus two-sided reconciliation is the attainable bound, and certificates must state this scope.

## Implementation Readiness & Key Constraints
Estimated budget is about $450,000 over 12 to 15 months (estimates):
- Capture apps for iOS and Android: $180,000.
- Verification server and frame analysis: $120,000.
- Relation-catalogue calibration on about twenty reference devices: $40,000.
- Independent security audit and red-team with fake-chat tools: $60,000.
- Pilot with a court self-help centre or legal-aid clinic: $50,000.

Dependencies and constraints:
- The ReplayKit extension has a tight memory ceiling, which forces streaming hardware encode.
- The Android accessibility and usage-access permissions need store-policy justification.
- The catalogue must be re-calibrated at each major app or OS release.
- The certificate should be drafted with evidence counsel as a process declaration for FRE 901(b)(9) and 902(13)/(14).

Marginal cost per session is estimated below one dollar (canary message plus compute).

## Utility & Purpose
Tenants, workers, co-parents, harassment victims and small-claims litigants rely overwhelmingly on screenshots that opponents can dismiss as fake or quietly fabricate. Metamorphic Replay gives the honest party an inexpensive rebuttal that a forger using cheap tools cannot reproduce, without surrendering the phone or hiring an expert. It gives judges a short, readable certificate stating exactly what was shown and what was not. It gives the wrongly accused a way to force an opponent's exhibit back onto its source device. Courts, legal-aid organisations, mediators, online dispute resolution platforms and ombuds services are the immediate users.

## Potential Applications & Impact
Beyond courts, the same engine suits several other settings:
- Platform abuse reporting.
- Workplace and campus investigations.
- Insurance and tenancy-deposit adjudication.
- Consumer chargeback disputes.
- Journalistic source verification.

Online dispute resolution platforms could make replay a standard intake step, turning authenticity from a contested trial issue into a pre-hearing formality. The open relation catalogue is an enabling asset in its own right, a public and versioned specification of how genuine apps behave that researchers can extend to new apps.

If adopted widely, the technique shifts the economics of the "liar's dividend." Alleging fabrication triggers a cheap test that honest parties pass, so the allegation loses its value as a delay tactic. It also offers a template for behaviour-based authentication of other displayed records, such as banking or ride-hailing histories.

## Market/Adoption Feasibility (If Applicable)
The procedure needs only the litigant's existing phone and a data connection. Operators need commodity cloud hosting. Because it is open-source and unpatented, courts and legal-aid networks can self-host, avoiding per-capture fees.

Barriers:
- Judicial familiarity.
- Usability for stressed, non-technical users, which argues for prompts with illustrations, retries and a low-intrusion default tier that omits the time-zone probe.
- Accessibility needs.
- Upkeep of the catalogue.

Adoption is helped by procedural informality in small-claims and family courts, growing judicial concern about synthetic evidence, and the fact that each component already ships on mainstream handsets.

## Risk & Counterarguments
- **Attestation bypass.** A bypass on a compromised device would let an attacker inject frames. Catalogue allow-lists and audits reduce this risk but do not eliminate it.
- **Deeper forgeries.** Database-level forgeries and account-takeover conversations pass replay. Over-trust is therefore the main ethical risk, and certificates must foreground their scope.
- **Privacy.** Recordings can expose unrelated conversations. Mitigations are isolating the thread through search, encrypting video under a user-held key, and releasing only the derived certificate by default.
- **Coercion.** Demands could be weaponized as harassment, so courts should gate repeat demands.
- **Fragility.** App redesigns can break relations and cause false failures.
- **Terms of service.** Canary delivery must stay within each platform's messaging terms.

## Open Questions & Future Research Directions
- **Error rates.** False-accept and false-reject rates are unmeasured. They require red-team trials against fake-chat generators, clone apps and overlay attacks, and none are claimed here.
- **Restore detection.** Candidate indicators, each needing validation, include the read-only creator-package column in Android's SMS provider and inversions between added-order and capture-order in photo libraries.
- **iOS app identity.** Can it be bound more tightly without private APIs?
- **Adaptive clones.** How quickly can they learn the catalogue, and which probes stay hardest?
- **Accessibility.** Variants for screen-reader users.
- **Procedure.** Formal rules for the mirror obligation and handling of multi-device accounts.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is certified screen recording ([TrueScreen](https://truescreen.io/)), which seals a passive recording. Next is the scripted-scroll and interface-refresh capture discussed in [arXiv 2506.07041](https://arxiv.org/pdf/2506.07041), which uses one fixed stimulus and acknowledges an identity gap. Generic nonce challenge-response patents such as [WO2015054086A1](https://patents.google.com/patent/WO2015054086A1/en) authenticate devices, not displayed content.

Three elements are new relative to these:
- Adaptive, auditable, verifier-randomized multi-perturbation probing with machine-checked metamorphic relations.
- A canary delivered through the live messaging network that must co-appear with the disputed thread.
- A mirrored-challenge escrow.

Three searches found no publication of this combination. That is not proof of absence.

## References & Prior Art Checks
From recall:
- Chen, Cheung and Yiu, "Metamorphic Testing" (HKUST technical report, 1998).
- C2PA specification; Guardian Project ProofMode; Amnesty Mobile Verification Toolkit.
- Apple App Attest; Google Play Integrity.
- RFC 3161; drand.
- Federal Rules of Evidence 901 and 902(13)/(14).

Found by search:
- TrueScreen (vendor pages): https://truescreen.io/use-cases/certified-whatsapp-chat/
- arXiv 2506.07041: https://arxiv.org/pdf/2506.07041
- WO2015054086A1: https://patents.google.com/patent/WO2015054086A1/en
- IntegriScreen: https://arxiv.org/pdf/2011.13979

**Prior art searched:**
1. "certified screen recording app forensic acquisition WhatsApp chat evidence legal value TrueScreen attested capture". Used the TrueScreen product pages, which are vendor claims only.
2. "patent challenge-response guided screen recording verify authenticity of messages on mobile device random nonce message sent to device during capture evidence". Used arXiv 2506.07041 and WO2015054086A1. No matching patent was returned.
3. "remote self-service smartphone evidence authentication chat screenshot fabrication detection live device verification time zone font perturbation "metamorphic" forensic". No matching result. IntegriScreen was returned as tangential.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/canary-seeded-metamorphic-replay-for-remote-authentication-of-phone-evidence-in-disputes)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-canary-seeded-metamorphic-replay-for-remote-authentication-of-phone-evidence-in-disputes)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-canary-seeded-metamorphic-replay-for-remote-authentication-of-phone-evidence-in-disputes)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Canary-Seeded-Metamorphic-Replay-for-Remote-Authentication-of-Phone-Evidence-in-Disputes.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Canary-Seeded-Metamorphic-Replay-for-Remote-Authentication-of-Phone-Ev.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Canary-Seeded-Metamorphic-Replay-for-Remote-Authentication-of-Phone-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Yn4jxkyggzAYct72A_OA2GC6h8J5oWQCSC19Smj23XQ)
- [View Implementation Guide on Arweave](https://arweave.net/-8Xa0O2g3yzEpHJkQQF92y3w-AjKdSYpbt97m6qPhlw)

**Suggested Citation:**
> Unpatentable.org (2026). *Canary-Seeded Metamorphic Replay for Remote Authentication of Phone Evidence in Disputes.* Defensive Publication Series.
> https://unpatentable.org/innovation/canary-seeded-metamorphic-replay-for-remote-authentication-of-phone-evidence-in-disputes

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Dispute Resolution Systems",
  "published": "2026-12-06",
  "arweave_main_tx": "Yn4jxkyggzAYct72A_OA2GC6h8J5oWQCSC19Smj23XQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "-8Xa0O2g3yzEpHJkQQF92y3w-AjKdSYpbt97m6qPhlw",
  "value_unlocked": "$41B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
