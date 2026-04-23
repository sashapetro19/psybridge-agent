## Demo (Case P-002, 35F)
- **Inputs:** PHQ-9: 17, GAD-7: 20, panic attacks, sleep <4h, no SI.
- **Outputs:** Clinical Summary · FHIR R4 Bundle (Patient + Observations w/ LOINC + granular Consent) · Validated A2A response · **Yellow** triage · 10-min GP agenda (0–2 / 2–4 / 4–7 / 7–9 / 9–10).
- **Trace:** 1 SendA2AMessage call, full structured output, 240K input / 41K output tokens.

## Safety Guardrails (hard-coded in system prompts)
- Never expose raw therapist free-text to non-consented recipients.
- Never give a clinical diagnosis — surface evidence only.
- If imminent risk → emit **ES 024 / 112** at the top.
- Max **1** A2A call per user turn (anti-loop).
- No PII in logs.

## Hackathon Criteria Alignment
- **AI Factor:** Multi-agent orchestration (A2A) + structured generation + clinical reasoning on Gemini 3 Flash.
- **Potential Impact:** Closes the #1 referral gap in mental health; scalable to any specialty→primary care handoff.
- **Healthcare Interoperability:** Native FHIR R4, LOINC-coded observations, Consent resource with granular scope.

## Built With
Prompt Opinion · Google Gemini 3 Flash · FHIR R4 · LOINC · A2A protocol · MCP

## Roadmap
EHR write-back (Epic/Cerner) · Spanish SNS pilot (Valencia) · Voice intake · Outcome tracking loop.

## License
MIT © 2026 Olek AI Studio — Oleksandr Petryshchenko, Canals (Valencia, Spain) · info@olekai.studio
