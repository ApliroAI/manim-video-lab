# Director Packet

Use this for ambitious, complex, research-teaser-style, multi-scene, or number-heavy animations. It distills a production Text2Animation workflow into a portable pre-code contract that any coding agent can follow without LangGraph, databases, or app-specific services.

Table of contents:

- [Why This Exists](#why-this-exists)
- [Portable Workflow](#portable-workflow)
- [Director Packet Template](#director-packet-template)
- [Pre-Code Gates](#pre-code-gates)
- [Codegen Rules](#codegen-rules)
- [Repair Rules](#repair-rules)
- [Smell Test](#smell-test)

## Why This Exists

High-quality Manim output should come from a strong directing packet before codegen, not from repeated codegen -> visual-fix loops. The packet captures the spatial, temporal, pedagogical, and semantic decisions that code must execute.

For simple animations, `scene-planning.md` is enough. For premium output, write this director packet inside `plan.md` before coding.

## Portable Workflow

Use this sequence:

1. **Intent triage**: classify the request as simple, medium, or complex; identify domain, audience, target duration, aspect ratio, and scene count.
2. **Narrative spine**: define the core insight, first concrete hook, misconception guard, and final payoff frame.
3. **Prompt object registry**: extract concrete nouns and visual objects from the user request before rewriting it.
4. **Scene split**: split only when a scene would exceed one conceptual beat stack; define state handoff between adjacent scenes.
5. **Director packet**: write ledgers, beat graph, layout/motion plan, camera plan, pacing plan, and acceptance rubric.
6. **Pre-code gates**: refuse to code until the gates below pass.
7. **Code**: implement the packet exactly, with stable object ids, semantic colors, and source comments for major beats.
8. **Review and repair**: render, review, patch the smallest broken contract, rerender, then stop after bounded passes.

## Director Packet Template

Add this to `plan.md` for every complex scene or short video:

```markdown
## Director Packet

### Intent
- Complexity: simple / medium / complex
- Domain: [math / physics / algorithm / data / architecture / paper]
- Audience: [prerequisites]
- Core insight: [one sentence]
- Motivation hook: [concrete problem shown first, not a definition]
- Misconception guard: [wrong implication to avoid]
- Final payoff frame: [screenshot-worthy final state]
- Withheld for focus: [1-3 omitted concepts and why]

### Scene Family
- Pattern stack: [from source-backed-patterns.md]
- Scene family: equation transform / equation graph handoff / dynamic dependency / camera-led spatial / geometry completion / comparison board / progressive disclosure
- State handoff: [what persists from previous scene and what passes to next]

### Object Ledger
| id | label | role | zone | persistence | color |
|----|-------|------|------|-------------|-------|
| obj_axes | Axes | stable scaffold | graph_stage | persistent | DIM |

### Symbol Ledger
| id | symbol | meaning | color | persists? |
|----|--------|---------|-------|-----------|
| sym_x | x | input value | PRIMARY | yes |

### Layout Motion IR
- Zones: [main_stage, equation_lane, graph_stage, inspector_hud, memory_rail, caption_lane]
- Anchors: [named camera/object targets]
- Object rails: [where repeated objects live across beats]
- Scaffold contract: stable zones stay stable; only the active semantic change moves
- Clutter caps: max 1 primary focus, max 1 competing motion, max 3 labels, max 2 accent colors per beat
- Protected overlays: [captions, metrics, inspectors kept readable]

### Beat Graph
| beat | voiceover | primary focus | visual claim | reveal order | motion intent | handoff | camera | play | hold | assertion |
|------|-----------|---------------|--------------|--------------|---------------|---------|--------|------|------|-----------|
| beat_1 | [spoken line] | obj_axes | viewer sees the scaffold | axes -> labels | establish context | none -> obj_curve | locked | 1.2 | 0.8 | visible(obj_axes) |

### Camera Plan
| beat | action | target | teaching purpose | duration | restore |
|------|--------|--------|------------------|----------|---------|
| beat_3 | tighten_for_density | obj_tangent_group | inspect local slope without competing context | 0.8 | restore_after_beat |

### Pacing Contour
- Setup: measured
- Build: quick
- Pre-aha: hold
- Aha/payoff: climax
- Recap: hold

### Acceptance Rubric
- Quality: [focus readable, camera purposeful, pacing readable]
- Semantic: [must-show objects and relationships]
- Payoff: [final frame proves the core insight]
- Visual assertions: [visible(...), no_overlap(...), camera_contains(...), read_hold_after_landing(...)]
```

Keep ids semantic and stable: `obj_secant_line`, `sym_dx`, `beat_limit_collapse`, not `thing1`.

## Pre-Code Gates

Do not write Manim code until these gates pass:

- **Prompt coverage**: concrete objects named by the user survive into the object/symbol ledger.
- **One core insight**: the packet is built around one aha, not a survey.
- **Concrete before formal**: the visual intuition appears before the equation unless the user explicitly asks for formal-first proof.
- **One focal winner**: every beat has exactly one primary focus and at most two support objects.
- **Focus handoff**: every beat after the first names what recedes and what rises.
- **Stable scaffold**: repeated objects have object rails; full-board resets are forbidden unless a new section declares a semantic reset.
- **Declared zones**: all lanes, HUDs, memory rails, captions, and graph/equation areas are named before placement decisions.
- **Camera earned**: every non-static camera move has target, teaching purpose, duration, and restore policy.
- **Numeric pacing**: every beat has play and hold durations; the payoff has a longer read hold.
- **Representation ladder**: concrete view -> readout -> symbolic/formal step is ordered, with freeze-before-formalization when needed.
- **Symbol continuity**: repeated terms keep color and identity across transforms.
- **Payoff visible**: final beat contains the must-show objects, relationship, and readable hold.
- **No template contamination**: no generic ids such as `obj_diagram`, no filler beats such as "show concept", no decorative camera language.

If a gate fails, fix `plan.md` before coding.

## Codegen Rules

- Implement the beat graph in order.
- Keep code comments as lightweight source anchors:

```python
# beat: beat_2 | focus: obj_secant_line | assertion: visible(obj_secant_line)
```

- Define object variables with ledger-like names when practical.
- Use semantic colors from the symbol ledger.
- Use `ValueTracker`, `always_redraw`, and updaters only for declared live dependencies.
- Clear or suspend updaters before camera moves, formalization freezes, and scene end when they would fight later animations.
- Preserve object identity with `TransformMatchingTex`, `TransformFromCopy`, `ReplacementTransform`, stable side-by-side panels, or dimmed memory rails.
- Do not introduce visual objects that are not in the packet unless they solve a concrete readability issue.

## Repair Rules

When validation or review finds a problem:

1. Patch the smallest broken packet field first: beat, focus, camera, pacing, zone, object rail, or payoff.
2. Patch code only after the packet still makes sense.
3. Preserve beat order, focus winners, camera plan, pacing plan, object ids, symbol ids, and payoff frame.
4. Do not fix one overlap by shrinking the whole scene if only one label needs a local move.
5. Do not remove holds, anchors, or final payoff elements to make the render shorter.
6. Rerender the affected scene and re-review.

## Smell Test

A strong packet should pass these questions:

- Is there one organizing insight?
- Does the first 15-30 seconds pose a concrete problem or tension?
- Does the animation show before it tells?
- Is every motion load-bearing?
- Are colors semantic and consistent?
- Is the focal point unmistakable in every beat?
- Does pacing vary instead of running like a metronome?
- Is a misconception explicitly guarded against?
- Does the final frame land the opening promise?
- Is there one memorable visual idea a viewer could describe later?
