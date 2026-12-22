---
name: still-prompt-builder
description: Build a short, copy-ready prompt for an AI image generator (product stills, campaign stills, tabletop scenes, lifestyle stills, still frames to animate later) from six decisions a photographer makes on set, four of which fix the look (light, palette, surface, composition). Use when the user asks to write, improve or structure a prompt for an image generator.
---

# still-prompt-builder

Read `references/fields.md` before building a prompt. Read `references/look-file.md` when the user wants to save a look, or when the project already has a `look.md`.

## What this skill does

It asks for six decisions and writes them as one short paragraph. Four of them fix the look of the image:

1. **Light**: shadow edge, contrast, direction, source.
2. **Palette**: main colours, temperature, accent.
3. **Surface**: what the subject stands on and against, and the materials that show.
4. **Composition**: studio stage or real setting, then angle, scale, layout and empty space.

The other two say what is in the frame (subject) and how it is shot (camera). Two prompts that share the four look fields read as the same shoot, even with different subjects.

## Rules

- Take each field only from what the user wrote or attached. Never invent a prop, a product detail, a light, a colour or a lens.
- When a field is missing or vague, ask one question about that field and wait.
- A suggestion is allowed when the user asks for it or a field is stuck. Give it as a suggestion and wait for a yes before you use it.
- If the project has a `look.md`, the four look fields come from it. The user can still change any of them in chat.

## Steps

1. Read `references/fields.md`, and the project's `look.md` if there is one.
2. Go through the fields in order: subject, light, palette, surface, composition, camera. Skip the questions the user has already answered.
3. Ask one question at a time.
4. Keep each field to one short sentence or two.
5. Check the fields against the checklist in `references/fields.md`.
6. Write the prompt as one paragraph, with no labels, no markdown and no comment around it.
7. Ask: "Anything to change, or is it ready?"

## Light and shadows must agree

- Hard, directional light gives defined shadows, crisp texture and a strong shape.
- Soft, diffused light gives gentle shadows, low contrast and light that wraps around the subject.
- Never write "soft light with crisp, defined shadows". If both are wanted, name a hard key light and a soft fill separately.

## Output

One paragraph of 4 to 6 sentences, in field order. Leave out the aspect ratio unless the user asks for it, because it is set in the generator.
