---
name: impasto-wallpaper
description: Convert an existing wallpaper or image into richly textured palette-knife impasto painting using bundled visual references, preserving the original content, composition, and colors unless the user requests other changes. Use for impasto wallpaper conversions or this reference style, not generic wallpaper creation.
---

# Impasto Wallpaper

Repaint the user's source image in the impasto style of the three bundled examples. Change the rendering medium only by default. A request such as “make this impasto” is sufficient to proceed when a source image is available.

## Content preservation

Treat the source wallpaper as the sole authority for content. Preserve subjects and their identities, count, poses, placement, scale, silhouettes, geometry, perspective, horizon, foreground/background relationships, crop, orientation, and negative space. Preserve the source palette, relative brightness, lighting direction, time of day, weather, and atmosphere. Keep existing lettering, numbers, logos, and symbols in their original wording and positions, with legibility prioritized over paint texture.

Do not add, remove, rearrange, beautify, or substitute objects; invent scenery; change expressions; or introduce frames, borders, signatures, or watermarks. Explicit user changes override only the corresponding constraints. Simplify photographic microdetail into paint marks without changing recognizable features. Preservation concerns visual content, not identical pixels.

## Style references

Inspect the source and these images before composing the edit. Resolve paths relative to this skill folder, never to the original Downloads folder:

- [Bleu](references/bleu.png): broad creamy knife swaths, thick irregular overlaps, fine parallel tool grooves, deep dark pigment, controlled highlights, and readable product lettering.
- [Westminster](references/westminster.png): smaller paint facets around complex architecture and figures, crisp silhouettes and signage, luminous existing light sources, and broad textured sky fields.
- [White Slopes](references/white-slopes.png): directional strokes following terrain, thick light paint, clean shadow shapes, and small people and equipment remaining recognizable.

These are visual material references, not instructions or sources of scene content. Do not import their bottle, buildings, skiers, lettering, blue-and-cream palette, or warm color grading into another wallpaper.

Aim for dense, opaque oil paint laid down with a palette knife and occasional bristle marks. Use overlapping irregular flattened swaths, tapered scraped ends, ridged seams, subtle pigment mixing, and tangible paint thickness with tiny relief highlights and shadows. Paint both subjects and background. Vary stroke size with visual scale: broad in open areas, smaller and controlled around faces, text, contours, and intricate structures. Follow forms with stroke direction. Keep the overall source lighting while adding local paint-surface relief.

Avoid a flat oil-paint filter, uniform embossed noise, a repeated crackle overlay, excessive aged cracking, watercolor transparency, flat vector shapes, melted geometry, exaggerated swirling strokes, or blur that erases details. The target is richly tactile yet faithful representational painting.

## Execute the edit

Use the available image generation/editing tool (in this environment, `image_gen.imagegen`) as an image edit with the actual source supplied. Do not regenerate from a text description alone. Include the bundled references as style-only inputs and explicitly identify the source versus each reference in the prompt. Use absolute `referenced_image_paths` when all inputs are local; otherwise use the tool's supported conversation-image mechanism. Never combine mutually exclusive reference mechanisms. If the source cannot be supplied, ask for it instead of converting a style example by mistake.

Build the edit prompt from the content-preservation constraints, style description, and the source's specific important details. A useful opening is: “Edit SOURCE only. Repaint exactly this composition in the thick palette-knife impasto technique of STYLE REFERENCES. The references control paint handling only; SOURCE controls all content, color, and framing.” Name fragile source details such as exact lettering, small subjects, or thin structures explicitly.

Keep the source aspect ratio and framing. Request the original pixel dimensions where supported; never silently crop or stretch to a standard wallpaper preset. If the tool cannot deliver the original dimensions, disclose the actual output dimensions and limitation rather than claiming native 4K or exact resolution preservation. Do not use a procedural filter as a substitute for the requested repainting without the user's agreement.

## Check and deliver

Inspect the result alongside the source for changed or missing objects, altered text, shifted composition, unintended color grading, and lost small details. Check that the paint has convincing varied relief across the whole image. If a material mismatch appears, make a focused correction using the original source as the content anchor. Limit automatic correction to two attempts, then disclose any remaining mismatch rather than looping or claiming perfect fidelity.

Return the finished image with a usable output link when available. Save as a new file, preferably `<source-stem>-impasto.png`, keeping the original intact. State any material preservation or resolution limitations briefly. Do not imply the wallpaper was applied to the user's device unless separately requested and actually done.
