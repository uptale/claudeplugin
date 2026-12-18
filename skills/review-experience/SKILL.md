---
name: review-experience
description: Review an existing Uptale experience scene by scene and suggest improvements. Use when the user asks to review, audit, summarize, check or improve an Uptale experience, or to find what is missing in it.
---

# Review an Uptale experience

1. **Find it.** Use `list_workspaces` and `list_experiences` when the user names an experience but not its id.
2. **Read the outline** with `get_experience`, then only the scenes and tags the review needs, so long experiences stay readable.
3. **Summarize** in a short list per scene: what the learner sees, what they do, and how they move on.
4. **Point out gaps**, each with the scene it concerns:
   - scenes with no interaction, or that no navigation leads to;
   - quizzes without feedback, and tag rules that never trigger;
   - objectives, skills or stars defined but not won anywhere;
   - languages listed for the experience but not translated.
5. **Propose fixes** and apply them only once the user agrees, checking each result for errors and `notApplied`.
6. **Hand over** the experience's `url` and `editorUrl` so the user can test the changes in the player.
