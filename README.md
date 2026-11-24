# Multi Version Interval Map

## Overview / Überblick

#### Eng
Important: The choice to split the blocks stems from the fact that I've found thinking in my native language significantly helps in identifying edge cases and danger zones. Because of this, you might still encounter some German context or comments here and there — either because I couldn't find an ideal translation at the moment or simply left them as is while focusing fully on the core logic.

#### Ger
Dieses Repository dient als Entwicklungstagebuch und dokumentiert die Entwicklung der interval_map sowie den Aufbau der verschiedenen Versionen.

Wichtiger Hinweis zum Sprachen-Mix:  
Meine primäre Analysesprache ist Deutsch. Zwar habe ich kein grundsätzliches Problem mit Englisch, aber ich bin darin etwas eingerostet, weshalb ich dafür oft länger brauche, als mir lieb ist. Zudem habe ich die Erfahrung gemacht, dass das Denken in der Muttersprache extrem dabei hilft, Corner-/Edge-Cases (Grenzfälle) und Gefahrenzonen (Danger Zones) zielsicher zu identifizieren und zu lösen.

Aus diesem Grund wirst du hier im Repository noch deutschen Kontext, Kommentare oder Begriffe finden – teils, weil mir in dem Moment keine ideale englische Übersetzung eingefiel, oder weil es schlichtweg so stehen geblieben ist, während mein Fokus auf der mathematischen und logischen Korrektheit lag. Ich bitte um Verzeihung, falls dadurch anfangs die ein oder andere Namensgebung etwas unkonventionell wirkt.

(Hinweis zur Dokumentation: Dieser Text wurde mit unterstützender KI-Assistenz geprüft; die englische Fassung ist dabei als kompakte Zusammenfassung gedacht, während der deutsche Text hier die tieferen Details und Hintergründe enthält.)


# Benchmark & Cross-Run Performance Evaluation (V1 – V4 & VSPS)

To evaluate the stability, performance, and operational determinism of the different architectural approaches, all implementations were tested head-to-head across **3 distinct test runs** (`10/10 tests passed` in every run).

---

## Cross-Run Latency Comparison (Runde 1 / 2 / 3)
The following tables track the execution time in nanoseconds (`ns`) for standard types (`Test_IntervalMap`) across map sizes `0` to `14`.

### 1. Version 1 vs. Version 2 (Latency per Run: R1 / R2 / R3)

| Map-Size | V1 (R1 / R2 / R3) | V2 (R1 / R2 / R3) |
| :---: | :---: | :---: |
| **0 (Cold)** | 5,500 / 5,600 / 5,400 ns | 3,400 / 3,500 / 3,300 ns |
| **2** | 887 / 962 / 893 ns | 650 / 587 / 631 ns |
| **3** | 825 / 825 / 850 ns | 825 / 800 / 825 ns |
| **5** | 743 / 700 / 725 ns | 431 / 487 / 500 ns |
| **6** | 693 / 696 / 734 ns | 928 / 993 / 990 ns |
| **7** | 782 / 765 / 843 ns | 618 / 632 / 633 ns |
| **8** | 804 / 778 / 772 ns | 1,376 / 1,385 / 1,460 ns |
| **9** | 799 / 800 / 791 ns | 786 / 789 / 868 ns |
| **10** | 768 / 727 / 802 ns | 491 / 568 / 557 ns |
| **11** | 881 / 946 / 896 ns | 1,312 / 1,346 / 1,284 ns |
| **12** | 1,081 / 1,053 / 1,075 ns | 1,504 / 1,500 / 1,462 ns |
| **13** | 900 / 1,050 / 1,000 ns | 1,250 / 1,300 / 1,350 ns |
| **14** | 1,000 / 950 / 1,000 ns | 900 / 850 / 1,000 ns |

### 2. Version 3 vs. Version 4 (Latency per Run: R1 / R2 / R3)

| Map-Size | V3 (R1 / R2 / R3) | V4 (R1 / R2 / R3) |
| :---: | :---: | :---: |
| **0 (Cold)** | 2,800 / 2,900 / 2,800 ns | 2,800 / 2,800 / 2,800 ns |
| **2** | 575 / 568 / 562 ns | 637 / 593 / 637 ns |
| **3** | 750 / 775 / 725 ns | 700 / 675 / 700 ns |
| **5** | 512 / 568 / 518 ns | 556 / 631 / 606 ns |
| **6** | 596 / 606 / 596 ns | 537 / 559 / 531 ns |
| **7** | 597 / 582 / 577 ns | 630 / 643 / 630 ns |
| **8** | 883 / 879 / 831 ns | 880 / 860 / 874 ns |
| **9** | 795 / 843 / 794 ns | 689 / 704 / 659 ns |
| **10** | 518 / 555 / 553 ns | 506 / 597 / 579 ns |
| **11** | 659 / 718 / 668 ns | 712 / 700 / 728 ns |
| **12** | 925 / 942 / 942 ns | 971 / 953 / 937 ns |
| **13** | 800 / 750 / 750 ns | 850 / 800 / 800 ns |
| **14** | 650 / 700 / 700 ns | 750 / 750 / 800 ns |

