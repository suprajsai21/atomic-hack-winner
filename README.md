# Atomic Hack India 2026 winner: 2nd place

**Earth-fault protection for a 220 kV line beside a nuclear plant** · ROSATOM × IIT Bombay, Mumbai · 4–6 December 2026

When a power line touches the ground, the right breakers must open within a fraction of a second, and no others. Our team designed and simulated that protection for a grid that mixes nuclear, solar and pumped hydro power. The prize is a sponsored research trip to Moscow.

![Our full grid model in REPEAT VISION](images/model-overview.png)

*Our full model in REPEAT VISION. The diagram below shows the same grid in simple form.*

![Five-substation 220 kV grid with the protected line between S1 and S2](images/grid.svg)

**Team VALs**, three students from RMK Engineering College. I was team lead and technical lead.

## Results

We tested the design in REPEAT VISION, a simulation platform from ROSATOM, in two conditions: normal operation, and high renewables (solar at full output, hydro pumping).

| Test | Normal | High renewables |
|---|---|---|
| Fault on the protected line | Both ends trip in 0.11 s | Both ends trip in 0.11 s |
| Fault on either neighbouring line | No false trip | No false trip |
| Fault on a distant line | No false trip | Not tested |
| Permanent fault | Trips, re-closes after 2 s, trips again | Not tested |

**Teleprotection makes it about 4 to 5 times faster.** The two ends signal each other over a channel with a 20 ms delay. If the channel fails, the normal stages still work.

![Stage I trips in 112 and 110 ms. With teleprotection the figures are 22 and 21 ms](images/trip-times.svg)

In our model the teleprotection trip was calculated and plotted, but not connected to the breakers.

## How it works

An earth fault creates zero-sequence current (3I₀), which is close to zero in a healthy line. A relay at each end of the line measures its size, and compares its angle with the zero-sequence voltage to tell whether the fault is in front or behind. This is called zero-sequence directional overcurrent protection (ZDOP).

```mermaid
flowchart LR
  M[Measure 3I₀ and 3U₀] --> D{Fault in front?}
  D -- no --> B[Block]
  D -- yes --> P{Current above<br/>a stage's setting?}
  P -- no --> W[Keep watching]
  P -- yes --> T[Wait for that stage's delay] --> X[Trip the breaker]
```

There are four stages. Higher currents trip faster, and the 0.35 s steps give a neighbouring relay time to act first.

| Stage | Set A (at S1) | Set B (at S2) | Delay |
|---|---|---|---|
| I | 2803 A | 622 A | 0.10 s |
| II | 1632 A | 103 A | 0.45 s |
| III | 1255 A, lowered to 1100 A for high renewables | 79 A | 0.80 s |
| IV | 204 A | 75 A | 1.15 s |

Set B's settings are much lower because it's far from the nuclear plant's earthed transformer, so it sees far less fault current.

## Inside the model

These screenshots are from the high-renewables case. Click one to see it full size.

**Nuclear plant at S1:** the 700 MW unit, its transformer and breaker A.

![Nuclear plant, step-up transformer and breaker A](images/model-nuclear-plant.png)

**Relay set A:** voltage transformers feed the relay, which sends the trip signal to breaker A.

![Relay set A with its voltage transformers](images/model-relay-set-a.png)

**Protected line and S2:** the line is split into parts so faults can be placed along it. Relay set B is on the left.

![Protected line with fault points, relay set B and substation S2](images/model-protected-line.png)

**Solar plant at S5:** a 150 MW inverter with its fault current limited to 1.5 times normal.

![Solar inverter, current limiters and step-up transformer](images/model-solar-plant.png)

**Teleprotection:** each end trips only if it sees the fault in front, receives the other end's signal, and the channel is healthy.

![Teleprotection logic with a 20 ms channel in each direction](images/model-teleprotection.png)

## Model files

Open these in REPEAT VISION to run the simulation yourself:

- [normal_case.rpt](models/normal_case.rpt): normal operation
- [high_renewable_case.rpt](models/high_renewable_case.rpt): solar at full output, hydro pumping

Each runs once from start to finish, with all the faults built in. A note inside lists the fault times, graphs and settings.

## What we found

- **Renewables weaken the signal.** With one hydro unit's earthed transformer disconnected, fault current fell by 4.6% at set A and 9.1% at set B.
- **One setting had to change.** Lowering set A's stage III from 1255 A to 1100 A raised its sensitivity from 1.32 to 1.50, the level we needed. The cost is that its backup reaches further into the next line.
- **The hydro transformer's neutral must stay earthed.** Without it, set B sees only about 50 A and fails.
- **High-resistance faults are still caught.** In our calculations, for faults of up to 150 Ω, at least one end always operates.

## Limits

- This is a simulation study, not a relay ready for a real grid.
- Power plants are simplified, and measuring transformers are treated as ideal.
- The simulator's power meters read about 12% more generation than load, and we didn't resolve why.
- Set A's stage II only just covers the far end of the line. Teleprotection closes that gap while its channel is working.

## Credits

The relay logic came from the organisers' ШЭ2607 016 model, and it's included in the model files. The grid model, settings, tests and extra studies are our team's work.
