# Sustainability-Aware xv6 Kernel

Academic team extension of the MIT xv6 x86 teaching operating system. The project models five environmental zones, exposes environmental state through new system calls, records per-process energy ticks, and changes scheduling behaviour when pollution becomes critical.

## Added capabilities

- `update_env`, `get_env`, `set_zone`, and `get_energy` system calls;
- zone-aware pollution state and process association;
- per-process energy accounting;
- scheduler throttling with mitigation-process exemptions;
- `sensor`, `monitor`, `mitigator`, `env_test`, and `energy_test` programs.

See `SUBMISSION_DOCUMENTATION.md` for the detailed design and demonstration sequence.

## Attribution

The project work was contributed by Nolan Roest and GitHub contributor `prananchh` on top of MIT xv6. The upstream MIT license is retained. Generated emulator/build outputs are excluded from this clean source snapshot.
