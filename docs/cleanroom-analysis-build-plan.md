# SMCAR Clean-Room Analysis + Build Plan
Prepared 25 Dec 2026. Public sources only. No decompilation, no copied code/branding/assets.
Source: PolyU RIO news 22 Dec 2026, https://www.polyu.edu.hk/rio/news/2026/20261222---polyu-innovation-spotlight-smcar/

## Public facts
Smart Motion Capture App for Rehabilitation (SMCAR), Prof. Kenneth Fong, RCATech, Dept of Rehabilitation Sciences, PolyU. CES 2027 Innovation Awards Honoree, Digital Health.
- AI + AR, everyday mobile device as rehab tool
- No wearables/sensors, camera capture/analysis
- Tracks 22 body joints, real-time visual guidance
- Automatically measures joint movements, tracks progress, objective data for therapists
- Hospital/clinic to home

## Inferred functional modules (clean-room, generic)
1. Camera capture: front camera, framing guide, lighting/distance check
2. Pose estimation: on-device landmark model, joint selection/filtering, smoothing (Kalman/One-Euro), confidence gating
3. Joint angle engine: 3-point angle per joint, ROM min/max, rep detection (threshold + hysteresis), tempo/hold timing
4. AR feedback layer: skeleton overlay, target arc/zone, colour cue in/out of range, voice/text cue
5. Exercise library: physio-prescribed sets/reps/target ROM, contraindication flags
6. Progress layer: session log, ROM trend, adherence, export for therapist, movement twin summary
7. Safety: pain/red-flag check-in, stop rules, never auto-progress/clear return to sport
8. Privacy: on-device processing default, no video upload, synthetic/demo mode, consent, audit

## Buildable version for Gaurav (finishable scope)
Web prototype first (browser, no app store):
- MediaPipe Pose Landmarker (33 landmarks) in browser, select 22-joint subset
- Live skeleton + shoulder/elbow/hip/knee angle, target ROM arc, rep counter
- Exercise presets: shoulder flexion, elbow flexion, sit-to-stand, knee extension
- Session summary + JSON export, synthetic patient only
- Link to RehabTrack/clinical AI assistant: monitoring agent summarises trend, physio decides progression
Stack: HTML/JS + MediaPipe Tasks Vision, or React; later Android Kotlin + ML Kit/MediaPipe.
Validation: compare vs goniometer on same movements, record error, usability test, ethics pilot. No accuracy claims before that.

## Repo structure (own GitHub)
smcar-cleanroom-rehab/ (rename own brand, e.g. RehabMotion)
- README.md (clean-room statement, safety boundaries)
- src/pose/ landmarks, smoothing, angles
- src/exercises/ presets, rep detection
- src/ui/ camera, overlay, dashboard
- src/agent/ monitoring summary, export
- docs/ validation protocol, privacy, SIJL evidence mapping
- tests/ angle math unit tests with synthetic landmark fixtures

## Differentiation for Oman/conference
Arabic/English cues, low-cost Android, offline-first, SIJL-ready audit/role access, agentic follow-up, clinician sign-off. SMCAR cited only as international direction.