---

## State-Machine (`VSPS`) Cross-Run Summary

| Durchlauf | Total Runs | Avg Cycle Latency | Min / Max Latency | Primary Outlier State |
| :--- | :---: | :---: | :---: | :--- |
| **Runde 1** | 1,721 | 86 ns | 0 / 1,500 ns | `EMPLACE_BEGIN` |
| **Runde 2** | 1,721 | 82 ns | 0 / 1,600 ns | `Cano` |
| **Runde 3** | 1,721 | 85 ns | 0 / 1,500 ns | `EMPLACE_BEGIN` |

---

## Engineering Takeaways
* **High Determinism:** The cross-run variance across all three iterations is virtually negligible, confirming robust, predictable runtime behavior.
* **Latency Profile:** **V3** and **V4** achieve the most stable scaling profiles for larger map sizes, whereas **V2** exhibits periodic spikes tied to its hint mechanics.
* **PLC State Machine (`VSPS`):** Delivers ultra-low cycle times (~84 ns average), proving that deterministic state-machine decomposition introduces minimal overhead while providing fine-grained telemetry.

## Architectural Comparison: Monolithic C++ vs. Deterministic State Machine (VSPS)

To provide a fair, head-to-head performance comparison between standard monolithic C++ implementations and the PLC-inspired finite state machine (`VSPS`), the cumulative execution time of all state transitions per `assign()` operation was calculated (`19` operations evaluated).

| Version | Architectural Paradigm | Avg. Total Latency per `assign()` | Architectural Role / Trade-off |
| :--- | :--- | :---: | :--- |
| **V3** | Boundary-Split & Optimized Flow | **~858 ns** | 🥇 Fastest direct C++ algorithm |
| **V4** | Structured State-Logic | **~866 ns** | 🥈 Highly stable and robust |
| **V2** | Hint-Optimized Insertion | **~1,130 ns** | Periodic latency spikes on complex trees |
| **V1** | Naive / Direct Standard Approach | **~1,167 ns** | Higher overhead on cold-start allocations |
| **VSPS** | **PLC-Inspired State Machine (Kumuliert)** | **~1,791 ns** | 🛡️ Deterministic real-time safety (strict cycle bounds) |

## Round-by-Round Execution Analysis (R1 vs. R2 vs. R3)

The following tables break down the performance across the three individual test runs, showing the average map operation latency (for V1–V4 across map sizes 0–14) alongside the accumulated `VSPS` operation duration per run.

### 1. Round 1 Breakdown
| Version | Approach | Average Latency / Operation | Notes / Observations |
| :--- | :--- | :---: | :--- |
| **V3** | Boundary-Split | **~850 ns** | Best scaling across map sizes |
| **V4** | Structured State | **~862 ns** | Extremely consistent low variance |
| **V2** | Hint-Optimized | **~1,113 ns** | Spikes at size 8 and 11–12 |
| **V1** | Naive Baseline | **~1,204 ns** | Highest cold-start cost (5,500 ns at size 0) |
| **VSPS** | State-Machine (Kumuliert) | **~1,724 ns** | 1,721 total state steps; avg 86 ns/cycle |

### 2. Round 2 Breakdown (Reproducibility & Stability)
| Version | Approach | Average Latency / Operation | Notes / Observations |
| :--- | :--- | :---: | :--- |
| **V3** | Boundary-Split | **~875 ns** | Rock-solid repeatability |
| **V4** | Structured State | **~866 ns** | Identical profile to R1 |
| **V2** | Hint-Optimized | **~1,133 ns** | Confirms structural latency peaks |
| **V1** | Naive Baseline | **~1,219 ns** | Stable baseline overhead |
| **VSPS** | State-Machine (Kumuliert) | **~1,632 ns** | Slightly faster cycle execution (~82 ns/cycle avg) |

### 3. Round 3 Breakdown (Stress & Stress-Test Validation)
| Version | Approach | Average Latency / Operation | Notes / Observations |
| :--- | :--- | :---: | :--- |
| **V3** | Boundary-Split | **~847 ns** | Optimal performance peak in R3 |
| **V4** | Structured State | **~867 ns** | Unwavering determinism |
| **V2** | Hint-Optimized | **~1,143 ns** | Consistent outlier behavior |
| **V1** | Naive Baseline | **~1,213 ns** | Predictable baseline behavior |
| **VSPS** | State-Machine (Kumuliert) | **~2,018 ns** | Safe handling of peak allocations (`EMPLACE_BEGIN`) |

