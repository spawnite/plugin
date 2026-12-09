---
description: Create a new game project from a starter or a template, then say what to build first.
argument-hint: [template] [folder]
---

Create a new game with the `new_game` tool. The template is the first word of `$ARGUMENTS`, one of the names `list_registry` gives, and the folder is the word after it. Ask me in one question for whichever of the two is missing, both together when both are. To ask which to start from, call `list_registry` and offer:

- The starters first, as `list_registry` names them: small finished games whose round already works, to reshape into my game. Give each one's line as the list gives it.
- Then `minimal`: one scene on a plain grid with a character the player controls, for a game no starter fits.

Name only what `list_registry` lists, and leave out one it cannot install. Resolve the folder, mine or my answer, against the current directory to an absolute path.

The tool installs the game's packages itself, so run no install after it. When its reply says the install failed, show me the error and run the install it names in the new folder. Then tell me:

1. What the template already does, from its `package.json` description, and for a starter, from its `wiki/design.md`.
2. Which scaffold tools add to it: `add_behaviour`, `add_entity`, `add_npc`, `add_scene`, `add_panel` and `add_shader`, each taking the project's absolute path.
3. Where its parts go, from the new folder's `AGENTS.md`.
4. One question: what should the game do first?
