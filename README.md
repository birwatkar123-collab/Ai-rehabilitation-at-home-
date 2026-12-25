# AI Rehabilitation at Home

Clean-room, physiotherapist-built rehabilitation motion prototype. Camera-based pose tracking, joint angle measurement, target feedback and rep counting for home rehabilitation — with supervised agentic workflows and clinician control.

**Prototype only. Synthetic/demo data. Not clinically validated. Not a medical device. No patient data.**

## Live prototype
Open `index.html` in a browser (camera mode needs HTTPS/localhost and camera permission; demo mode works without camera).

## Features
- Synthetic demo subject + optional on-device camera pose (MediaPipe)
- Shoulder abduction, elbow flexion, hip abduction, sit-to-stand
- Therapist-set side, target angle, rep goal
- Live skeleton overlay, target arc, cues including trunk-lean compensation
- Angle trace, rep/partial/best/average stats, session JSON export

## Schematic
See `docs/schematic.md` for system diagram (Mermaid) and `docs/cleanroom-analysis-build-plan.md` for analysis, architecture and validation protocol.

## Safety boundaries
Agents/tools monitor, summarise, draft and escalate. They do not diagnose, prescribe progression, or clear return to sport. Every clinical decision stays with the physiotherapist. Validation against goniometry and ethics-approved pilot are next steps before clinical use.

## Author
Gaurav Birwatkar, Physiotherapist, Muscat, Oman.
