# Jet model

SWIFT fork used for [Maragkakis et al. (2026)](https://doi.org/10.1093/mnras/stag368). Only the jet
injection is new; the SPH, gravity and task scheduling are upstream SWIFT.

## Branches

| Branch | Contents |
|---|---|
| `jets` | the jet model as run in the paper, the default branch |
| `jets1` | variant |
| `jets_multiple_nodes` | multi-node version |

## How it works

A fixed number of gas particles is tagged in advance. On each event the pair tagged for it is moved
to the centre of the box and given equal and opposite kicks of magnitude `V_j` along a direction
drawn at random within a 15 degree cone, so the axis wanders inside the cone from event to event.

Events are paced by the jet power: a pair is launched when `P_j * t` exceeds the kinetic energy
already delivered, `n_events * m_j * V_j^2`, so the jet delivers a prescribed power rather than a
prescribed event rate.

## Where it lives

| Path | Contents |
|---|---|
| `src/JETS/1/launch_jets.h` | the kick routine, `runner_do_kick_virtual_parts` |
| `src/JETS/Default/launch_jets.h` | stub, for builds without the jet |
| `src/engine.c` | `jet_in` and `jet_out`: when an event fires and which way it points |
| `src/task.c`, `engine_maketasks.c`, `engine_marktasks.c` | the `jets_ghost` task |

## Parameters

```yaml
JETS:
  count:  12500     # number of jet events
  mjet:   0.04      # mass per jet particle
```

Jet power (5e45 erg/s) and velocity (4e4 km/s) are set in the source, not the parameter file.