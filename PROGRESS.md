# Progress — 2026-12-15

## What we did today

- **Read the Graphics Design Master Form folder** at `/Users/user/Library/CloudStorage/GoogleDrive-xrayfemium@gmail.com/Other computers/My Laptop/Works/Graphics design content/AI Knowledge Base/Graphics Design Master Form`. Reviewed `photocraft-creative-synthesis/SKILL.md`, `references/Production.md`, `references/School-Example.md`, `assets/Poster-Brief.md`, `assets/Poster-Brief.html`, the four activation prompts, the `.code-workspace` file and the matching zip. Confirmed the installed skill at `~/.claude/skills/photocraft-creative-synthesis` matches the source folder, and noted that `photocraft-reconstruction` is installed but not shipped in this folder.
- **Confirmed what the skill does.** It takes a rough idea plus references, runs an understand → read references → art direction → build and critique flow, produces three concepts for approval, then builds the approved one live in PhotoCraft with editable native layers, saves a versioned `.pcraft` and a full-size PNG, and runs editability tests before delivery. It also hands off close replications to `photocraft-reconstruction`.
- **Set the "ask for the project root folder" rule.** Rewrote the opening of the production guide so that, at the start of every session using this skill, the assistant asks for the project root folder path (example: `/Volumes/STUDIO1327-01/Creatives/Design/Kolapo Unsual/GENZ WORSHIP PROJECT`) before creating any files, with no default drive or past location assumed. Applied the change in three places: the Google Drive source folder, the installed skill at `~/.claude/skills/photocraft-creative-synthesis/references/Production.md`, and the rebuilt `photocraft-creative-synthesis.zip`.
- **Verified the update.** Reread the production guide after writing it; all three copies now open with the ask-for-root-folder rule.

## What we need to do next

- Read the Graphics Design Master Form folder again.
- Confirm what the skill does.
- Confirm that the "ask for the project root folder" rule in the production guide has been updated.
