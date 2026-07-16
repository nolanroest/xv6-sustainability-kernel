# Environmental Sustainability OS Project

## Demo Video Link

Replace this placeholder with the final video URL:

`[INSERT DEMO VIDEO LINK HERE]`

## Project Overview

This project extends xv6 with sustainability-oriented operating system features. The goal is to show how an OS can treat environmental sustainability as an explicit design concern instead of leaving it entirely to applications.

Our implementation models environmental conditions across campus zones, tracks per-process energy usage, and changes kernel scheduling behavior when environmental conditions become critical. In addition to the kernel changes, the project includes user programs that simulate pollution, monitor system status, and perform automated mitigation.

## Sustainability Motivation

Traditional operating systems optimize mainly for performance, fairness, and resource utilization. This project explores how an OS can also account for environmental impact.

The sustainability idea in this project appears in two ways:

- The kernel tracks pollution levels for multiple zones and exposes them through new system calls.
- The scheduler reacts to critical pollution levels by throttling ordinary processes associated with that zone while allowing mitigation processes to continue running.

This makes sustainability an explicit system-level concern rather than only a user-space policy.

## Implemented xv6 Features

The project adds at least four real features to base xv6:

### 1. Kernel Environment Tracking for Campus Zones

The kernel maintains pollution levels for five environmental zones. These values are stored in kernel state and initialized during boot.

What was added:

- Support for `MAX_ZONES = 5`
- A kernel `env_zone` structure
- Global per-zone pollution tracking initialized in `envinit()`

Why it matters:

- It gives the OS a sustainability state model to reason about.
- It creates kernel-managed environmental information rather than keeping it only inside user programs.

### 2. New Environment System Calls

The project introduces new xv6 syscalls for interacting with environmental state:

- `update_env(zone, delta)`
- `get_env(zone)`
- `set_zone(zone, is_mitigator)`
- `get_energy(pid)`

Why it matters:

- These syscalls create a clean kernel/user-space interface for sustainability-aware behavior.
- User programs can simulate environmental pressure and query kernel decisions through a standard OS mechanism.

### 3. Per-Process Energy Accounting

Each process now tracks `energy_ticks`, which are incremented while the process is running on timer interrupts.

Why it matters:

- This gives the system a simple energy-consumption proxy based on CPU time.
- It allows the OS to expose energy use per process, which supports sustainability-aware monitoring and decision-making.

### 4. Zone-Aware Scheduling and Throttling

The scheduler now checks a process's zone affiliation before running it. If the pollution level in that zone exceeds the critical threshold, normal processes in that zone are skipped by the scheduler. Processes marked as mitigators are exempt from this throttling.

Why it matters:

- This is the main OS-policy feature of the project.
- It demonstrates that scheduling decisions can respond directly to environmental conditions.
- It shows a concrete OS design choice in support of sustainability.

### 5. Mitigation-Capable User Processes

The project also includes user programs that make the kernel features visible:

- `sensor` simulates pollution generation
- `monitor` displays zone pollution levels
- `mitigator` reduces pollution when a zone becomes critical
- `env_test` validates environment syscalls
- `energy_test` validates energy accounting

These programs support the demo and make the kernel changes easy to observe live.

## Files and Components Added or Modified

Important kernel files:

- `proc.h`
- `proc.c`
- `sysproc.c`
- `syscall.c`
- `syscall.h`
- `user.h`
- `usys.S`
- `main.c`
- `trap.c`
- `defs.h`
- `Makefile`

Important user programs:

- `sensor.c`
- `monitor.c`
- `mitigator.c`
- `env_test.c`
- `energy_test.c`

## Build and Run Instructions

### Prerequisites

To build this xv6 x86 fork, the following are needed:

- `make`
- QEMU
- an x86 ELF-compatible toolchain such as `i386-jos-elf-gcc`
- standard Unix shell utilities used by the Makefile

### Build

If the toolchain is auto-detected:

```sh
make
```

If the toolchain prefix must be specified manually:

```sh
make TOOLPREFIX=i386-jos-elf-
```

### Run

Graphical QEMU:

```sh
make qemu
```

Terminal-only QEMU:

```sh
make qemu-nox
```

## Demo / Test Commands

### Environment Syscall Test

Inside xv6:

```sh
env_test
```

Expected behavior:

- Reads the initial pollution value for Zone 0
- Adds 50 pollution
- Reads the new value
- Prints a success message if the kernel state updated correctly

### Energy Accounting Test

Inside xv6:

```sh
energy_test
```

Expected behavior:

- Reads current process energy
- Runs a CPU-intensive loop
- Reads energy again
- Prints a positive energy delta and a success message

### Live Sustainability Demo

Recommended zone for demo: use Zone 1 instead of Zone 0.

Inside xv6:

```sh
mitigator 1 &
sensor 1 &
monitor
```

Expected behavior:

- `sensor` raises pollution in Zone 1 over time
- `monitor` displays current pollution for all zones
- when Zone 1 exceeds the critical threshold, it is labeled `[CRITICAL]`
- the kernel prints an alert
- `mitigator` reduces pollution by 50 when the zone is critical

This demonstrates:

- environment tracking
- process-zone assignment
- scheduler throttling behavior
- mitigator protection and cleanup behavior

## Unit-Test-Style Feature Validation

### Feature: Environment Tracking

Test name:

- `env_test`

Validation:

- verifies that the kernel stores and returns updated pollution values through syscalls

Pass condition:

- output ends with a success message after pollution changes from the initial value to the updated value

### Feature: Energy Accounting

Test name:

- `energy_test`

Validation:

- verifies that CPU execution time is charged to the running process

Pass condition:

- output shows a positive number of consumed energy ticks and a success message

### Feature: Scheduler Sustainability Policy

Manual validation:

- run `sensor`, `mitigator`, and `monitor` together

Validation:

- pollution rises above threshold
- the zone becomes critical
- mitigation reduces pollution
- ordinary zone activity is constrained while mitigation continues

Pass condition:

- visible critical state followed by cleanup activity and falling pollution values

## Contribution Statement

Replace the placeholders below with your actual team contribution details before submission.

### Team Members

- `[Name]`
- `[Name]`
- `[Name]`
- `[Name]`

### Contributions

- `[Member 1]:`
- `[Member 2]:`
- `[Member 3]:`
- `[Member 4]:`

### Repository Link

Replace this placeholder with the public repository URL:

`[INSERT PUBLIC REPOSITORY LINK HERE]`

## Known Limitations

- Processes default to Zone 0 unless explicitly reassigned, so Zone 0 is not the safest choice for a live critical-threshold demo.
- Scheduler behavior is demonstrated primarily through live interaction rather than an automated regression test.
- `energy_usage` exists in the zone structure but is not fully used in the current implementation.
- The mitigation process polls for changes instead of using a richer event-driven design.

## Future Improvements

- Add automated tests for scheduler throttling behavior.
- Extend energy accounting beyond timer ticks to include more detailed resource usage.
- Improve the zone model to support more realistic sustainability scenarios.
- Add stronger documentation for build setup on Windows, WSL, and Linux.

## Submission Checklist

- Project implemented in xv6
- At least four new xv6 features implemented
- Sustainability explicitly addressed in the design
- Demo video recorded
- Project documentation prepared
- Public repository link added
- Contribution statement completed
