# ArgentOS Core

ArgentOS Core is the public, operator-first foundation of **ArgentOS**, the operating system for personal AI.

This repository is currently a **holder repo** while the Core codebase is being split, hardened, and prepared for public release. As of **March 17, 2026**, the production implementation still lives inside the main ArgentOS codebase. This repo exists so we can publish the Core boundary, explain what belongs here, and give the website a stable destination before the full source drop.

## Status

- Public placeholder repo
- Full Core source is not published here yet
- Core/public-safe boundary is actively being extracted from the broader ArgentOS system
- This repository is intended to become the canonical public home for ArgentOS Core once that split is complete

## What ArgentOS Core Is

ArgentOS Core is the part of ArgentOS that creates the immediate magic for a single operator:

- chat-first personal AI interaction
- visual presence and voice
- persistent memory and recall
- task and project execution
- canvas/docs as working surfaces
- browser and terminal action
- personal knowledge lookup
- messaging and session continuity

In practical terms, Core is the user-facing product surface for founders, owner-operators, power users, and small teams who want a serious personal AI operating environment without the full business governance layer.

## Why The Split Exists

ArgentOS has grown beyond a single product surface. Today it contains three different layers:

### Core

The public product layer that should feel magical immediately for one operator.

### Business

The organizational layer: governance, approvals, workforce orchestration, policy, licensing, and admin-heavy control surfaces.

### Shared

The underlying runtime, storage, gateway, model, and security infrastructure that powers both Core and Business.

This repository is about making the **Core** boundary explicit instead of shipping the entire internal system as one undifferentiated monorepo.

## What Core Entails

The first public Core cut is centered around the operator experience. That includes:

### Core product capabilities

- chat and session flow
- avatar / presence / TTS
- persistent memory and memory timeline
- tasks and personal project interaction
- docs, canvas, and lightweight workspace surfaces
- browser and web interaction
- terminal and code-editing workflows
- basic knowledge search and library access
- messaging/channel continuity

### Core dashboard experience

- chat-first shell
- avatar / AEVP / presence zone
- task and project interaction
- session drawer
- canvas and document panels
- widgets
- memory console
- day-to-day operator settings such as models, providers, channels, alignment docs, TTS, and basic service-key setup

### Representative Core tool surface

- `browser`
- `memory_recall`
- `memory_timeline`
- `tasks`
- `doc_panel`
- `sessions_send`
- `sessions_spawn`
- `tts`
- `visual_presence`
- `web_search`
- `web_fetch`
- `terminal`

## What Is Explicitly Not Part Of First-Core

The first public Core release is intentionally not the entire ArgentOS stack.

### Business-blocked surfaces

- intent hierarchy and simulation gates
- jobs and workforce orchestration
- approvals and business review flows
- marketplace and onboarding-pack surfaces
- licensing and org-level control planes

### Admin-heavy or hold-for-later surfaces

- infrastructure/deploy tools
- telephony and email ops tooling
- service-key policy and grant governance
- monitoring/alerting utilities not needed for first-user adoption

### Mixed areas still being extracted

Some parts of the current ArgentOS codebase still contain both Core and Business logic in the same files. Those will be split before code is published here, especially:

- dashboard shell hotspots
- settings/admin hotspots
- mixed API route groups

## What Happens Before Code Lands Here

Before the full source is published into this repo, the split work needs to finish in the main ArgentOS codebase:

1. define and lock the public-safe Core surface
2. extract mixed Core/Business hotspots
3. stage the Core repo cleanly
4. review what is safe and intentional to publish
5. move the Core source here as its own public codebase

Until then, this repository is documentation-first by design.

## Contribution

### Right now

Code contributions are effectively paused here until the Core source is published. The useful contributions at this stage are:

- opening issues about Core scope and expectations
- suggesting improvements to the boundary, packaging, and launch positioning
- proposing documentation changes
- flagging places where the public Core story is unclear

### Once the codebase lands

This repo will accept normal code contributions. The expected baseline will be:

- keep PRs focused
- explain what changed and why
- run build, lint, and tests before opening a PR
- prefer changes that strengthen the Core operator experience without reintroducing Business-only surface area

AI-assisted PRs will be welcome, with the same standard as the main ArgentOS project: transparency, clear testing notes, and author accountability for the final code.

## Relationship To ArgentOS

ArgentOS Core is not a different vision from ArgentOS. It is the public, operator-first slice of the same system.

- **ArgentOS** remains the broader platform vision
- **ArgentOS Core** is the public product boundary being prepared for release
- **Business** and deeply mixed internal surfaces remain private until they have a deliberate product and packaging strategy

## Follow Along

- Website: [argentos.ai](https://argentos.ai)
- Main project: [ArgentAIOS/argentos](https://github.com/ArgentAIOS/argentos)

If you are landing here from the website: this is the right repo, but the actual Core source has not been published yet. That is the current state of the split on **March 17, 2026**.

