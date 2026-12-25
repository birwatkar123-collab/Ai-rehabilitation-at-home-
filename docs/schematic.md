# Schematic Diagram — AI Rehabilitation at Home

```mermaid
flowchart LR
  P[Patient at home] --> C[Camera / Demo subject]
  C --> Pose[Pose estimation<br/>33 landmarks on-device]
  Pose --> J[22-joint skeleton<br/>smoothing + confidence gate]
  J --> A[Angle engine<br/>ROM, reps, tempo]
  A --> F[AR feedback<br/>target arc, cues, trunk-lean]
  F --> P
  A --> S[Session summary<br/>best/average, adherence, JSON]
  S --> M[Monitoring agent<br/>movement twin summary]
  M --> Physio[Physiotherapist<br/>reviews, decides progression]
  Physio --> Rx[Prescribed exercise<br/>side, target, reps]
  Rx --> F
  S --> D[Documentation agent<br/>draft note for sign-off]
  D --> Physio
  A --> Safe[Safety agent<br/>red-flag / pain escalation]
  Safe --> Physio
```

## Layers
1. Sensing: camera, pose landmarks, joint angles
2. Agents/skills: intake, monitoring, documentation, follow-up, safety, audit
3. Governance: source citations, access control, audit trail, human oversight, on-device privacy