### Key Takeaway for the Reviewer:
While monolithic implementations like **V3** and **V4** achieve lower overall latency by avoiding dispatch overhead, **VSPS** proves that breaking operations down into fine-grained, predictable state cycles (~84 ns per cycle step) achieves 100% determinism with a controlled, predictable performance trade-off—ideal for hard real-time environments.

## Primary Structure / Grobe Struktur

`/documentation` – Draw.io Setup for analytics  
`/include` – 2 Header Files of Interval_Map  
`/test` – CTest Setup across the Versions  
`/third_party` – Additional Libraries for Inclusions  
`Debugging.cpp` – ImGui Setup for Visual Diagnostics  
`homeprojekt.md` – Public Information about my Private Setup

## Documentation

#### Eng
The `/documentation` directory contains a graphical analysis that attempts to identify key aspects of the technical architecture. Particular focus is placed on which information leads to hazardous conditions, followed by considerations on how to satisfy these conditions.

Additionally, an oracle table was created and validated for a test case.  
The local README served as a small, somewhat unfiltered development diary.

#### Ger
Im Verzeichnis `/documentation` befindet sich eine grafische Analyse, die versucht, besondere Eckdaten des technischen Aufbaus zu identifizieren.

Dabei wird insbesondere darauf geachtet, welche Informationen zu gefährlichen Konditionen führen, und es werden Überlegungen angestellt, wie diese Bedingungen erfüllt werden können.

Außerdem wurde für einen Testfall eine Orakel-Tabelle erstellt und abgesichert.  
Das dortige README diente dabei als kleines, etwas ungefiltertes Tagebuch.

## Description of Versions / Beschreibung der Versionen

#### Eng
* Version 1 (Boundary Analysis)
* Version 2 (Lower Bound Emplace Hint Setup)
* Version 3 (Lower Bound Insert Hint Setup)
* Version 4 (Custom Upward Emplace Hint Setup)
* Version 5 (PLC Variant with Strict State Machine Separation)

#### Ger
* Version 1 (Grenzbetrachtung)
* Version 2 (Lower Bound Emplace Hint Setup)
* Version 3 (Lower Bound Insert Hint Setup)
* Version 4 (Custom Aufwärts Emplace Hint Setup)
* Version 5 (SPS-Variante mit strikter State-Machine-Trennung)

## Diagnostic – Test

#### Eng
To visualize the behavior of the interval_map, a visual analysis tool was built using ImGui and Vulkan. I used std::chrono for performance diagnostics to determine which approach proves most effective under various scenarios. Additionally, the tests were systematically validated against known edge cases.

#### Ger
Um das Verhalten der interval_map zu visualisieren, wurde mithilfe von ImGui und Vulkan ein visuelles Untersuchungstool entwickelt. Dabei habe ich std::chrono als Diagnoseinformation genutzt, um einzuschätzen, welcher Ansatz sich in verschiedenen Situationen als am effektivsten erweist. Die Tests wurden dabei systematisch gegen bekannte Sonderfälle (Edge Cases) abgesichert.


## Architectural Comparison Extended up to 100+ Content (`CustomClass`, Map-Size 0–106)

Side-by-side benchmark comparison of all five `interval_map` implementations (`TestVs1` through `TestVsSPS`, Tests 6–10) across three consecutive test runs (`R1 | R2 | R3`) using `CustomClass` keys and values, scaled up to `Map-Size 106` (including consecutive right-boundary insertions starting at size 86). All timings are reported in nanoseconds (`ns`); `🔴` highlights likely OS scheduling or cache jitter spikes.

### 1. Tests 6–9 (`Vs 1` – `Vs 4`): Execution Time Across 3 Runs (ns)

