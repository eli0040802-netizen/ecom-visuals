# Ecom Visuals

`ecom-visuals` is a Codex skill for creating, critiquing, and refining premium e-commerce image prompts.

It is designed for product visuals such as:

- Amazon A+ / Premium Listing images
- hero images
- feature benefit images
- detail zoom images
- material and craftsmanship close-ups
- size and capacity visuals
- specification images
- lifestyle scene images
- comparison images
- package contents images

The skill focuses on premium product-page quality inspired by Apple, Stanley, YETI, and Hydro Flask rather than low-end infographic styling.

## What It Helps With

This skill is useful when you need to:

- write image-generation prompts for product listings
- preserve product consistency from a reference image
- restructure a vague request into a usable prompt
- critique an existing e-commerce image and improve the next version
- build reusable prompt templates for different product image types
- reduce AI-looking artifacts in product visuals

## Core Ideas

The skill uses a repeatable eight-module structure for prompt writing:

1. Task goal
2. Product consistency
3. Composition
4. Selling points
5. Selling point content
6. Visual hierarchy
7. Annotation and support elements
8. Photography, material, and negative constraints

This makes prompts easier to iterate, debug, and reuse across products and image types.

## Best Fit

`ecom-visuals` works best for:

- tumbler and drinkware listings
- Amazon detail-page image sets
- scenes that need a premium brand-page look
- product images where text, dimension lines, zoom windows, or comparison props need to stay controlled
- critique-and-rewrite workflows where the current image is close but not there yet

It is especially useful when the product must remain structurally consistent with a provided reference image.

## Included References

The skill includes focused reference files:

- `references/input-contract.md`
  Input modes such as reference-product, concept-only, critique, and template-building.
- `references/image-types.md`
  Image-type guidance for hero, feature, detail zoom, material, size/capacity, specification, lifestyle, comparison, package contents, and platform-specific A+ modules.
- `references/amazon-a-plus.md`
  Amazon A+ / Premium Listing-specific guidance.
- `references/prompt-patterns.md`
  Reusable phrasing and prompt patterns.
- `references/critique-checklist.md`
  Review points for evaluating existing product visuals.
- `references/anti-ai-artifacts.md`
  Patterns for reducing AI-looking composition, text, and background problems.
- `references/output-format.md`
  Suggested output formats for prompt packages, modular prompts, critiques, and template entries.

## Typical Workflow

1. Start from a product reference image or product brief.
2. Decide the image type.
3. Lock the non-negotiable product traits.
4. Build the prompt with the eight-module structure.
5. Generate an image.
6. Critique the result.
7. Tighten composition, hierarchy, props, and constraints for the next version.

For production-grade assets, the skill also encourages a practical split:

- generate the image layout and product rendering with AI
- add exact text, dimensions, arrows, or measurement marks manually when precision matters

## Example Requests

Example prompts you can give Codex:

- `Use ecom-visuals to write a premium Amazon A+ feature image prompt for this tumbler.`
- `Use ecom-visuals to critique this product image and rewrite it as a stronger gym recovery scene.`
- `Use ecom-visuals to create a size and capacity prompt with restrained dimension lines.`
- `Use ecom-visuals to turn this rough idea into a reusable modular prompt template.`

## Repository Structure

```text
ecom-visuals/
  SKILL.md
  agents/
    openai.yaml
  references/
    amazon-a-plus.md
    anti-ai-artifacts.md
    critique-checklist.md
    image-types.md
    input-contract.md
    output-format.md
    prompt-patterns.md
```

## Notes

- This repository is a Codex skill, not a standalone application.
- It is intentionally lightweight: most of the intelligence lives in the workflow and reference files.
- Exact typography, dimension lines, and connector lines often still benefit from manual finishing in Canva, Figma, or Photoshop.
