---
applyTo: "src/Pg.Ai.SolutionA/**"
---
# SolutionA – architecture guidelines
- When asked about creating new components or classes in SolutionA, follow the Clean Architecture principles:
  - Place business services inside "Domain" folder inside solution. If folder does not exist, create it.
  - Place application services inside "Application" folder inside solution. If folder does not exist, create it.