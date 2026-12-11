# Graph Report - genjutsu  (2026-12-11)

## Corpus Check
- 208 files · ~215,041 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 37 file(s) not represented in the graph (top: .csv 35, (none) 2)

## Summary
- 2185 nodes · 2921 edges · 209 communities (128 shown, 81 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 29 edges (avg confidence: 0.79)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `a22540b6`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- audit.py
- test_eval_runs.py
- Decorative filler
- check-workflows.mjs
- graders_of
- UI/UX Pro Max - Design Intelligence
- eval-runs.py
- design_system.py
- build
- SuiteTest
- Compose Graphics
- release.yml
- discover_roots
- Pipeline
- GSAP Plugins
- Enter/Exit Recipes
- Hooks
- Scene Setup Reference
- Paint - The Master Painter
- SwiftUI Gestures deep-dive
- ValidateSkillsTest
- pathlib
- Browser Support Tables
- ScrollTrigger
- GSAP Core API
- review.js
- CSS Native - Zero-Dependency Animations & Visual Techniques
- Shaders Reference
- DesignSystemGenerator
- Material 3 Expressive: Deep-Dive
- Compose Motion - Sub-skill
- CMP Platform Quirks
- SwiftUI Motion
- check-evals.py
- Designer Reference Profiles
- attributes
- ShowcaseSectionTest
- Compose Multiplatform
- GSAP - Animation Engine
- Pipeline
- Canvas Generative
- GSAP Timeline
- refine.js
- SwiftUI Graphics
- core.py
- attributes
- BM25
- test_core.py
- showcase-section.py
- checks.yml
- test-resolver.sh
- validate-skills.py
- Gestures in Compose
- Motion Principles
- PhaseAnimator + KeyframeAnimator deep-dive
- Three.js & React Three Fiber
- 2-pipeline-bug.yml
- 4-stale-version.yml
- run_check
- TextSurface
- Desktop Principles
- Mobile Principles
- build.js
- Recipes by use case
- README.md
- Framer Motion - Sub-skill
- Easing Guide
- Liquid Glass Deep Dive (iOS 26)
- ReadmeTest
- AGSL Recipes
- Orchestration
- Metal Shader Recipes
- Pre-Delivery Checklist (canonical — the only one)
- Quick Reference
- genjutsu evals
- verify-npx-install.sh
- Keyboard Patterns Deep Dive
- Canvas (SwiftUI Native Drawing)
- Changelog
- Contributing to genjutsu
- steps
- Canvas Generative (Compose)
- Recomposition and Animation
- Shared Element Transitions in Compose
- displayed_text_lines
- Design Audit
- Multi-Window Deep Dive
- Mobile Accessibility (deep-dive)
- Testing the genjutsu bundle on claude.ai
- CMP Interop - cross-platform native bridges
- Gestures Deep Dive
- Harvest
- verdict.js
- The platform contract
- v3.4.0 - 2026-09-08
- Upstream: ui-ux-pro-max
- RadialGradientBlobs
- Impeccable, inside bunshin
- Tells
- v4.0.0 - 2026-09-28
- check-skill-placeholders.sh
- Algorithms Reference
- Evidence: captures and tests without a dev server
- VERSIONS
- v4.2.0 - 2026-11-13
- validate_data.py
- contact_links
- check-no-verbatim.sh
- test-wait-for-release.sh
- v3.3.0 - 2026-07-31
- v3.1.0 - 2026-07-24
- v3.0.0 - 2026-04-26
- bunshin-escalates/case.yaml
- bunshin-steps-down/case.yaml
- saas-landing/case.yaml
- studio-landing/case.yaml
- swiftui-skip/case.yaml
- thesis-allows/case.yaml
- on
- test-shared-blocks.sh script
- .run_all
- research.js
- v4.1.4 - 2026-11-13
- v3.2.0 - 2026-07-31
- v2.0.0 - 2026-04-25
- v4.1.0 - 2026-09-30
- v3.6.0 - 2026-09-08
- v3.5.0 - 2026-09-08
- v3.0.2 - 2026-07-23
- genjutsu
- Examples
- check-shared-blocks.sh script
- test-check-version.sh script
- v4.2.1 - 2026-11-16
- v3.0.3 - 2026-07-23
- bunshin-escalates/fixture.sh
- bunshin-steps-down/fixture.sh
- saas-landing/fixture.sh
- studio-landing/fixture.sh
- swiftui-skip/fixture.sh
- thesis-allows/fixture.sh

## God Nodes (most connected - your core abstractions)
1. `SuiteTest` - 34 edges
2. `build()` - 33 edges
3. `audit_it()` - 23 edges
4. `ValidateSkillsTest` - 21 edges
5. `Changelog` - 21 edges
6. `graders_of()` - 20 edges
7. `ShowcaseSectionTest` - 19 edges
8. `run()` - 18 edges
9. `Compose Multiplatform` - 18 edges
10. `DeltaTest` - 17 edges

## Surprising Connections (you probably didn't know these)
- `Changed` --references--> `hex_to_ansi()`  [INFERRED]
  CHANGELOG.md → skills/_jutsu/ui-ux-pro-max/scripts/design_system.py
- `7. CLONES - the pages, in parallel` --references--> `shoot()`  [INFERRED]
  skills/bunshin/SKILL.md → skills/_jutsu/orchestration/scripts/shoot.mjs
- `Prerequisites` --references--> `hex_to_ansi()`  [INFERRED]
  skills/_jutsu/ui-ux-pro-max/SKILL.md → skills/_jutsu/ui-ux-pro-max/scripts/design_system.py
- `Notes` --references--> `safe_slug()`  [INFERRED]
  skills/_jutsu/ui-ux-pro-max/UPSTREAM.md → skills/_jutsu/ui-ux-pro-max/scripts/design_system.py
- `main()` --calls--> `briefs()`  [EXTRACTED]
  scripts/check-workflows.mjs → skills/_jutsu/orchestration/scripts/brief.mjs

## Import Cycles
- None detected.

## Communities (209 total, 81 thin omitted)

### Community 0 - "audit.py"
Cohesion: 0.06
Nodes (37): _alpha(), _attr_values(), collect_durations(), collect_fonts(), _css_blocks(), decls(), _cta_intent(), cta_labels() (+29 more)

### Community 1 - "test_eval_runs.py"
Cohesion: 0.12
Nodes (14): Base, case(), CollectTest, DeltaTest, doc(), GuardsTest, InspectTest, passing_suite() (+6 more)

### Community 2 - "Decorative filler"
Cohesion: 0.04
Nodes (47): Bento with an empty cell, Blurred blobs, Decorative filler, Decorative grids and crosshairs, Decorative status dots, Display face by reflex, Fake build status, Fake heritage (+39 more)

### Community 3 - "check-workflows.mjs"
Cohesion: 0.07
Nodes (30): checkBody(), checkMeta(), checkTemplate(), EM_DASH, fake(), FIXTURES, HOOKS, loadFixtures() (+22 more)

### Community 4 - "graders_of"
Cohesion: 0.09
Nodes (12): BunshinEscalatesTest, BunshinStepsDownTest, graders_of(), prompt_body(), regex_of(), RoutingTest, runner_glob(), SwiftUISkipTest (+4 more)

### Community 5 - "UI/UX Pro Max - Design Intelligence"
Cohesion: 0.05
Nodes (40): 1. Accessibility (CRITICAL), 2. Touch & Interaction (CRITICAL), 3. Performance (HIGH), 4. Layout & Responsive (HIGH), 5. Typography & Color (MEDIUM), 6. Animation (MEDIUM), 7. Style Selection (MEDIUM), 8. Charts & Data (LOW) (+32 more)

### Community 6 - "eval-runs.py"
Cohesion: 0.11
Nodes (26): all_pass(), arm_stats(), build_parser(), Case, cmd_collect(), cmd_delta(), cmd_inspect(), cmd_tells() (+18 more)

### Community 7 - "design_system.py"
Cohesion: 0.07
Nodes (16): ansi_ljust(), _detect_page_type(), format_ascii_box(), format_markdown(), format_master_md(), format_page_override_md(), generate_design_system(), _generate_intelligent_overrides() (+8 more)

### Community 8 - "build"
Cohesion: 0.09
Nodes (9): audit_it(), build(), CheckMechanics, EmDashSpellings, EveryCheckCanFire, MarkupSurface, NotApplicableIsNotAPass, StructuralTells (+1 more)

### Community 10 - "Compose Graphics"
Cohesion: 0.06
Nodes (30): 1. Expressive Everywhere, 2. RuntimeShader Without API Gate, 3. Canvas Reading State Directly Each Frame, 4. Chaining 4 AGSL Shaders in Series, 5. Allocating in DrawScope, Anti-Patterns, Canvas API, Compose Graphics (+22 more)

### Community 11 - "release.yml"
Cohesion: 0.07
Nodes (25): uses, SITE_DEPLOY_HOOK, jobs, checks, release, name, on, push (+17 more)

### Community 12 - "discover_roots"
Cohesion: 0.12
Nodes (10): discover_roots(), _inventory_values(), run_inventory(), walk(), DesignInventory, DurationInventory, OutputShape, RootDiscovery (+2 more)

### Community 13 - "Pipeline"
Cohesion: 0.07
Nodes (27): 0. READ - the project, the brief, the host, 10. REFINE - the loop, 11. SEAL - document, audit, report, 1. SUMMON - the first gate, 2. HARVEST - the real material, 3. RESEARCH - four clones, then a synthesis, 4. DIRECTION - the second gate, 5. MATERIAL - by evidence, not by reflex (+19 more)

### Community 14 - "GSAP Plugins"
Cohesion: 0.07
Nodes (25): autoSplit + onSplit (v3.13+), Convert primitives to path, DrawSVG, DrawSVG pitfall, findShapeIndex, Flip, Flip pitfall, Full-page section transitions (+17 more)

### Community 15 - "Enter/Exit Recipes"
Cohesion: 0.07
Nodes (26): 1. Kowalski Style (Minimal), 2. Krehel Style (Material), 3. Jhey Style (Playful), 4. Snappy Style, 5. Cinematic Style, CSS, CSS, CSS (+18 more)

### Community 16 - "Hooks"
Cohesion: 0.08
Nodes (25): animate (standalone), AnimatePresence - Props, Animation, Drag, Ease presets, Framer Motion - API Reference, Gesture props, Hooks (+17 more)

### Community 17 - "Scene Setup Reference"
Cohesion: 0.08
Nodes (25): Adaptive performance, Animated Camera (smooth transitions), Camera Configurations, Controls, Dramatic (high contrast, noir), Fill parent container, Lighting Rigs, Loading Models (+17 more)

### Community 18 - "Paint - The Master Painter"
Cohesion: 0.08
Nodes (25): Checked here, with evidence, Existing Project Protocol, Interaction Thesis, Iron Rules, Light scope - the one shortened path, MASTER.md, Paint - The Master Painter, /paint vs /cast (+17 more)

### Community 19 - "SwiftUI Gestures deep-dive"
Cohesion: 0.08
Nodes (24): Common patterns, Composition operators, Conflict resolution patterns, Double-tap-to-zoom, DragGesture, `.exclusively(before:)` - one OR the other, Gesture types reference, GestureMask + simultaneousGesture (+16 more)

### Community 21 - "pathlib"
Cohesion: 0.13
Nodes (3): run(), without_dial_labels(), ParserTest

### Community 22 - "Browser Support Tables"
Cohesion: 0.08
Nodes (23): Accessibility Checklist, Anchor Positioning, Browser Support Tables, Container Queries, Container Queries, CSS Anchor Positioning, Fallback Patterns, `interpolate-size` / `calc-size()` - animating to `height: auto` (+15 more)

### Community 23 - "ScrollTrigger"
Cohesion: 0.08
Nodes (22): Basic syntax, Callbacks, Cleanup (React), containerAnimation, markers, matchMedia, On a timeline, On a tween (+14 more)

### Community 24 - "GSAP Core API"
Cohesion: 0.09
Nodes (21): Animatable CSS Properties, Controlling a Tween, Easing, GSAP Core API, gsap.defaults(vars), gsap.from(targets, vars), gsap.fromTo(targets, fromVars, toVars), gsap.quickSetter(target, prop, unit) (+13 more)

### Community 25 - "review.js"
Cohesion: 0.09
Nodes (21): DISPOSITION, FINDING, FINDINGS, finish, FINISH_IMPECCABLE, FINISH_PLAIN, inline, lensCall() (+13 more)

### Community 26 - "CSS Native - Zero-Dependency Animations & Visual Techniques"
Cohesion: 0.09
Nodes (21): Advanced Visual Techniques, Anchor Positioning, animation-range, backdrop-filter, clip-path Transitions, conic-gradient Effects, Container Queries + Contextual Animations, Cross-Document (MPA) (+13 more)

### Community 27 - "Shaders Reference"
Cohesion: 0.09
Nodes (21): Basic pattern with uniforms, Common Utility Functions, Displacement, Distortion (heat haze, underwater), Drei's shaderMaterial helper, FBM (Fractal Brownian Motion), Fresnel Effect, Gradient Mapping (+13 more)

### Community 28 - "DesignSystemGenerator"
Cohesion: 0.13
Nodes (3): DesignSystemGenerator, _resolve_dial(), TestReasoningMatch

### Community 29 - "Material 3 Expressive: Deep-Dive"
Cohesion: 0.10
Nodes (20): 1. Expressive on Every Button, 2. Expressive on Sub-100ms Interactions, 3. Mixing Spatial Spec on Effects (and vice versa), 4. Stagger on Exit, Anti-Patterns Specific to Expressive, Choreography Patterns, Code Example: Hero Card with Full Choreography, Coordinated Exit (+12 more)

### Community 30 - "Compose Motion - Sub-skill"
Cohesion: 0.10
Nodes (20): 1. Animating layout size instead of transform, 2. `LaunchedEffect(true)` / `LaunchedEffect(Unit)` with hidden inputs, 3. Forgetting `key` in a `LazyColumn` with item animations, 4. Nesting `AnimatedContent` inside scrolling list items, `Animatable` - Manual Control, `animate*AsState` - The Bread and Butter, `AnimatedContent` - State-Driven Layout Swap, `AnimatedVisibility` - Mount / Unmount with Anim (+12 more)

### Community 31 - "CMP Platform Quirks"
Cohesion: 0.10
Nodes (20): AGSL shaders (advanced), Build / packaging, CMP Platform Quirks, Common errors, Compose 1.7 SharedTransitionLayout, Desktop window resizing, Hardware keyboard (Desktop), Inputs (+12 more)

### Community 32 - "SwiftUI Motion"
Cohesion: 0.10
Nodes (20): 1. Deprecated `.animation` form (no value binding), 2. Animating frame size directly, 3. Scale to 0 (the vanish-into-nothing trap), 4. `withAnimation` inside `body`, A row or card opens a screen: the system zoom transition (iOS 18+), Animatable / @Animatable, Animation API decision tree, Anti-Patterns (BAD / GOOD) (+12 more)

### Community 33 - "check-evals.py"
Cohesion: 0.24
Nodes (14): case_dirs(), check_case_yaml(), check_grader(), check_prompt(), check_suite(), compile_js_regex(), load_grader(), main() (+6 more)

### Community 34 - "Designer Reference Profiles"
Cohesion: 0.10
Nodes (19): Designer Reference Profiles, Emil Kowalski, How to Read the Table, Jakub Krehel, Jhey Tompkins, Key Principle, Key Principle, Key Principle (+11 more)

### Community 35 - "attributes"
Cohesion: 0.11
Nodes (18): description, label, options, placeholder, render, value, body, attributes (+10 more)

### Community 37 - "Compose Multiplatform"
Cohesion: 0.11
Nodes (18): Android entry point, Animation cross-platform, Anti-Patterns, CMP version notes, Compose Multiplatform, Embedding SwiftUI/UIKit inside a Compose iOS view (the reverse direction), `expect`/`actual` for composables, `expect`/`actual` pattern (+10 more)

### Community 38 - "GSAP - Animation Engine"
Cohesion: 0.11
Nodes (18): 1. Ease on containerAnimation, 2. ScrollTrigger on a child tween in a timeline, 3. setState in onUpdate, 4. immediateRender on from() in a timeline, 5. Animating non-transform properties, Basic Pin + Scrub, Batch for mass reveal, Core Patterns (+10 more)

### Community 39 - "Pipeline"
Cohesion: 0.11
Nodes (17): 1. SCAN - Detect the stack, 2. DISCOVER - Understand the intent (when needed), 3. SCOPE - Evaluate the request, 4. THESIS - One sentence before coding, 5. LOAD - Load the relevant sub-skills, 6. IMPLEMENT - Code while respecting the loaded principles, 7. AUDIT - Verification before delivery, Cast - The Illusionist (+9 more)

### Community 40 - "Canvas Generative"
Cohesion: 0.11
Nodes (17): 1. Never clearRect every frame for trail effects, 2. Never getImageData in the animation loop, 3. Always respect DPR for sharpness, 4. Never allocate in the hot loop, Animation Loop (RAF), Canvas 2D Setup, Canvas Generative, Do Not (+9 more)

### Community 41 - "GSAP Timeline"
Cohesion: 0.11
Nodes (17): Absolute values, .add() method, Clean kill in React, Common patterns, Controlling the Timeline, Creation, defaults on Timeline, GSAP Timeline (+9 more)

### Community 42 - "refine.js"
Cohesion: 0.15
Nodes (17): CACHES, copyDir(), done, EXCLUDE, isolatedBuild(), KEYS, meta, notDone (+9 more)

### Community 43 - "SwiftUI Graphics"
Cohesion: 0.11
Nodes (17): 1. Stacked `.colorEffect` modifiers, 2. Canvas redrawn on every state change, 3. Hardcoded color values inside shader, 4. `.glassEffect` everywhere, Anti-Patterns, Canvas (SwiftUI Native Drawing), Decision Tree: Which API?, Liquid Glass (iOS 26) (+9 more)

### Community 44 - "core.py"
Cohesion: 0.16
Nodes (7): _domain_keywords(), _get_bm25(), _load_csv(), _load_product_keywords(), _search_csv(), search_stack(), _suggest_terms()

### Community 45 - "attributes"
Cohesion: 0.12
Nodes (16): description, label, options, placeholder, value, body, attributes, id (+8 more)

### Community 46 - "BM25"
Cohesion: 0.18
Nodes (3): BM25, _normalize(), TestTokenizer

### Community 47 - "test_core.py"
Cohesion: 0.18
Nodes (4): detect_domain(), search(), TestDomainDetection, TestSearchDomains

### Community 48 - "showcase-section.py"
Cohesion: 0.24
Nodes (8): main(), build(), count_tells(), Fail, main(), parse_case(), shown(), write_region()

### Community 49 - "checks.yml"
Cohesion: 0.16
Nodes (10): name, check-dashes.sh script, check-denylist.sh script, json_field(), check-version.sh script, expect(), repo(), test-check-dashes.sh script (+2 more)

### Community 50 - "test-resolver.sh"
Cohesion: 0.25
Nodes (15): check(), check_grep(), extract(), GENJUTSU_CLAUDE_AI_ROOT, mkbundle(), mkjutsu(), mkplugin(), mkuiux() (+7 more)

### Community 51 - "validate-skills.py"
Cohesion: 0.25
Nodes (9): check(), check_internal(), check_references(), is_module(), main(), orchestrators(), parse_block(), parse_keys() (+1 more)

### Community 52 - "Gestures in Compose"
Cohesion: 0.12
Nodes (15): Common Patterns, Conflict Resolution Patterns, Custom Gesture Detector with `awaitPointerEventScope`, Fling and Decay, Gestures in Compose, Modifier-Based Gestures (the simple path), `NestedScrollConnection`, Pinch-to-zoom image (+7 more)

### Community 53 - "Motion Principles"
Cohesion: 0.12
Nodes (15): 1. Never animate width/height/top/left, 2. Never scale to 0, 3. Never ease-in on an entry, 4. Never exceed 500ms on a UI interaction, 5. Never skip prefers-reduced-motion, Accessibility (Non-Negotiable), Easing Cheat Sheet, Motion Principles (+7 more)

### Community 54 - "PhaseAnimator + KeyframeAnimator deep-dive"
Cohesion: 0.12
Nodes (15): Anatomy, Anatomy, Combining Phase + Keyframe, Full example: custom loader with parallel tracks, Full example: success state with 4 phases, Gotchas, iOS 17+ Custom Animation protocol (brief), KeyframeAnimator deep-dive (+7 more)

### Community 55 - "Three.js & React Three Fiber"
Cohesion: 0.12
Nodes (15): 1. Never setState in useFrame, 2. Never allocate in the render loop, 3. Never forget dispose (memory leak), 4. Never re-render the Canvas parent, 5. Never load assets without Suspense, Do Not, Drei Essentials, Performance Patterns (+7 more)

### Community 56 - "2-pipeline-bug.yml"
Cohesion: 0.13
Nodes (14): description, label, options, placeholder, body, attributes, id, type (+6 more)

### Community 57 - "4-stale-version.yml"
Cohesion: 0.13
Nodes (14): description, label, placeholder, value, body, attributes, id, type (+6 more)

### Community 58 - "run_check"
Cohesion: 0.24
Nodes (9): as_markdown(), Check, _evidence(), main(), Result, run_check(), select_checks(), SurfaceDispatch (+1 more)

### Community 60 - "Desktop Principles"
Cohesion: 0.13
Nodes (14): 1. Hiding navigation behind a hamburger on desktop, 2. No keyboard shortcuts for primary actions, 3. Removing focus rings without an alternative, Anti-Patterns (BAD / GOOD), Desktop Principles, Focus Management, Hover States Are Mandatory, Information Density (+6 more)

### Community 61 - "Mobile Principles"
Cohesion: 0.13
Nodes (14): 1. Hover as the only reveal, 2. Sub-minimum touch targets, 3. Ignoring safe area insets, Anti-Patterns (BAD / GOOD), Mobile Gestures (canonical patterns), Mobile Performance Budgets, Mobile Principles, No-Hover Doctrine (+6 more)

### Community 62 - "build.js"
Cohesion: 0.17
Nodes (14): CACHES, copyDir(), EXCLUDE, failed, isolatedBuild(), KEYS, meta, q() (+6 more)

### Community 63 - "Recipes by use case"
Cohesion: 0.13
Nodes (14): Bouncy reveal (use sparingly), Custom Animation API (iOS 17+), Drag follow (gesture in flight), Gotchas, Hero / page transition, Loading shimmer / breathing pulse, Preset reference (iOS 17+), Recipes by use case (+6 more)

### Community 64 - "README.md"
Cohesion: 0.16
Nodes (7): Credits, Feedback and contributing, How it works, Install, License, Three scales, What is tested and what is not

### Community 65 - "Framer Motion - Sub-skill"
Cohesion: 0.14
Nodes (13): AnimatePresence - Exit animations, Do Not, Do not forget the unique key on AnimatePresence, Do not setState in callbacks without a guard, Do not use layout animation without a stable key, Do not use motion with styled-components / Emotion without `isValidProp` (v13+), Do not wrap an already animated component with motion.div, Framer Motion - Sub-skill (+5 more)

### Community 66 - "Easing Guide"
Cohesion: 0.14
Nodes (13): Built-in Keywords, Common cubic-bezier Recipes, CSS Easings, CSS linear() Function, Custom Ease, Decision Matrix: Which Easing When?, Easing Guide, Framer Motion Springs (+5 more)

### Community 67 - "Liquid Glass Deep Dive (iOS 26)"
Cohesion: 0.14
Nodes (13): Basic API, Glass inside `LazyVStack` rows compounds cost, Glass on glass nests poorly, Glass over solid backgrounds is invisible, Gotchas, iOS <26 Fallback Patterns, Liquid Glass Deep Dive (iOS 26), Recipe: Glass Card Morphing (+5 more)

### Community 69 - "AGSL Recipes"
Cohesion: 0.15
Nodes (12): 1. Touch Ripple, 2. Holographic Gradient, 3. Glow Halo, 4. Distortion / Heat Haze, 5. Glassmorphism / Liquid Glass, 6. Holographic Foil (Tilt Shimmer), 7. Noise Overlay / Film Grain, AGSL Recipes (+4 more)

### Community 70 - "Orchestration"
Cohesion: 0.15
Nodes (12): Cost, honestly, Isolated builds, Orchestration, Ownership, Red flags, The brief every clone gets, The evidence packet, The five templates (+4 more)

### Community 71 - "Metal Shader Recipes"
Cohesion: 0.15
Nodes (12): 1. Ripple Touch, 2. Holographic Gradient, 3. CRT Scanlines + Chromatic Aberration, 4. Glow Halo, 5. Distortion / Heat Haze, 6. Particle Emitter (Canvas + TimelineView), 7. Noise Overlay (Film Grain), A. Single shader with multiple ops (best perf) (+4 more)

### Community 72 - "Pre-Delivery Checklist (canonical — the only one)"
Cohesion: 0.15
Nodes (12): Accessibility, Common Rules for Professional UI + Pre-Delivery Checklist, Icons & Visual Elements, Interaction, Interaction (App), Layout, Layout & Spacing, Light/Dark Mode (+4 more)

### Community 73 - "Quick Reference"
Cohesion: 0.15
Nodes (12): 10. Charts & Data (LOW), 1. Accessibility (CRITICAL), 2. Touch & Interaction (CRITICAL), 3. Performance (HIGH), 4. Style Selection (HIGH), 5. Layout & Responsive (HIGH), 6. Typography & Color (MEDIUM), 7. Animation (MEDIUM) (+4 more)

### Community 74 - "genjutsu evals"
Cohesion: 0.17
Nodes (12): 1. Smoke test, 2. Fallback: run from a copy outside $HOME, 3. Full suite, 4. Reading the delta, 5. When the gate fails, 6. Bonus: against taste-skill, 7. Showcase inputs, Cost: read this first (+4 more)

### Community 75 - "verify-npx-install.sh"
Cohesion: 0.41
Nodes (10): check(), check_skill_base(), finish(), iso(), lock_digest(), run_live(), run_local(), verify-npx-install.sh script (+2 more)

### Community 76 - "Keyboard Patterns Deep Dive"
Cohesion: 0.17
Nodes (11): App lifecycle, App-specific (creative apps), Canonical shortcuts by domain, Chord shortcuts (multi-step), Conflicts to avoid, Cross-platform detection, Discoverability, Editing (+3 more)

### Community 77 - "Canvas (SwiftUI Native Drawing)"
Cohesion: 0.17
Nodes (11): Animated Sine Wave, Animating with TimelineView, `Canvas` API Basics, Canvas (SwiftUI Native Drawing), Canvas vs Metal Shader, Gradient Mesh (moving anchors), Particle Trail (cursor-following), Performance (+3 more)

### Community 78 - "Changelog"
Cohesion: 0.18
Nodes (11): Changed, Changelog, Fixed, Fixed, Fixed, Fixed, v1.1.0 and earlier, v3.0.1 - 2026-07-18 (+3 more)

### Community 79 - "Contributing to genjutsu"
Cohesion: 0.18
Nodes (11): Contributing to genjutsu, Hosts, Installing from a checkout, Opening a pull request, Register, Repository layout, Running the checks, Security (+3 more)

### Community 80 - "steps"
Cohesion: 0.18
Nodes (11): runs-on, steps, jobs, checks, name, run, uses, with (+3 more)

### Community 81 - "Canvas Generative (Compose)"
Cohesion: 0.18
Nodes (10): Animation via `LaunchedEffect`, Animation via `rememberInfiniteTransition`, Canvas Generative (Compose), Foundation, Performance, Recipe: Flow Field, Recipe: L-System (Recursive Plant), Recipe: Mouse-Following Particle System (+2 more)

### Community 82 - "Recomposition and Animation"
Cohesion: 0.18
Nodes (10): Baseline Profiles, `derivedStateOf` for Derived Values, Diff: State Read in Composition vs Layout/Draw, `key()` in Lists with Animation, Layout Inspector (Recomposition Counts), Macrobenchmark for Frame Timing, Recomposition and Animation, Sources (+2 more)

### Community 83 - "Shared Element Transitions in Compose"
Cohesion: 0.18
Nodes (10): Bound Modifiers and `sharedBounds` Knobs, Compose Navigation Integration, Gotchas, Recipe 1 - Card to Detail, Recipe 2 - Image Hero, Recipe 3 - Tab Header Morph in `HorizontalPager`, `rememberSharedContentState` - Keys Discipline, Setup (+2 more)

### Community 84 - "displayed_text_lines"
Cohesion: 0.25
Nodes (3): displayed_text_lines(), _strip_expressions(), ComponentsAreNotVoid

### Community 85 - "Design Audit"
Cohesion: 0.18
Nodes (10): Compose (Android / Multiplatform), Critical (must fix before ship), Design Audit, Important (fix in current sprint), Nice-to-have (backlog), Output Format, Stack-specific audit, SwiftUI (iOS / macOS) (+2 more)

### Community 86 - "Multi-Window Deep Dive"
Cohesion: 0.18
Nodes (10): Companion / inspector windows, Compose Desktop multi-window, Document-based apps, Long-running secondary task, Multi-Window Deep Dive, Sources, State sharing patterns, SwiftUI multi-window (+2 more)

### Community 87 - "Mobile Accessibility (deep-dive)"
Cohesion: 0.18
Nodes (10): Contrast (WCAG 2.2 AA), Dynamic type / font scaling, Mobile Accessibility (deep-dive), Motor accommodations, Screen readers, Sources, TalkBack (Android Compose), Testing checklist (+2 more)

### Community 88 - "Testing the genjutsu bundle on claude.ai"
Cohesion: 0.20
Nodes (10): 1. Upload, 2. Smoke-test the mount (~30s), 3. Functional test - cast (enhance existing UI), 4. Functional test - paint (build from scratch), 5. Functional test - bunshin (steps down on claude.ai), 6. Resolution failure signals, 7. Log, Pass criteria (+2 more)

### Community 89 - "CMP Interop - cross-platform native bridges"
Cohesion: 0.20
Nodes (9): Android interop primitives, CMP Interop - cross-platform native bridges, Communication patterns (state shared between Compose and native), Desktop interop, iOS interop primitives, Recipe: Compose calling SwiftUI, Recipe: SwiftUI hosting Compose, Sources (+1 more)

### Community 90 - "Gestures Deep Dive"
Cohesion: 0.20
Nodes (9): Compose - Modifier-based gestures, Gesture conflicts and resolution, Gestures Deep Dive, Momentum and fling, Platform-specific gesture APIs, Pull-to-refresh canonical implementation, Sources, SwiftUI - Gesture composition (+1 more)

### Community 91 - "Harvest"
Cohesion: 0.20
Nodes (9): A current site, documents, a brief, A public social profile, logged out, Geometric cutouts from the real photograph, Grain, Harvest, Images, Material: harvest, images, type, See it before you use it (+1 more)

### Community 92 - "verdict.js"
Cohesion: 0.20
Nodes (8): FINISH_VERDICT, finishOpts, meta, OWNER_KEYS, REMAINING, ROUND, thunks, VERDICT

### Community 93 - "The platform contract"
Cohesion: 0.22
Nodes (9): Adding a new family, Detection has to be conservative, Hosts, Mechanical constraints, Removing a family, The platform contract, The wiring: eleven sites across three files, What a family must answer (+1 more)

### Community 94 - "v3.4.0 - 2026-09-08"
Cohesion: 0.25
Nodes (8): Added, Changed, Changed - Motion and Framer Motion, Fixed - claims that were wrong in the dangerous direction, Fixed - symbols that do not compile, Fixed - the pipeline, Notes, v3.4.0 - 2026-09-08

### Community 95 - "Upstream: ui-ux-pro-max"
Cohesion: 0.25
Nodes (6): Credits, Divergence as of 2026-09-08 (upstream is at v2.15.0), Re-syncing later, Upstream: ui-ux-pro-max, Vendored vs genjutsu-authored, What "v2.11.1" means, precisely

### Community 97 - "Impeccable, inside bunshin"
Cohesion: 0.25
Nodes (7): Finding it, Impeccable, inside bunshin, The direction round, the way bunshin runs it, The documenter, The finish reviewer, Who leads what, Without Impeccable

### Community 98 - "Tells"
Cohesion: 0.25
Nodes (7): How an entry is written, Platform coverage, Protocol, Tells, The four families, The rule: the thesis is the only authority, What the script sees, and what it does not

### Community 99 - "v4.0.0 - 2026-09-28"
Cohesion: 0.29
Nodes (7): Added, Changed, Fixed, Invoicing SaaS landing, Measured, Notes, v4.0.0 - 2026-09-28

### Community 100 - "check-skill-placeholders.sh"
Cohesion: 0.57
Nodes (6): copy(), expect(), mutate(), run_check(), self_test(), check-skill-placeholders.sh script

### Community 101 - "Algorithms Reference"
Cohesion: 0.29
Nodes (6): Algorithms Reference, Complete Flow Field, L-System Renderer, Lorenz Attractor, Particle System with Pool, Simplex Noise 2D/3D

### Community 102 - "Evidence: captures and tests without a dev server"
Cohesion: 0.29
Nodes (6): Evidence: captures and tests without a dev server, Functional tests, shoot.mjs, The standard shot list, Traps observed in the run this pipeline comes from, When the host has a browser tool instead

### Community 103 - "VERSIONS"
Cohesion: 0.29
Nodes (7): Android - Jetpack Compose, Apple, Compose Multiplatform and cross-platform UX, Orchestration, Tells - observed model behaviour, VERSIONS, Web - animation and 3D libraries, Web - CSS platform features

### Community 104 - "v4.2.0 - 2026-11-13"
Cohesion: 0.33
Nodes (6): Changed, Changed, on SwiftUI, Measured, on SwiftUI, Measured, on the web, v4.2.0 - 2026-11-13, What did not move, and what is not measured

### Community 105 - "validate_data.py"
Cohesion: 0.53
Nodes (3): _check_file(), main(), _read_rows()

### Community 106 - "contact_links"
Cohesion: 0.33
Nodes (5): blank_issues_enabled, contact_links, about, name, url

### Community 107 - "check-no-verbatim.sh"
Cohesion: 0.67
Nodes (5): expect(), mk_root(), run_check(), self_test(), check-no-verbatim.sh script

### Community 108 - "test-wait-for-release.sh"
Cohesion: 0.60
Nodes (5): check(), run_wait(), test-wait-for-release.sh script, start_server(), stop_server()

### Community 109 - "v3.3.0 - 2026-07-31"
Cohesion: 0.40
Nodes (5): Added, Changed, Fixed, Notes, v3.3.0 - 2026-07-31

### Community 110 - "v3.1.0 - 2026-07-24"
Cohesion: 0.40
Nodes (5): Added, Changed, Fixed, Security / hygiene, v3.1.0 - 2026-07-24

### Community 111 - "v3.0.0 - 2026-04-26"
Cohesion: 0.40
Nodes (5): Added, Migration guide, Notes, Renamed, v3.0.0 - 2026-04-26

### Community 112 - "bunshin-escalates/case.yaml"
Cohesion: 0.40
Nodes (4): context, scaffold_script, name, schema_version

### Community 113 - "bunshin-steps-down/case.yaml"
Cohesion: 0.40
Nodes (4): context, scaffold_script, name, schema_version

### Community 114 - "saas-landing/case.yaml"
Cohesion: 0.40
Nodes (4): context, scaffold_script, name, schema_version

### Community 115 - "studio-landing/case.yaml"
Cohesion: 0.40
Nodes (4): context, scaffold_script, name, schema_version

### Community 116 - "swiftui-skip/case.yaml"
Cohesion: 0.40
Nodes (4): context, scaffold_script, name, schema_version

### Community 117 - "thesis-allows/case.yaml"
Cohesion: 0.40
Nodes (4): context, scaffold_script, name, schema_version

### Community 118 - "on"
Cohesion: 0.40
Nodes (5): on, pull_request, push, workflow_call, branches

### Community 119 - "test-shared-blocks.sh script"
Cohesion: 0.70
Nodes (4): copy(), expect(), mutate(), test-shared-blocks.sh script

### Community 121 - "research.js"
Cohesion: 0.40
Nodes (4): DEFAULT_ANGLES, FINDINGS, found, meta

### Community 122 - "v4.1.4 - 2026-11-13"
Cohesion: 0.50
Nodes (4): Added, Changed, Fixed, v4.1.4 - 2026-11-13

### Community 123 - "v3.2.0 - 2026-07-31"
Cohesion: 0.50
Nodes (4): Added, Changed, Notes, v3.2.0 - 2026-07-31

### Community 124 - "v2.0.0 - 2026-04-25"
Cohesion: 0.50
Nodes (4): Added, Changed, Notes, v2.0.0 - 2026-04-25

### Community 125 - "v4.1.0 - 2026-09-30"
Cohesion: 0.50
Nodes (4): Added, Changed, Not covered yet, v4.1.0 - 2026-09-30

### Community 126 - "v3.6.0 - 2026-09-08"
Cohesion: 0.50
Nodes (4): Added, Changed, Fixed, v3.6.0 - 2026-09-08

### Community 127 - "v3.5.0 - 2026-09-08"
Cohesion: 0.50
Nodes (4): Added, Changed, Notes, v3.5.0 - 2026-09-08

### Community 128 - "v3.0.2 - 2026-07-23"
Cohesion: 0.50
Nodes (4): Changed, Fixed, Security, v3.0.2 - 2026-07-23

### Community 129 - "genjutsu"
Cohesion: 0.50
Nodes (3): genjutsu, Loading it, Picking the pipeline

### Community 130 - "Examples"
Cohesion: 0.50
Nodes (4): `bunshin` · Chef Ovatio: a private chef's seven-page site (Astro), `cast` · five demos on genjutsu.athevon.dev, Examples, `paint` · Nocturne: a planetarium's landing page (plain CSS)

### Community 131 - "check-shared-blocks.sh script"
Cohesion: 0.83
Nodes (3): extract(), extract_router(), check-shared-blocks.sh script

### Community 132 - "test-check-version.sh script"
Cohesion: 0.83
Nodes (3): expect(), fixture(), test-check-version.sh script

### Community 133 - "v4.2.1 - 2026-11-16"
Cohesion: 0.67
Nodes (3): Changed, Fixed, v4.2.1 - 2026-11-16

### Community 134 - "v3.0.3 - 2026-07-23"
Cohesion: 0.67
Nodes (3): Changed, Fixed, v3.0.3 - 2026-07-23

## Knowledge Gaps
- **1 isolated node(s):** `GENJUTSU_CLAUDE_AI_ROOT`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1348 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **81 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `hex_to_ansi()` connect `design_system.py` to `v3.5.0 - 2026-09-08`?**
  _High betweenness centrality (0.061) - this node is a cross-community bridge._
- **What connects `GENJUTSU_CLAUDE_AI_ROOT` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `audit.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06308610400682012 - nodes in this community are weakly interconnected._
- **Why does `Changelog` connect `Changelog` to `README.md`, `v3.0.2 - 2026-07-23`, `v4.0.0 - 2026-09-28`, `v4.2.1 - 2026-11-16`, `v3.0.3 - 2026-07-23`, `v4.1.4 - 2026-11-13`, `v4.2.0 - 2026-11-13`, `v3.3.0 - 2026-07-31`, `v3.1.0 - 2026-07-24`, `v3.0.0 - 2026-04-26`, `v3.6.0 - 2026-09-08`, `v3.2.0 - 2026-07-31`, `v2.0.0 - 2026-04-25`, `v4.1.0 - 2026-09-30`, `v3.4.0 - 2026-09-08`, `v3.5.0 - 2026-09-08`?**
  _High betweenness centrality (0.045) - this node is a cross-community bridge._
- **Should `test_eval_runs.py` be split into smaller, more focused modules?**
  _Cohesion score 0.1187980433263452 - nodes in this community are weakly interconnected._
- **Why does `Changed` connect `v3.5.0 - 2026-09-08` to `design_system.py`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Should `Decorative filler` be split into smaller, more focused modules?**
  _Cohesion score 0.041666666666666664 - nodes in this community are weakly interconnected._