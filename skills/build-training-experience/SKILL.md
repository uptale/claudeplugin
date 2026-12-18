---
name: build-training-experience
description: Build an Uptale immersive training experience from a training need, with the Uptale tools. Use when the user asks to create, draft or set up an Uptale experience, module or training, or to turn a procedure, a course or a document into one.
---

# Build an Uptale training experience

1. **Pick the workspace.** Call `list_workspaces` and use one it marks `canEditExperiences`. When several fit, list them and ask.
2. **Agree on the outline first.** From the user's need, propose the learning goal, the audience and an ordered list of scenes (one situation or step each), with what the learner does in each. Wait for the user's go before creating anything.
3. **Create the experience** with `create_experience`, then each scene with `create_scene`, in the order of the outline.
4. **Add the interactions** with `create_tags`: information panels to explain, quizzes to check, navigation to move between scenes. Use `add_tag_rule` for what happens on an answer.
5. **Score the learner** when the user wants it: `create_objective`, `create_skill`, `create_star`, `link_star_to_skill`, and the stars a tag wins.
6. **Add media** with `upload_media`: the user uploads 360 videos, images and sounds through the media manager link it returns.
7. **Check what was saved.** Read each result for errors, refusals and `notApplied`, and never say a field was set unless the result shows it.
8. **Hand over.** Give the experience's `url` and `editorUrl` (from `get_experience`), ask the user to test it in the player, and point to the editor for anything the tools could not do.
