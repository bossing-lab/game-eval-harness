# Bossing Lab — Autonomous 3D Game Engineering Evaluation Harness

Deterministic verification specifications and automated regression checklists for evaluating long-horizon AI engineering agents on Unreal Engine 5 and Unity game development loops.

## Focus Areas

1. **Multi-Stage Level Synthesis (UE5)**
   - Greybox-to-setpiece assembly under explicit spatial clearance constraints
   - Multi-camera / 3D-to-sidescroller transition integrity
   - Blueprint/C++ scene orchestration and asset reference validation

2. **Physics-Driven Combat & 3C Systems**
   - Melee combat state-machine invariants (no animation/input deadlocks)
   - Hitbox/damage consistency across grazing and high-velocity collisions
   - Destructible environment and physics-constraint stability

3. **Deterministic Build & Playtest Verification**
   - Automated headless compilation and smoke-test execution
   - Save-slot isolation and persistence regression checks
   - Automated frame/video capture telemetry for cross-subsystem failure diagnosis

## Why This Harness Exists

Long-horizon game engineering tasks span C++/C# code, spatial geometry, editor/asset state, and runtime physics simultaneously. Our internal harness compiles, runs, and scores multi-step agent outputs automatically so cross-subsystem regressions are surfaced with structured failure traces.

## Contact

- Website: https://lab.bossingchentest.top
- Email: founder@bossingchentest.top