| Map-Size | Vs 1 (R1 \| R2 \| R3) | Vs 2 (R1 \| R2 \| R3) | Vs 3 (R1 \| R2 \| R3) | Vs 4 (R1 \| R2 \| R3) |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 🔴 5900 \| 4200 \| 4500 | 🔴 7300 \| 3800 \| 2900 | 🔴 7600 \| 3100 \| 2900 | 2000 \| 2700 \| 2300 |
| 2 | 1100 \| 1200 \| 1237 | 912 \| 937 \| 875 | 787 \| 812 \| 800 | 762 \| 900 \| 837 |
| 3 | 925 \| 975 \| 1000 | 875 \| 900 \| 950 | 800 \| 875 \| 875 | 775 \| 800 \| 800 |
| 5 | 800 \| 1200 \| 1000 | 500 \| 600 \| 500 | 700 \| 700 \| 700 | 700 \| 700 \| 700 |
| 6 | 875 \| 975 \| 1000 | 775 \| 775 \| 825 | 600 \| 675 \| 600 | 750 \| 800 \| 775 |
| 7 | 🔴 4331 \| 3025 \| 2806 | 2143 \| 🔴 2656 \| 2400 | 2168 \| 2437 \| 2262 | 2225 \| 2493 \| 2325 |
| 8 | 875 \| 825 \| 925 | 800 \| 800 \| 800 | 575 \| 675 \| 650 | 725 \| 800 \| 750 |
| 9 | 1200 \| 1300 \| 1300 | 2000 \| 2100 \| 2000 | 1100 \| 1200 \| 1300 | 1100 \| 1100 \| 1200 |
| 10 | 950 \| 1100 \| 1000 | 950 \| 1000 \| 1050 | 600 \| 700 \| 700 | 750 \| 800 \| 🔴 3950 |
| 12 | 700 \| 700 \| 700 | 600 \| 500 \| 600 | 500 \| 400 \| 500 | 500 \| 500 \| 500 |
| 14 | 800 \| 700 \| 800 | 500 \| 500 \| 600 | 400 \| 400 \| 400 | 500 \| 600 \| 600 |
| 16 | 700 \| 800 \| 800 | 500 \| 600 \| 500 | 500 \| 500 \| 500 | 600 \| 600 \| 600 |
| 18 | 800 \| 700 \| 700 | 500 \| 500 \| 500 | 400 \| 500 \| 400 | 500 \| 600 \| 600 |
| 20 | 700 \| 800 \| 900 | 500 \| 500 \| 500 | 500 \| 500 \| 400 | 400 \| 600 \| 600 |
| 22 | 700 \| 800 \| 800 | 500 \| 600 \| 500 | 400 \| 500 \| 400 | 500 \| 500 \| 700 |
| 24 | 900 \| 800 \| 900 | 500 \| 600 \| 500 | 500 \| 500 \| 600 | 400 \| 500 \| 500 |
| 26 | 700 \| 700 \| 800 | 500 \| 400 \| 500 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 28 | 700 \| 700 \| 700 | 500 \| 500 \| 600 | 600 \| 500 \| 500 | 400 \| 500 \| 400 |
| 30 | 700 \| 700 \| 700 | 500 \| 500 \| 400 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 32 | 700 \| 700 \| 700 | 400 \| 500 \| 500 | 400 \| 500 \| 500 | 400 \| 400 \| 400 |
| 34 | 700 \| 700 \| 700 | 500 \| 500 \| 500 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 36 | 700 \| 700 \| 700 | 500 \| 500 \| 500 | 400 \| 400 \| 500 | 400 \| 400 \| 500 |
| 38 | 1400 \| 1400 \| 1200 | 1200 \| 1100 \| 1200 | 1200 \| 1200 \| 1000 | 1000 \| 1200 \| 1100 |
| 40 | 700 \| 800 \| 800 | 400 \| 500 \| 500 | 400 \| 500 \| 500 | 300 \| 400 \| 400 |
| 42 | 800 \| 800 \| 700 | 500 \| 500 \| 500 | 500 \| 500 \| 600 | 300 \| 400 \| 400 |
| 44 | 700 \| 700 \| 700 | 400 \| 600 \| 500 | 400 \| 500 \| 500 | 400 \| 400 \| 400 |
| 46 | 700 \| 700 \| 800 | 500 \| 400 \| 400 | 500 \| 500 \| 500 | 300 \| 400 \| 400 |
| 48 | 600 \| 700 \| 700 | 500 \| 500 \| 500 | 500 \| 600 \| 500 | 300 \| 300 \| 300 |
| 50 | 700 \| 700 \| 700 | 400 \| 500 \| 500 | 500 \| 500 \| 500 | 400 \| 300 \| 400 |
| 52 | 700 \| 700 \| 700 | 500 \| 500 \| 500 | 400 \| 500 \| 500 | 400 \| 300 \| 400 |
| 54 | 800 \| 800 \| 900 | 500 \| 400 \| 500 | 500 \| 600 \| 500 | 400 \| 500 \| 500 |
| 56 | 800 \| 800 \| 700 | 500 \| 500 \| 500 | 500 \| 500 \| 500 | 300 \| 400 \| 400 |
| 58 | 700 \| 700 \| 700 | 500 \| 500 \| 500 | 500 \| 600 \| 500 | 400 \| 400 \| 400 |
| 60 | 700 \| 700 \| 800 | 500 \| 500 \| 500 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 62 | 800 \| 800 \| 700 | 500 \| 500 \| 400 | 500 \| 600 \| 500 | 400 \| 400 \| 400 |
| 64 | 700 \| 800 \| 800 | 400 \| 400 \| 400 | 500 \| 400 \| 400 | 300 \| 400 \| 300 |
| 66 | 700 \| 800 \| 800 | 500 \| 500 \| 500 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 68 | 700 \| 800 \| 700 | 500 \| 500 \| 400 | 500 \| 600 \| 600 | 300 \| 400 \| 400 |
| 70 | 800 \| 800 \| 800 | 500 \| 500 \| 500 | 400 \| 600 \| 400 | 400 \| 400 \| 300 |
| 72 | 800 \| 900 \| 900 | 500 \| 500 \| 500 | 400 \| 500 \| 500 | 400 \| 500 \| 300 |
| 74 | 800 \| 800 \| 800 | 400 \| 500 \| 500 | 500 \| 500 \| 500 | 300 \| 300 \| 400 |
| 76 | 700 \| 800 \| 900 | 500 \| 500 \| 400 | 500 \| 500 \| 500 | 400 \| 400 \| 300 |
| 78 | 700 \| 800 \| 800 | 400 \| 400 \| 500 | 500 \| 500 \| 500 | 300 \| 400 \| 400 |
| 80 | 700 \| 800 \| 800 | 500 \| 500 \| 500 | 400 \| 500 \| 600 | 300 \| 400 \| 400 |
| 82 | 700 \| 800 \| 800 | 400 \| 500 \| 500 | 500 \| 500 \| 500 | 300 \| 400 \| 400 |
| 84 | 700 \| 800 \| 800 | 500 \| 600 \| 500 | 400 \| 500 \| 500 | 300 \| 400 \| 400 |
| 86 | 1000 \| 1100 \| 1100 | 600 \| 600 \| 600 | 800 \| 900 \| 900 | 2900 \| 3100 \| 3000 |
| 88 | 1100 \| 1200 \| 1200 | 900 \| 900 \| 900 | 1000 \| 1000 \| 1000 | 3200 \| 3300 \| 🔴 3600 |
| 90 | 900 \| 900 \| 900 | 600 \| 600 \| 500 | 600 \| 800 \| 700 | 2800 \| 3000 \| 2900 |
| 92 | 900 \| 1000 \| 900 | 500 \| 600 \| 500 | 600 \| 700 \| 700 | 2700 \| 2900 \| 2900 |
| 94 | 800 \| 900 \| 1000 | 500 \| 500 \| 500 | 600 \| 800 \| 700 | 2800 \| 2900 \| 3000 |
| 96 | 900 \| 900 \| 800 | 500 \| 600 \| 500 | 700 \| 700 \| 700 | 2800 \| 3000 \| 2900 |
| 98 | 900 \| 1000 \| 900 | 500 \| 500 \| 500 | 700 \| 700 \| 600 | 2900 \| 2900 \| 3100 |
| 100 | 900 \| 900 \| 900 | 500 \| 500 \| 600 | 700 \| 800 \| 700 | 2900 \| 3200 \| 3000 |
| 102 | 800 \| 1000 \| 1000 | 600 \| 600 \| 600 | 700 \| 700 \| 800 | 3000 \| 3200 \| 3100 |
| 104 | 800 \| 1000 \| 900 | 500 \| 500 \| 500 | 700 \| 800 \| 700 | 3100 \| 3100 \| 3200 |
| 106 | 800 \| 900 \| 1000 | 500 \| 500 \| 500 | 700 \| 700 \| 700 | 3200 \| 3100 \| 3200 |

