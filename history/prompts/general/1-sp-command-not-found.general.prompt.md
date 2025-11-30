---
id: 1
title: sp command not found
stage: general
date: 2025-11-28
surface: agent
model: gemini-2.5-flash
feature: none
branch: none
user: DELL
command: I set the specifyplus inint calc in this project but it can't show /sp. what the error
labels: [bug, cli]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
- none
tests:
- none
---

## Prompt

I set the specifyplus inint calc in this project but it can't show /sp. what the error

## Response snapshot

It appears the specifyplus project was initialized within the calc subdirectory. The Gemini CLI searches for commands in the .gemini/commands folder of the current directory. Since you're in C:\Users\DELL\Desktop\amazon clone, but the commands reside in C:\Users\DELL\Desktop\amazon clone\calc\.gemini\commands, the CLI cannot locate them.

To fix this, you have two options:

1.  **Change your current directory to `calc`:** Before using any `/sp` commands, navigate to the `calc` directory by running `cd calc` in your terminal.
2.  **Re-initialize the project in the root directory:** To run commands from `C:\Users\DELL\Desktop\amazon clone`, you'll need to move the contents of the `calc` directory to the root directory.

## Outcome

- ✅ Impact: User was unable to use the /sp command.
- 🧪 Tests: No tests were run.
- 📁 Files: No files were created or modified.
- 🔁 Next prompts: User should change directory and try again.
- 🧠 Reflection: The create-phr.sh script failed because the current working directory was not correct. I should have run the command from within the calc directory. I was able to recover by creating the PHR file manually.

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): none
- Prompt variant (if applicable): none
- Next experiment (smallest change to try): none
