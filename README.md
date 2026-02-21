# cat-subject-placement-balance

## Overview

`cat-subject-placement-balance` is a scalar function that evaluates how well a cat is positioned within the frame of a photograph. It returns a score between 0 and 1 reflecting whether the cat's placement feels deliberate, balanced, and compositionally sound.

This function does not enforce rigid rules. It does not check whether a cat falls on a rule-of-thirds intersection, sits at the mathematical center, or conforms to any particular geometric formula. Instead, it evaluates something more fundamental: does the cat's position within the frame feel like it was chosen, and does that choice work?

A cat in the lower third of a tall frame can score highly if the space above it serves the composition. A cat pressed against the left edge can score highly if the space to the right tells part of the story. What matters is not where the cat is, but whether where it is feels intentional and creates visual harmony.

## Input

The function accepts a single required input:

| Field | Type | Required | Description |
|---|---|---|---|
| `photograph` | `image` | Yes | A photograph containing a cat. The photograph may be of any aspect ratio, orientation, or style. The cat may be large or small within the frame, centered or off to one side, filling the image or occupying only a small portion of it. |

## Output

A scalar score between **0** and **1**:

- **Scores near 1.0** indicate the cat's placement feels deliberate and balanced — the cat occupies its position with quiet authority, the frame feels stable, and the surrounding space participates in the composition.
- **Scores near 0.5** indicate mixed results — some aspects of the placement feel considered while others feel unresolved or partially intentional.
- **Scores near 0.0** indicate the cat's placement feels accidental — the cat is awkwardly cropped, shoved into a margin, floating aimlessly, or lost in unconsidered space.

## What It Evaluates

The function evaluates three core qualities:

### 1. Deliberateness of Placement

Does the cat's position within the frame feel like a conscious compositional choice? This quality distinguishes between a placement that was *decided* and one that simply *happened*. Deliberateness does not require centering or symmetry — a cat in the far corner of a frame can feel entirely deliberate if the composition supports that choice. What matters is that the position reads as confident and purposeful rather than random or defaulted to.

### 2. Visual Balance and Stability

Does the cat's position create a sense of visual equilibrium across the whole frame? Balance means the composition feels stable — the visual weight of the cat and the visual weight of the space around it exist in a relationship that feels resolved. When balance is present, the eye rests comfortably. When it is absent, the frame feels like it is tipping, and the viewer's eye slides or wanders without settling.

### 3. Purposeful Use of Surrounding Space

Does the space around the cat serve the composition, or is it leftover frame? In a strong photograph, surrounding space participates — it provides breathing room, context, mood, or visual direction. In a weak photograph, the space feels unconsidered: limbs awkwardly cropped at edges, vast empty backgrounds contributing nothing, or uneven spatial distribution with no compositional logic. This quality asks whether the cat and its surroundings were composed together as a single intentional whole.

## Use Cases

- **Photography curation**: Automatically evaluate and rank cat photographs by compositional placement quality, helping photographers identify their strongest frames.
- **Platform content surfacing**: Score uploaded cat photos to surface the most visually compelling images in feeds, galleries, or discovery features.
- **Composition education**: Provide concrete, quantitative feedback on subject placement to help students and hobbyists understand why some photographs feel more satisfying than others.
- **Batch quality assessment**: Evaluate large collections of cat photography at scale, filtering out images where the subject is poorly placed, awkwardly cropped, or compositionally unbalanced.
- **Portfolio review**: Help photographers audit their own work by identifying patterns in how they place subjects within the frame, revealing compositional habits and areas for growth.

## Scoring Philosophy

This function is grounded in the belief that the most fundamental decision in any photograph is where to place the subject. Technical settings, lighting, and post-processing all matter — but none of them compensate for a subject that feels like it ended up in the wrong part of the frame.

The function does not reward any particular compositional style. Centered subjects, off-center subjects, tightly cropped subjects, and subjects surrounded by negative space can all score highly. What unifies high-scoring photographs is *intentionality* — the sense that wherever the cat sits, it sits there for a reason, and the frame was built around that decision.