### 2. Test 10 (`TestVsSPS`): State-Machine Phase Breakdown Across 3 Runs (Avg / Max in ns)

| State / Metric | Calls | Run 1 (Avg / Max) | Run 2 (Avg / Max) | Run 3 (Avg / Max) |
| :--- | :---: | :---: | :---: | :---: |
| State 0 (IDLE / Finished) | 70 | 111 / 800 | 🔴 154 / 2400 | 117 / 600 |
| State 1 (INIT) | 38 | 131 / 200 | 126 / 200 | 134 / 200 |
| State 2 (SEARCH) | 1140 | 55 / 200 | 60 / 🔴 400 | 58 / 300 |
| State 3 (Cano) | 70 | 90 / 🔴 1000 | 94 / 800 | 97 / 700 |
| State 4 (SEARCH_END_CHECK) | 70 | 75 / 🔴 300 | 70 / 200 | 77 / 200 |
| State 5 (EMPLACE_BEGIN) | 66 | 283 / 1600 | 300 / 🔴 1800 | 292 / 1500 |
| State 6 (EMPLACE_END) | 66 | 257 / 700 | 246 / 700 | 250 / 🔴 900 |
| State 7 (ERASE) | 24 | 175 / 🔴 1600 | 183 / 1400 | 183 / 1400 |
| State 8 (SET NEXT) | 1101 | 33 / 100 | 37 / 100 | 35 / 100 |
| Total (Runs: 2645) | 2645 | 61 (Max 1600) | 🔴 67 (Max 🔴 2400) | 64 (Max 1500) |

### 3. Object Lifecycle & Comparison Stats (Tests 6–10, Deterministic Across All 3 Runs)

