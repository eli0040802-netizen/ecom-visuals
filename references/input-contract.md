# Input Contract

Use this file to decide what assumptions are safe before writing a prompt.

## Reference-Product Mode

Use when the user provides a product image or says to preserve a reference product.

Rules:
- Lock product identity before adding style.
- Name non-negotiable parts explicitly.
- Preserve proportions, openings, handle, lid, surface, packaging, color, and material.
- Remove logos only if the user asks or when marketplace compliance requires it.
- Use "do not add or remove parts" when structure matters.

Ask only if the missing information changes the prompt materially, such as unknown product category, required platform, or exact dimensions.

## Concept-Only Mode

Use when no product reference is available.

Rules:
- Define a plausible product identity.
- Make structural details generic.
- Avoid promising exact product preservation.
- Suggest adding a reference image for production-grade consistency.

## Iteration/Critique Mode

Use when the user provides a generated image and asks how to improve it.

Rules:
- Start with what works.
- Identify the highest-impact problems.
- Convert fixes into prompt constraints.
- Avoid overfitting to a flawed previous image if the user wants a fresh generation.

## Template-Building Mode

Use when the user asks for a reusable framework, skill, prompt library, RAG source, or category structure.

Rules:
- Separate image type, category tone, product constraints, selling-point logic, annotation rules, and negative constraints.
- Prefer stable modules over one-off prompts.
- Keep records short enough to become reusable knowledge chunks.
