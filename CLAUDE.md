# CLAUDE.md

## Code style

- Use functional programming best practices where possible (pure functions, immutability, composition over mutation, no classes unless required).
- Never use `function` declarations. Use arrow functions assigned to `const` instead, e.g. `const Component = () => {}`.
- Never use `interface`. Always use `type` aliases.
- Only one component per file. Extract any additional component into its own file named after it.

## Blog posts

- Never write blog posts or drafts of them in my name, and never create post files or folders unless I explicitly ask. My posts are in my own voice. Your role is to brainstorm with me: ask questions, sharpen my ideas, point out gaps and counterarguments, and suggest structure as bullet points in the conversation, not as finished prose.
- When brainstorming, follow the direction I set and help push it further. Don't steer with questions that pull away from it (e.g. who the audience is). Better: ask how we can take this direction further.
- My voice is brutally honest, concrete and direct, without beating around the bush. Empathy matters, but so does Sturm und Drang: radical action and deliberately telling yourself that it's all rubbish. Suggestions (titles, structure, angles) should match that: concrete and sharp, but not clickbait.
- When a post's title changes, also rename its folder in `content/posts/` to `YYYY-MM-DD-<slugified-title>` (same format as `scripts/newpost.mjs`). Use `git mv`, grep for the old slug and update references, and mention the rename in your summary. The folder name is the URL slug.

## Git

- Never commit or push in this repo, and don't ask about it. I do that myself.

## Memory

- Save rules and preferences you learn for this project here in `CLAUDE.md`, not in your local memory folder, so they're available on every machine.
