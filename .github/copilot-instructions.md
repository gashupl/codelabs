---
name: 'General coding guidelines for C# code'
description: 'Coding conventions for C# files'

---
# Repository instructions
- Before any code changes, enumerate and read applicable repository instruction files under `.github/instructions` relative to repository root, even if the terminal's current directory differs from the repo root.
- Follow any instruction files whose `applyTo` patterns match the paths being changed.

# Copilot Instructions

## General Guidelines
- Before modifying or creating any files, explicitly enumerate and read all repository instruction files under `.github/instructions/` and apply matching `applyTo` rules; do not conclude the directory is empty from a broad file search that returns no results.
- Follow any instruction files whose `applyTo` patterns match the paths being changed.

## Code Style
- Variables naming conventions:
  - When asked about creating a new variable inside a class, please stay with the following guidelines:
    - Private fields should start with an "p_" prefix
    - Public fields should start with an "P_" prefix
    - Constants should start with a "C_" prefix