| Metric | Vs 1 (Test 6) | Vs 2 (Test 7) | Vs 3 (Test 8) | Vs 4 (Test 9) | Vs SPS (Test 10) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Key `<` (Comparisons) | 1414 | 1024 | 1079 | 1817 | 1758 |
| Key Copy / Move Ctor | 277 / 0 | 133 / 0 | 208 / 9 | 161 / 0 | 132 / 0 |
| Key Copy / Move Assign | 0 / 0 | 0 / 0 | 0 / 9 | 29 / 0 | 0 / 0 |
| Key Destructors | 169 | 25 | 109 | 53 | 24 |
| Value `==` (Comparisons) | 199 | 50 | 44 | 63 | 135 |
| Value Copy / Move Ctor | 277 / 0 | 133 / 0 | 208 / 9 | 132 / 0 | 66 / 66 |
| Value Copy / Move Assign | 27 / 0 | 0 / 0 | 20 / 9 | 1 / 0 | 1 / 0 |
| Value Destructors | 169 | 25 | 109 | 24 | 24 |


## Architectural Comparison Extended up to 100+ Content (`CustomClass`, Map-Size 0–108, `[200, 430)` Overwrite)

Side-by-side benchmark comparison of all five `interval_map` implementations (`TestVs1` through `TestVsSPS`, Tests 6–10) across three `[200, 430)` bulk-overwrite test runs (`R1 | R2 | R3`) using `CustomClass` keys and values up to `Map-Size 108`. All timings are reported in nanoseconds (`ns`); `🔴` highlights likely OS scheduling or cache jitter spikes.

> **Interval Insertion Note (`[200, 430)` Bulk Overwrite — Approx. 30 Entries Overwritten):**
> A radical range overwrite `[200, 430)` in the upper/back interval range overwrites roughly **30 existing entries** at once and extends the test sequence up to `Map-Size 108`. Across all three runs, `Vs 2` hits **10600–11100 ns** at `Map-Size 108` with Key `<` comparisons rising by **+150** (`1024` → `1174`) and destructors rising by **+46** (`25` → `71`), while `Vs 4` stays around **5400–5500 ns** at `Map-Size 108` (`+110` Key `<`, `69` value destructors) and `TestVsSPS` remains flat at **64–66 ns Avg** (`1500 ns` Max, `69` `ERASE` calls and `69` destructors).

### 1. Tests 6–9 (`Vs 1` – `Vs 4`): Execution Time Across 3 `[200, 430)` Runs (ns)

