---
applyTo: "src/Pg.Ai.SolutionB/**"
---
# SolutionB – architecture guidelines
- When asked about creating new components or classes in SolutionB, follow the Clean Architecture principles:
  - Place business services inside "BusinessLogic" folder inside solution. If folder does not exist, create it.
  - Place application services inside "AppLogic" folder inside solution. If folder does not exist, create it.