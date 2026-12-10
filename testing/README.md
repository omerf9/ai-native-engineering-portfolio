# Testing and validation

[Back to portfolio](../README.md)

Historical evidence reviewed in a local audit on December 10, 2026. No new project tests were executed for this portfolio. A retained command/result is stronger evidence than a report; neither guarantees present-day behavior.

| Project / check | Historical result | Evidence type |
| --- | --- | --- |
| AI Company E1 harness | 60/60 | Retained command result |
| AI Company E2 harness | 276/276 | Retained command result |
| AI Company E3 control plane | 190/190 | Retained command result |
| AI Company generated utility | 39/39; acceptance gaps remained | Retained command result and review |
| Orbit unit suite | 53 passing, including 11 newly reported regression cases | Retained command result / reported delta |
| Orbit typecheck / lint | 7/7 and 2/2 tasks | Retained command results |
| Orbit database / builds | Database assertions not run; web/mobile builds failed | Retained checks and review |
| ElectricBid Pro | 33 attributed tests; 97/97 team suite | Prior placement audit |
| RouteMind | 35 frontend + 17 Python + 2 rendered-HTML = 54 | August 1 baseline report |
| AI Voice Receptionist | 206 passing, one PG-only skip and three excluded | Prior Phase 5B handoff report; not independently reproduced |

The E1 worker experiment achieved 6/7 overall gates; one safety failure remained despite functional success. E2 closed inconclusive after six unscored attempts. These are not passing product tests and should not be added to suite counts.

See [selected evidence](../SELECTED-EVIDENCE.md) for provenance. This documentation does not certify security, live billing, phone performance, complete coverage or production readiness.
