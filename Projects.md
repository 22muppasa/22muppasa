# Robotics and computer vision

[Portfolio](https://22muppasa.github.io/smportfolio/) · [GitHub](https://github.com/22muppasa)

## CLAIRE

**Samsung Solve for Tomorrow · December 2025 – February 2026**

CLAIRE was a team project for a senior living setting. A resident could call the robot by name, request assistance or start a video call. An operator needed a different view of the same interaction, including the current robot state and incoming requests.

My work included the React and TypeScript interfaces and the voice flow. A wake word started command recognition. A recognized request could trigger movement within a preset radius. The interface used REST for commands and WebSockets for status changes.

The important distinction for a nurse call is between a request sent, a request delivered and a caregiver responding. A successful API response alone cannot confirm the last two. The separate software prototype simulates hardware actions. This summary describes the team project and contains no resident records, credentials or deployment instructions.

The team reached the national top 100 and received a $10,500 award.

## CT image classification

**PyTorch · September 2025**

I adapted ResNet18 to accept a single grayscale channel and prepared images at 224 × 224 pixels. To inspect a prediction, I used Grad-CAM at the last residual block. The overlay highlights regions that influenced the selected class score.

A salient region can come from an image border or acquisition artifact. The overlay alone cannot establish that the classifier localized a finding. An evaluation would need a consistently defined label, a patient-disjoint split and independent review. The available notebook lacks a matching set of trained weights and a verified evaluation cohort, so I report no diagnostic performance here.

[Related work on model evaluation](GlucoGuard.md)