| Map-Size | Vs 1 (R1 \| R2 \| R3) | Vs 2 (R1 \| R2 \| R3) | Vs 3 (R1 \| R2 \| R3) | Vs 4 (R1 \| R2 \| R3) |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 4600 \| 4800 \| 4400 | 3000 \| 3100 \| 🔴 9000 | 2400 \| 2300 \| 2700 | 2300 \| 2200 \| 2200 |
| 2 | 1237 \| 1225 \| 1187 | 925 \| 900 \| 862 | 812 \| 812 \| 762 | 812 \| 887 \| 887 |
| 3 | 950 \| 1025 \| 1000 | 900 \| 900 \| 1000 | 775 \| 875 \| 800 | 800 \| 825 \| 775 |
| 5 | 800 \| 900 \| 900 | 500 \| 600 \| 500 | 600 \| 700 \| 600 | 800 \| 700 \| 800 |
| 6 | 1025 \| 1050 \| 1025 | 850 \| 800 \| 850 | 650 \| 650 \| 675 | 800 \| 800 \| 750 |
| 7 | 🔴 3300 \| 2862 \| 2806 | 2462 \| 2300 \| 2343 | 2418 \| 2250 \| 2300 | 2318 \| 2437 \| 2393 |
| 8 | 925 \| 925 \| 1000 | 825 \| 825 \| 825 | 650 \| 700 \| 650 | 750 \| 800 \| 775 |
| 9 | 1200 \| 1400 \| 1300 | 2000 \| 2100 \| 1900 | 1300 \| 1300 \| 1300 | 1200 \| 1200 \| 1200 |
| 10 | 1050 \| 1150 \| 1100 | 1000 \| 1000 \| 1050 | 650 \| 650 \| 650 | 750 \| 800 \| 850 |
| 12 | 700 \| 800 \| 700 | 700 \| 600 \| 600 | 400 \| 400 \| 400 | 600 \| 500 \| 600 |
| 14 | 900 \| 900 \| 800 | 700 \| 500 \| 600 | 400 \| 500 \| 🔴 1300 | 600 \| 600 \| 600 |
| 16 | 800 \| 800 \| 800 | 🔴 1000 \| 500 \| 600 | 600 \| 500 \| 500 | 600 \| 600 \| 600 |
| 18 | 800 \| 800 \| 700 | 600 \| 500 \| 500 | 400 \| 500 \| 500 | 600 \| 500 \| 600 |
| 20 | 800 \| 800 \| 800 | 600 \| 600 \| 600 | 400 \| 400 \| 500 | 600 \| 500 \| 700 |
| 22 | 800 \| 800 \| 800 | 600 \| 600 \| 600 | 500 \| 500 \| 500 | 700 \| 700 \| 700 |
| 24 | 800 \| 800 \| 900 | 600 \| 500 \| 500 | 600 \| 500 \| 700 | 400 \| 400 \| 500 |
| 26 | 800 \| 700 \| 800 | 600 \| 500 \| 500 | 500 \| 500 \| 600 | 400 \| 400 \| 500 |
| 28 | 800 \| 800 \| 700 | 600 \| 500 \| 500 | 400 \| 600 \| 600 | 500 \| 400 \| 400 |
| 30 | 700 \| 700 \| 700 | 500 \| 500 \| 500 | 500 \| 400 \| 500 | 400 \| 400 \| 400 |
| 32 | 800 \| 700 \| 700 | 600 \| 500 \| 500 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 34 | 700 \| 700 \| 700 | 600 \| 500 \| 400 | 500 \| 500 \| 500 | 400 \| 500 \| 400 |
| 36 | 800 \| 800 \| 700 | 600 \| 500 \| 400 | 500 \| 500 \| 500 | 500 \| 300 \| 400 |
| 38 | 1200 \| 1500 \| 1600 | 1300 \| 1200 \| 1100 | 1200 \| 1000 \| 1400 | 1100 \| 1400 \| 1300 |
| 40 | 700 \| 700 \| 800 | 700 \| 500 \| 500 | 600 \| 600 \| 500 | 500 \| 500 \| 400 |
| 42 | 800 \| 800 \| 800 | 600 \| 500 \| 400 | 500 \| 500 \| 500 | 400 \| 500 \| 500 |
| 44 | 900 \| 900 \| 800 | 500 \| 600 \| 400 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 46 | 800 \| 800 \| 800 | 600 \| 400 \| 400 | 500 \| 400 \| 600 | 400 \| 400 \| 400 |
| 48 | 800 \| 800 \| 800 | 600 \| 400 \| 500 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 50 | 700 \| 700 \| 700 | 600 \| 400 \| 500 | 500 \| 400 \| 500 | 400 \| 400 \| 400 |
| 52 | 700 \| 700 \| 700 | 700 \| 500 \| 500 | 500 \| 500 \| 400 | 500 \| 500 \| 400 |
| 54 | 800 \| 800 \| 800 | 700 \| 500 \| 500 | 500 \| 600 \| 500 | 400 \| 400 \| 400 |
| 56 | 900 \| 800 \| 800 | 600 \| 500 \| 500 | 400 \| 600 \| 600 | 400 \| 400 \| 400 |
| 58 | 800 \| 700 \| 700 | 700 \| 500 \| 500 | 500 \| 400 \| 400 | 300 \| 300 \| 500 |
| 60 | 800 \| 800 \| 800 | 700 \| 500 \| 600 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 62 | 800 \| 800 \| 800 | 600 \| 500 \| 500 | 500 \| 500 \| 500 | 400 \| 500 \| 400 |
| 64 | 800 \| 700 \| 800 | 600 \| 500 \| 500 | 500 \| 500 \| 500 | 300 \| 400 \| 400 |
| 66 | 800 \| 800 \| 700 | 600 \| 500 \| 500 | 500 \| 600 \| 400 | 400 \| 400 \| 500 |
| 68 | 800 \| 800 \| 800 | 700 \| 400 \| 700 | 600 \| 600 \| 500 | 400 \| 500 \| 500 |
| 70 | 900 \| 800 \| 700 | 600 \| 500 \| 700 | 600 \| 600 \| 600 | 400 \| 400 \| 400 |
| 72 | 800 \| 800 \| 800 | 600 \| 500 \| 600 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 74 | 900 \| 800 \| 800 | 700 \| 500 \| 500 | 500 \| 500 \| 400 | 400 \| 400 \| 400 |
| 76 | 800 \| 900 \| 800 | 600 \| 600 \| 500 | 500 \| 500 \| 500 | 300 \| 400 \| 300 |
| 78 | 800 \| 700 \| 800 | 700 \| 500 \| 700 | 500 \| 500 \| 500 | 400 \| 400 \| 500 |
| 80 | 800 \| 800 \| 800 | 600 \| 500 \| 🔴 900 | 500 \| 500 \| 600 | 400 \| 400 \| 300 |
| 82 | 800 \| 800 \| 800 | 600 \| 500 \| 500 | 500 \| 500 \| 500 | 400 \| 400 \| 400 |
| 84 | 700 \| 800 \| 800 | 600 \| 500 \| 400 | 500 \| 500 \| 500 | 400 \| 500 \| 400 |
| 86 | 1100 \| 1100 \| 1100 | 700 \| 600 \| 800 | 900 \| 900 \| 1100 | 3200 \| 3100 \| 2900 |
| 88 | 1200 \| 1300 \| 1300 | 🔴 1500 \| 900 \| 900 | 1000 \| 1000 \| 1000 | 3100 \| 3100 \| 3100 |
| 90 | 1000 \| 1000 \| 1000 | 600 \| 600 \| 600 | 600 \| 700 \| 700 | 2800 \| 2800 \| 2700 |
| 92 | 1000 \| 900 \| 900 | 600 \| 600 \| 600 | 600 \| 800 \| 600 | 2800 \| 2800 \| 2800 |
| 94 | 900 \| 1000 \| 1000 | 500 \| 600 \| 500 | 800 \| 800 \| 800 | 2800 \| 2700 \| 2800 |
| 96 | 1000 \| 900 \| 1200 | 500 \| 600 \| 500 | 600 \| 700 \| 700 | 🔴 10900 \| 3000 \| 2900 |
| 98 | 900 \| 1000 \| 900 | 600 \| 500 \| 600 | 700 \| 700 \| 700 | 2900 \| 3000 \| 2800 |
| 100 | 800 \| 900 \| 900 | 700 \| 500 \| 500 | 700 \| 800 \| 800 | 3000 \| 3100 \| 🔴 4000 |
| 102 | 900 \| 1000 \| 1000 | 500 \| 600 \| 600 | 800 \| 800 \| 800 | 3100 \| 3000 \| 🔴 4000 |
| 104 | 1000 \| 1000 \| 1000 | 500 \| 600 \| 600 | 700 \| 800 \| 800 | 3100 \| 3100 \| 3100 |
| 106 | 900 \| 1000 \| 1000 | 500 \| 500 \| 600 | 700 \| 800 \| 700 | 3200 \| 3100 \| 🔴 4200 |
| 108 | 3200 \| 3300 \| 3300 | 11100 \| 10800 \| 10600 | 4700 \| 4600 \| 5100 | 5400 \| 5400 \| 5500 |

