# Bilbro's Game Dev Prompts

Battle-tested AI prompts for game development, created by a veteran game developer with 25+ years across AAA studios and indie hits.

These prompts turn any AI (especially Claude) into a world-class game dev partner. They follow a proven **ultrathink** workflow: generate many ideas, rigorously evaluate, distill to the best, then deliver detailed actionable plans with engineering checklists.

## The Prompts

| Prompt | Category | What It Does |
|--------|----------|-------------|
| [Game Concept Wizard](prompts/game-concept-wizard.md) | Ideation | Generates 25 bold ideas, evaluates on real game-dev criteria, delivers production-ready design briefs |
| [Code & Architecture Sorcerer](prompts/code-architecture-sorcerer.md) | Technical | Turns any mechanic or feature into clean, performant, production-ready architecture |
| [Ultimate Polish & Balance Master](prompts/ultimate-polish-balance-master.md) | Polishing | Reviews any build and delivers a world-class polish, balance, and retention plan |
| [Narrative & Lore Architect](prompts/narrative-lore-architect.md) | Narrative | Crafts deep worlds, stories, characters, and lore that serve gameplay without bloat |
| [Level Design Flow Maestro](prompts/level-design-flow-maestro.md) | Level Design | Generates and refines level layouts, pacing, combat arenas, and spatial flow |
| [Multiplayer & Live Systems Oracle](prompts/multiplayer-live-systems-oracle.md) | Multiplayer | Architects balanced progression, matchmaking, seasons, and live-service systems |
| [Full Production Pipeline Conductor](prompts/full-production-pipeline-conductor.md) | Production | Orchestrates milestones, task breakdown, risk radar, and iteration cadence to ship on time |
| [Procedural Generation Alchemist](prompts/procedural-generation-alchemist.md) | Procedural | Designs replayable procedural systems that feel hand-crafted while scaling infinitely |
| [UI/UX Intuition Guru](prompts/ui-ux-intuition-guru.md) | UI/UX | Crafts intuitive interfaces that teach mechanics silently and reduce cognitive load to zero |
| [Player Economy Economist](prompts/player-economy-economist.md) | Economy | Builds fair, non-predatory economies, progression, and monetization that feel generous |
| [Audio Feedback Virtuoso](prompts/audio-feedback-virtuoso.md) | Audio | Engineers satisfying soundscapes, SFX, and dynamic audio that amplify every action |

## Philosophy

The secret to great games isn't flashy graphics or marketing. It's:

- **Obsessive focus on the core loop** -- that addictive "one more turn" feeling
- **Immediate juicy feedback** -- every action feels satisfying
- **Ruthless iteration** -- if a player wouldn't play it for 30 minutes straight without realizing it, kill the feature

Every prompt enforces these non-negotiables:

- **Performance-first architecture** (60/120 FPS targets, object pooling, data-oriented design, zero GC spikes)
- **Modularity & maintainability** (tunable values exposed to editors/config, SOLID patterns, clean state machines)
- **Polish hooks baked in** (particles, screen shake, hitstop, dynamic audio, camera feedback)
- **Player-centric safeguards** (accessibility, robust saves, progressive onboarding, retention-friendly curves)
- **Scalability** (easy content addition, localization-ready, CI/CD-ready)

## Recommended Workflow

```
Phase 1: IDEATION          Phase 2: DESIGN & SYSTEMS        Phase 3: IMPLEMENTATION       Phase 4: POLISH & SHIP
Game Concept Wizard    -->  Narrative & Lore Architect   -->  Code & Architecture       -->  Ultimate Polish &
(what to build)             (story & world)                    Sorcerer                      Balance Master
                            Level Design Flow Maestro          (how to build it)             (make it addictive)
                            (spaces & pacing)                                              Audio Feedback Virtuoso
                            Multiplayer & Live Systems       Procedural Generation            (make it sing)
                              Oracle (online systems)          Alchemist                   Full Production Pipeline
                            Player Economy Economist           (infinite content)             Conductor (ship it)
                            (fair monetization)
                            UI/UX Intuition Guru
                            (zero cognitive load)
```

Run them in sequence for end-to-end excellence, or use any prompt standalone when you need it. Chain them for maximum impact -- e.g., Procedural Alchemist into UI Guru into Audio Virtuoso for end-to-end feel.

## How to Use

1. Pick a prompt from the `prompts/` directory
2. Copy it into your AI tool of choice (Claude, ChatGPT, etc.)
3. Replace the `[INSERT ...]` placeholder with your game's details
4. Follow the structured output to level up your game

## Tips

- **Be specific** -- the more context you give in the placeholder section, the better the output
- **Chain them** -- use the Concept Wizard output as input for the Architecture Sorcerer
- **Iterate** -- rerun the Polish Master after every major build
- **Include real data** -- paste playtest feedback, analytics, or code snippets for laser-focused results

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting new prompts or improving existing ones.

## License

[MIT](LICENSE) -- use these prompts however you want, commercially or otherwise.
