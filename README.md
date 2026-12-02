PlainWard — Clinical Discharge Safety & Health Literacy Engine

🔗 **Live Interactive Prototype:** https://github.io

Clinical Governance Notice: This educational portfolio prototype is inspired by the principles of risk mitigation in NHS clinical safety (DCB0129). Built for demonstration and health literacy education only — not a medical device and not for clinical use.

---

Overview
Over 40% of adults struggle to understand standard hospital discharge summaries. This can lead to medication errors, patient anxiety and preventable readmissions. PlainWard transforms jargon-heavy clinical discharge notes into structured patient action plans with a reading age of 9–11, while preserving 100% of red-flag safety warnings.

Key features:
- Interactive Jargon X-Ray & Plain-English Translator: Highlights over 65 clinical abbreviations (e.g. BD, TDS, QDS, ON, PRN, eGFR, NSTEMI, HHS, AKI) with hover definitions and restructures notes into clear patient language.
- Calibrated health literacy telemetry: Computes real-time Flesch–Kincaid grade levels and UK reading age (calibrated with a +0.20 year complexity weight per unexpanded medical acronym), alongside communication hazard scoring.
- Visual medication timetable and PRN isolation: Splits multi-drug regimens into individual medications across morning, midday, evening and bedtime slots, while isolating 'PRN' ('when needed') medicines so they never contaminate daily schedules.
- Traffic-light red flag triage and 'teach-back' check: locks urgent warning signs into red (999), amber (GP/NHS 111) and green recovery cards, paired with a three-question 'teach-back' comprehension check.
- Accessibility and clinical speech pre-processor: includes dyslexia spacing, high contrast mode, font scaling and web speech API voice read-aloud with unit/symbol normalisation (`mcg` → micrograms, `/` → or).

Engineering and clinical safety testing
It was built as a zero-dependency, single-file HTML/Tailwind/JavaScript application, so it runs offline and no patient data leaves the browser. It has been stress-tested against prescribing edge cases, including the prevention of case-sensitivity collisions between Latin dosing (`ON` = at night) and everyday English (`ON`), and the splitting of sentences at strict grammatical boundaries.
