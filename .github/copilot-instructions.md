---
name: 'General coding guidelines for C# code'
description: 'Coding conventions for C# files'

---
# Repository instructions
- Before modifying or creating files, review the repository's instruction files, including files in `.github/instructions/`.
- Follow any instruction files whose `applyTo` patterns match the paths being changed.

# Copilot Instructions

## General Guidelines
- Before modifying or creating any files, inspect all repository instruction files under `.github/instructions/` and apply those whose `applyTo` patterns match the target paths; do not assume there are none based on a broad file search.
- Follow any instruction files whose `applyTo` patterns match the paths being changed.

## Code Style
- Variables naming conventions:
  - When asked about creating a new variable inside a class, please stay with the following guidelines:
    - Private fields should start with an "p_" prefix
    - Public fields should start with an "P_" prefix
    - Constants should start with a "C_" prefix