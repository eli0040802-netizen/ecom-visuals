---
name: ecom-visuals
description: Create, critique, and refine premium e-commerce image prompts for Amazon A+ / Premium Listing style visuals, product hero images, feature benefit images, detail zooms, size and capacity specification images, material construction images, and lifestyle scene images. Use when the user asks for e-commerce product image prompts, Amazon listing image design, product image critique, prompt restructuring into modules, or visual direction for product detail pages.
---

# Ecom Visuals

## Core Workflow

1. Determine the input mode: reference-product, concept-only, iteration/critique, or template-building. See `references/input-contract.md` when input clarity matters.
2. Decide whether the request is for one image or an image set. If the user says the number of selling-point images, lifestyle images, or structure images is unrestricted, interpret that as permission to plan multiple complementary images.
3. Identify the image type for every planned image: hero, feature benefit, detail zoom, material construction, size and capacity, specification, lifestyle, comparison, package contents, or platform-specific A+ module.
4. Preserve product identity before styling: shape, structure, proportions, material, color, handle, lid, opening mechanism, packaging, and all non-negotiable details.
5. Write or revise each image prompt with the eight-module structure below. Keep one dominant message per image so the set remains scannable.
6. Prefer premium brand-page language over low-end infographic language.
7. Flag unstable AI tasks, especially exact text, measurement lines, arrows, and connector lines. Suggest manual post-editing for precision-critical typography or dimension marks.

## Image Set Planning

When a product image request is open-ended, first build a small image-set plan before writing prompts. Do not force every benefit into one crowded image.

- Selling-point set: split major benefits into separate images when they require different visual evidence. For example, a wireless earbud set may include battery or charging, sound or call quality, comfort, and portability.
- Lifestyle set: propose multiple independent scenes when they represent different user moments. Common variants include office or study, commute, gym or training, travel, home, outdoor, and evening relaxation. Each scene needs its own complete prompt.
- Structure and material set: split physical evidence by view or function. Useful variants include overall structure, exploded or semi-transparent construction, close-up material detail, controls or ports, fit and finish, and charging case or accessory layout.
- Keep the set coherent: reuse the same product lock, visual language, lighting logic, color direction, and typography rules while changing only the message, scene, and composition required by each image.
- Make the number of images proportional to the product and the available evidence. A practical default is 3-5 lifestyle or selling-point images and 2-4 structure or material images, but do not invent unsupported features.

For an image-set request, deliver:

1. A short series plan with image number, image type, core message, and suggested scene or evidence.
2. One complete, standalone prompt for each image. Every prompt must remain usable when copied independently.
3. One shared product-consistency block and one shared negative-constraint block, followed by image-specific details when that makes the set easier to reuse.
4. A brief note identifying which text, dimension marks, connector lines, or technical diagrams should be finished manually.

## Eight Modules

Use these modules when creating or rewriting prompts:

1. Task goal: define image type, commercial purpose, platform, and intended brand perception.
2. Product consistency: lock product appearance, structure, parts, proportions, materials, colors, and logo/text removal rules.
3. Composition: define product placement, scale, angle, cropping, whitespace, balance, and visual movement.
4. Selling points: define what the visual must communicate and whether it uses zooms, props, atmosphere, comparison, or text.
5. Selling point content: define exact titles, short support copy, dimensions, material claims, or numeric specs.
6. Visual hierarchy: define first, second, third, and fourth attention priorities.
7. Annotation and support elements: define callout lines, dimension lines, comparison props, icons, zoom windows, or explicitly omit them.
8. Photography, material, and negative constraints: define lighting, lens, surface, background, realism, and what to avoid.

## Style Defaults

- Aim for Apple, Stanley, YETI, Hydro Flask, premium Amazon A+ page quality.
- Use restrained, modern, clean, high-end commercial photography language.
- Prefer real detail zooms over generic icons.
- Prefer short keyword copy over long explanatory sentences.
- Keep product first, supporting props second, annotations third, text fourth unless the image is explicitly a spec sheet.
- Treat lifestyle props and background atmosphere as support only; they must never outrank the product.
- Avoid technical-manual, engineering-diagram, low-price marketplace infographic, and cluttered icon-heavy styles unless the user asks for them.

## Output Preferences

When the user asks for a prompt, provide:

- A concise critique if an image was provided.
- A revised prompt in Chinese by default, unless the user asks for English.
- A modular version when the user is iterating.
- A single integrated prompt when the user wants direct generation.
- A textless/manual-layout variant when exact typography, dimensions, or spelling matters.
- A negative prompt or negative constraints block when the generation model supports it.
- A short risk note for exact text, size lines, product consistency, or layout precision.
- A note when background props, city views, gym gear, desk items, or hands should be weakened to protect product focus.

## Delivery Format

Use `references/output-format.md` when the user asks for a reusable prompt package, a production-ready brief, or a prompt to keep in a template library.

## References

Read only the relevant reference file:

- `references/input-contract.md`: input modes and what to assume when product references are or are not available.
- `references/image-types.md`: image-type patterns and when to use each.
- `references/amazon-a-plus.md`: Amazon A+ / Premium Listing visual rules and common modules.
- `references/prompt-patterns.md`: reusable prompt modules and phrasing.
- `references/critique-checklist.md`: review criteria for existing e-commerce images.
- `references/anti-ai-artifacts.md`: rules for avoiding AI-looking ecommerce images.
- `references/output-format.md`: recommended response formats for prompts, critiques, and reusable templates.
