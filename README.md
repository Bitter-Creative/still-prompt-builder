# still-prompt-builder

```
> "make it cinematic, high quality, 8k"
> the generator shrugged.
```

An agent skill that writes prompts for AI image generators the way a still is planned on set. It asks for the light, the colours, the surface and the framing, then gives you one short paragraph to paste into Nano Banana, GPT Image, Midjourney, Flux or whatever you use.

## the problem

Most image prompts describe a mood: "premium", "cinematic", "clean, elegant feel". The generator fills the gaps with its own average, and every image looks like every other image made with it.

A photographer does not light a mood. They decide where the light comes from and how hard it is, what the product stands on, what colour the wall is, how far the camera is and how low. Those decisions are what make two photos look like the same shoot.

## the four levers

Four decisions fix the look of a still:

1. **Light**: hard or soft, contrast, direction, source.
2. **Palette**: main colours, warm or cool, one accent.
3. **Surface**: what the subject stands on and against, and the materials you can see.
4. **Composition**: a studio stage or a real setting, then angle, scale, layout and empty space.

Add what is in the frame (subject) and how it is shot (camera), and you have the whole prompt. The skill asks for the fields you left out, one at a time, and never invents a prop or a light you did not ask for.

## what you get

One paragraph, four to six sentences, nothing else:

> Matte black ceramic coffee dripper on a glass carafe, one paper filter folded beside it. Hard directional light from the upper right, high contrast, a long sharp shadow falling to the left, a thin highlight along the rim. Warm neutral palette of charcoal, oat and burnt orange, slightly muted. Rough grey concrete surface against a pale plaster wall, a few coffee grounds scattered near the base. Studio stage, low three-quarter angle, mid scale, dripper off-centre to the right, clear space on the left for copy. Shot on a medium-format camera with a 90 mm lens.

No aspect ratio, because you set that in the generator.

## save a look

If you make many images for the same project, write the four levers once in a `look.md` in the project folder. The skill reads it and only asks you what changes from one image to the next: the subject, the camera, the framing. The template is in [references/look-file.md](references/look-file.md).

## install

It is a plain folder with a `SKILL.md`, the Agent Skills format, so it works with any agent that reads skills: Claude Code, Codex, Cursor and others. Nothing else to install.

Put the folder where your agent looks for skills. For Claude Code:

```bash
git clone https://github.com/Bitter-Creative/still-prompt-builder ~/.claude/skills/still-prompt-builder
```

For other agents, clone or download it into their skills folder (check your agent's docs for the path). Without git, use Code, then Download ZIP, and rename the folder to `still-prompt-builder`.

## use

Ask your agent something like:

```
build an image prompt for a black ceramic coffee dripper, studio shot
```

It asks for what is missing, then gives you the paragraph.

## when it is the wrong tool

It writes stills. It does not write video prompts, it does not pick a model for you, and it does not make a weak idea look good. The idea for the image is still yours.

## licence

MIT.

Made by [The Bitter Creative](https://x.com/Bitter_Creative).
