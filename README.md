<div align="center">

<img src="docs/assets/xv6-sustainability-hero.svg" alt="Sustainability-Aware xv6 — terminal-green kernel telemetry banner" width="100%" />

# Sustainability-Aware xv6 Kernel

**What if an operating system treated environmental pressure as a scheduling input?**

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![xv6](https://img.shields.io/badge/xv6-x86-22C55E?style=for-the-badge)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white)
![Kernel](https://img.shields.io/badge/Kernel-policy_+_accounting-111827?style=for-the-badge)

![Status](https://img.shields.io/badge/status-academic_team_project-22C55E?style=flat-square)
![System calls](https://img.shields.io/badge/new_syscalls-4-0EA5E9?style=flat-square)
![Zones](https://img.shields.io/badge/environment_zones-5-8B5CF6?style=flat-square)
![Validation](https://img.shields.io/badge/validation-2_test_programs_%2B_live_demo-F59E0B?style=flat-square)
![License](https://img.shields.io/badge/upstream_license-MIT-22C55E?style=flat-square)

</div>

## Project idea

This academic team project extends MIT's xv6 x86 teaching kernel with a small sustainability policy model. The kernel owns environmental state for five zones, exposes that state to user space, charges processes for CPU-time ticks, and can throttle ordinary processes associated with a critically polluted zone while still allowing mitigation work to run.

The result is not an energy model for production hardware. It is a compact operating-systems experiment: environmental conditions become explicit kernel state and participate in a real scheduling decision.

## Added capabilities

| Capability | Kernel surface | Behaviour |
| --- | --- | --- |
| Environmental state | `env_zone`, `MAX_ZONES`, `envinit()` | Tracks pollution for five zones from boot |
| Environment mutation | `update_env(zone, delta)` | Adjusts a zone's pollution value |
| Environment query | `get_env(zone)` | Returns current zone pollution |
| Process policy | `set_zone(zone, is_mitigator)` | Associates a process with a zone and mitigation role |
| Energy accounting | `get_energy(pid)` + timer accounting | Exposes per-process CPU tick usage |
| Sustainable scheduling | scheduler branch in `proc.c` | Skips ordinary work in critical zones; preserves mitigation work |

## Architecture

```mermaid
flowchart TB
    Sensor[sensor user process] -->|update_env| Syscalls[System-call boundary]
    Monitor[monitor user process] -->|get_env| Syscalls
    Mitigator[mitigator user process] -->|set_zone + update_env| Syscalls
    Tests[env_test + energy_test] --> Syscalls
    Syscalls --> State[(Kernel environmental state)]
    Timer[Timer interrupt] -->|increment energy_ticks| Proc[Process table]
    State --> Policy{Critical zone?}
    Proc --> Policy
    Policy -->|ordinary process| Throttle[Skip scheduling turn]
    Policy -->|mitigator or healthy zone| Run[Run process]
```

## Scheduler policy

```text
for each runnable process
    inspect the process zone
    if zone pollution is critical and process is not a mitigator
        skip this scheduling opportunity
    otherwise
        switch to the process
```

This deliberately simple rule makes the policy easy to see in a teaching kernel. It also exposes trade-offs: a real scheduler would need stronger fairness guarantees, time-bounded throttling, policy configuration, and more realistic resource accounting.

## User-space demonstration

- `sensor` raises pollution in a selected zone.
- `monitor` reports pollution across all zones and marks critical states.
- `mitigator` registers as mitigation work and reduces pollution after a threshold is crossed.
- `env_test` checks environment state mutation through the syscall boundary.
- `energy_test` confirms that CPU work increases the current process's energy-tick value.

### End-to-end demo

Inside xv6:

```sh
mitigator 1 &
sensor 1 &
monitor
```

The intended observation is a state transition: pollution rises, Zone 1 becomes critical, ordinary zone work is constrained, the mitigation process remains eligible, and pollution falls.

## Files changed or added

```text
Kernel state and policy
├── proc.h / proc.c          process metadata, zone state, scheduler branch
├── trap.c                   running-process energy tick accounting
├── main.c / defs.h          environment initialization and declarations

System-call surface
├── syscall.c / syscall.h    dispatch numbers and table
├── sysproc.c                syscall implementations
├── user.h / usys.S          user-space declarations and stubs

User programs
├── sensor.c
├── monitor.c
├── mitigator.c
├── env_test.c
└── energy_test.c
```

See [`SUBMISSION_DOCUMENTATION.md`](SUBMISSION_DOCUMENTATION.md) for the longer design narrative, demonstration sequence, and limitation analysis.

## Build and run

### Prerequisites

- GNU `make`
- QEMU
- An x86 ELF-compatible toolchain such as `i386-jos-elf-gcc`
- Unix-compatible shell utilities used by the xv6 Makefile

### Build

```sh
make
```

If auto-detection cannot find the toolchain:

```sh
make TOOLPREFIX=i386-jos-elf-
```

### Run

```sh
make qemu
```

Terminal-only mode:

```sh
make qemu-nox
```

## Validation

### Environment syscall path

```sh
env_test
```

The program reads Zone 0, adds pollution through `update_env`, reads again through `get_env`, and reports success when the value changes as expected.

### Energy accounting path

```sh
energy_test
```

The program samples its energy ticks, performs CPU work, samples again, and reports a positive delta.

### Policy path

Scheduler behaviour is validated through the live `sensor` + `mitigator` + `monitor` scenario. It is not yet covered by an automated regression harness.

## Important engineering trade-offs

- **CPU ticks are a proxy.** They make accounting observable but do not measure real energy consumption.
- **Polling is simple.** The mitigator polls environmental state; a richer design could use blocking/event notification.
- **Throttling is coarse.** Skipping ordinary processes demonstrates policy but needs fairness and recovery analysis.
- **Zone assignment is explicit.** Processes default to Zone 0 unless reassigned, so the demo uses Zone 1 to avoid confusing unrelated shell work.
- **The model is intentionally bounded.** Five zones keep kernel state and demonstration behaviour understandable.

## Known limitations

- `energy_usage` exists in zone state but is not fully integrated into policy.
- Scheduler throttling is primarily demonstrated live rather than regression-tested.
- Pollution and energy units are illustrative rather than physically calibrated.
- The mitigation loop is polling-based.
- This x86 teaching fork depends on an older build/tooling environment.

## Roadmap

- [ ] Add an automated scheduler-policy regression test
- [ ] Introduce time-bounded throttling and explicit fairness behaviour
- [ ] Expand accounting beyond CPU timer ticks
- [ ] Replace polling with a kernel-supported notification path
- [ ] Document reproducible WSL/Linux toolchain setup
- [ ] Add captured terminal output or an approved demo recording

## Attribution

Project contributions are credited to Nolan Roest and GitHub contributor `prananchh` on top of the MIT xv6 teaching operating system. The upstream MIT licence and xv6 attribution are retained. The public history is a clean coursework snapshot, so feature-level individual ownership is not claimed where it cannot be verified.

<div align="center">

**Policy belongs where state becomes a decision.**

[Explore Nolan's portfolio](https://github.com/nolanroest)

</div>
