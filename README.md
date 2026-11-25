# Adaptive Orchestra Controller

Uncertainty-aware adaptive control for real-time digital orchestral accompaniment of acoustic piano.

**Research project:** LACSEF / ISEF 2027  
**Research question:** Can a context-adaptive controller distinguish expressive timing from tracking instability and improve accompaniment synchronization and recovery compared with a fixed baseline?

## Architecture
| Module | Function | Status |
|---|---|---|
| 1 | Audio/MIDI input and score following (Matchmaker) | Prototype established; live robustness needs validation |
| 2 | Adaptive lead–follow control | Primary research focus |
| 3 | Digital orchestral playback and monitoring | Prototype established |

Module 2 consumes estimated score position, tempo and timing/confidence signals (where available), and produces playback timing/tempo and hold or recovery decisions. Interface details remain to be finalized against actual code.

## Repository
- [Progress log](docs/PROGRESS.md)
- [Research roadmap](docs/ROADMAP.md)
- [Module interfaces](docs/ARCHITECTURE.md)
- [Experimental design](experiments/README.md)
- [Source code](src/)
- [Results](results/)
- [Data](data/)
- [Tests](tests/)

The current repository is a research scaffold. Existing local implementation and recordings have not yet been imported. No experimental improvement is claimed.

## References
- [ACCompanion paper](https://ijcai.org/proceedings/2023/641)
- [ACCompanion source](https://github.com/CPJKU/accompanion)
- [Matchmaker source](https://github.com/CPJKU/matchmaker)

Keep upstream licenses and attribution intact when importing third-party code. Do not commit credentials, private participant data or recordings without permission.