### 2. Test 10 (`TestVsSPS`): State-Machine Phase Breakdown Across 3 `[200, 430)` Runs (Avg / Max in ns)

| State / Metric | Calls | Run 1 (Avg / Max) | Run 2 (Avg / Max) | Run 3 (Avg / Max) |
| :--- | :---: | :---: | :---: | :---: |
| State 0 (IDLE / Finished) | 71 | 102 / 600 | 115 / 700 | 108 / 600 |
| State 1 (INIT) | 39 | 130 / 200 | 133 / 200 | 128 / 200 |
| State 2 (SEARCH) | 1243 | 58 / 200 | 56 / 200 | 55 / 200 |
| State 3 (Cano) | 70 | 98 / 🔴 1000 | 94 / 900 | 94 / 800 |
| State 4 (SEARCH_END_CHECK) | 71 | 76 / 200 | 70 / 200 | 70 / 200 |
| State 5 (EMPLACE_BEGIN) | 66 | 315 / 1500 | 290 / 1300 | 295 / 1500 |
| State 6 (EMPLACE_END) | 66 | 225 / 500 | 240 / 500 | 243 / 700 |
| State 7 (ERASE) | 69 | 137 / 1500 | 136 / 1500 | 136 / 1500 |
| State 8 (SET NEXT) | 1203 | 41 / 100 | 41 / 100 | 40 / 100 |
| Total (Runs: 2898) | 2898 | 66 (Max 1500) | 65 (Max 1500) | 64 (Max 1500) |

### 3. Object Lifecycle & Comparison Stats (Tests 6–10, Deterministic Across All 3 `[200, 430)` Runs)

| Metric | Vs 1 (Test 6) | Vs 2 (Test 7) | Vs 3 (Test 8) | Vs 4 (Test 9) | Vs SPS (Test 10) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Key < (Comparisons) | 1433 | 1174 | 1148 | 1927 | 1867 |
| Key Copy / Move Ctor | 279 / 0 | 134 / 0 | 211 / 10 | 162 / 0 | 132 / 0 |
| Key Copy / Move Assign | 0 / 0 | 0 / 0 | 0 / 10 | 30 / 0 | 0 / 0 |
| Key Destructors | 216 | 71 | 158 | 99 | 69 |
| Value == (Comparisons) | 204 | 53 | 48 | 65 | 137 |
| Value Copy / Move Ctor | 279 / 0 | 134 / 0 | 211 / 10 | 132 / 0 | 66 / 66 |
| Value Copy / Move Assign | 28 / 0 | 0 / 0 | 21 / 10 | 2 / 0 | 2 / 0 |
| Value Destructors | 216 | 71 | 158 | 69 | 69 |