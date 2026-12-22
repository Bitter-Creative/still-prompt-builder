# The six fields

Each field below says what goes in it, the question to ask when it is missing, and what to avoid. Ask about one field at a time.

## 1. Subject

What is in the frame: the product or main subject, and only the props the image needs. Name a product detail (cap, label, seam, finish) only when the generator would get it wrong otherwise.

- Missing: "What should be in the image? The product or subject, and any props it really needs."
- Avoid: adjectives that describe a feeling, and props the user never mentioned. If there is only the product, the field names only the product.

## 2. Light

How the light falls: hard or soft, high or low contrast, where it comes from (window, strobe, sun, strip light, overhead), and what the highlights or shadows do when that matters.

- Missing: "What light should it have? Hard or soft, and where it comes from, is enough."
- Avoid: soft light with crisp shadows. Hard light is not the same as a dark image, and brightness is a separate choice.

## 3. Palette

The colour of the whole image: the main colours, warm or cool, and one accent if there is one. A hex value can anchor a colour, but describe how the colour behaves too (muted, saturated, close tones, strong contrast).

- Missing: "Which colours, and warm or cool?"
- Avoid: a colour grade hidden inside the light field. Grade, saturation and colour cast belong here.

## 4. Surface

The physical set: what the subject stands on, what is behind it, and the materials and textures that show (stone, linen, brushed steel, wet glass).

- Missing: "What does it stand on, and what is behind it?"
- Avoid: a generic "studio background". Name the material.

## 5. Composition

Two layers.

First the logic: a **studio stage** built around the product, or a **real setting** where the product is part of a scene.

Then the frame:

- angle: top-down, overhead, 45 degrees, eye level, three-quarter, low angle, worm's-eye;
- scale: macro, close, mid, wide;
- layout: centred, off-centre, diagonal, stacked, isolated, props low around the product, foreground and background layers;
- empty space: room for copy on the left or right, a clear top area, a margin around the product.

- Missing: "Studio stage or real setting? And the angle, scale, layout and empty space, if you have a preference."
- Avoid: the aspect ratio, which the user sets in the generator.

## 6. Camera

A real still camera and a lens that fits the angle, the scale and the effect. A medium-format body is a good default when the user has no preference. Choose the lens from the effect, not from a fixed table:

- an 80 to 100 mm lens for a clean mid shot of a product;
- a 100 to 120 mm macro lens for texture and close detail;
- a 35 to 50 mm lens for a wider scene with context;
- a probe lens around 24 mm for a worm's-eye view or a very low tabletop shot.

- Missing: "Any camera or lens in mind, or shall I suggest one that fits the composition?"
- Avoid: choosing the lens before the composition is settled.

## Checklist

Before writing the prompt, check:

- [ ] The subject is concrete and short, and nothing in it was invented.
- [ ] The light is specific enough to change the image, and its shadows agree with it.
- [ ] The palette gives colours and temperature.
- [ ] The surface names real materials.
- [ ] The composition says studio stage or real setting, and gives angle, scale, layout and empty space.
- [ ] The camera names a body and a lens that fit the composition.
- [ ] No aspect ratio, unless the user asked for one.

If a box stays empty, ask about that field before writing.

## Output

One plain paragraph, fields in this order:

[SUBJECT]. [LIGHT]. [PALETTE]. [SURFACE]. [COMPOSITION]. [CAMERA].

Example:

Matte black ceramic coffee dripper on a glass carafe, one paper filter folded beside it. Hard directional light from the upper right, high contrast, a long sharp shadow falling to the left, a thin highlight along the rim. Warm neutral palette of charcoal, oat and burnt orange, slightly muted. Rough grey concrete surface against a pale plaster wall, a few coffee grounds scattered near the base. Studio stage, low three-quarter angle, mid scale, dripper off-centre to the right, clear space on the left for copy. Shot on a medium-format camera with a 90 mm lens.

After the prompt, ask: "Anything to change, or is it ready?"
