---
title: "2018 Ford F-150 Owner's Guide & Vehicle Report"
source_url: "https://www.linkedin.com/in/williamlipford"
source_type: other
author: "Will Lipford"
channel: "Generals of Chaos"
topics: ["ford-f150", "obd-ii", "diagnostics", "vehicle-maintenance", "ecoboost"]
tags: ["ford", "f-150", "obd-ii", "diagnostics", "ecoboost", "emissions", "maintenance", "recalls"]
difficulty: intermediate
date: 2026-12-01
standards_cited: ["SAE J1979 / ISO 15031-5", "SAE J2012 / ISO 15031-6", "SAE J1962", "SAE J1930", "ISO 15765-4", "ISO 11898", "SAE J2284", "40 CFR Part 86 / CARB OBD-II", "SAE J300", "API SN Plus / SP", "ILSAC GF-5 / GF-6A", "Ford WSS-M2C946-B1", "Ford WSS-M2C949-A (MERCON ULV)", "Ford WSS-M2C942-A", "Ford WSS-M97B44-D2", "FMVSS 116 / Ford WSS-M6C65-A2", "SAE/USCAR-36", "SAE J2863", "NHTSA vPIC"]
duration: "79 pages"
pdf: guide.pdf
---

# 2018 Ford F-150 Owner's Guide & Vehicle Report

A GoC field report and owner's guide for one truck: a 2018 Ford F-150 SuperCrew 4x2 with the second-generation 2.7-liter twin-turbo EcoBoost and 10-speed automatic, prepared for **Robert Rayment** by **Will Lipford · Generals of Chaos**. Built around an Innova All-System Scan (#129) taken on November 28, 2026, at 161,947 miles (VIN 1FTEW1CP1JFC23293).

**PDF:** [Download this guide (PDF)](guide.pdf)

| | |
| --- | --- |
| **Vehicle** | 2018 Ford F-150 SuperCrew · 4x2 · 2.7L EcoBoost V6 · 10-speed automatic |
| **VIN** | 1FTEW1CP1JFC23293 (check digit valid; decoded via [NHTSA vPIC](https://vpic.nhtsa.dot.gov/)) |
| **Odometer** | 161,947 mi (≈19,500 mi/yr over ~8.3 years, judgment) |
| **Built** | Dearborn, MI |
| **Scan** | Innova All-System Scan #129, November 28, 2026 (4 min 35 s live-data recording) |
| **Prepared** | November 30, 2026 · Edition 1 |
| **Author** | Will Lipford · Generals of Chaos · [linkedin.com/in/williamlipford](https://www.linkedin.com/in/williamlipford) |
| **Difficulty** | Intermediate — written for the owner, with shop-level diagnostic flowcharts |

!!! warning "Important — please read"

    This is an independent guide prepared by Generals of Chaos. It is not a Ford publication and is not a substitute for Ford's owner's manual, Ford service information or a qualified technician. Diagrams are original illustrations drawn for this guide and are labeled illustrative. Always support the truck on rated jack stands, wear eye protection, and follow the torque and fluid specs printed in Ford's documentation for this VIN. Recall status must be confirmed by VIN at [nhtsa.gov/recalls](https://www.nhtsa.gov/recalls) and with a Ford dealer.

    Where a spec comes from Ford, the guide says so. Where something is an opinion or an educated read of the data, it is marked as **judgment**. Where a number could not be confirmed with confidence, it is tagged **VERIFY** so you know to check the door-jamb label, the owner's manual or a Ford dealer before relying on it.


## A Field Manual for Your Truck {: #welcome }

Robert — this guide was put together for one truck: your 2018 F-150 SuperCrew with the 2.7-liter twin-turbo EcoBoost, VIN ending in 23293. It is part owner's manual, part health report, and part shop notebook, built around a full scan of the truck taken on November 28, 2026.

Everything here is written for this specific configuration — rear-wheel drive (4x2), the second-generation 2.7L engine, the 10-speed automatic, and 161,947 miles on the clock. Where a spec comes from Ford, the guide says so. Where something is an opinion or an educated read of the data, it is marked as **judgment**. Where a number could not be confirmed with confidence, it is tagged **VERIFY** so you know to check the door-jamb label, the owner's manual or a Ford dealer before relying on it.

### How to use this guide

#### If you only have five minutes

Read the [Executive Summary & Health Scorecard](#exec). It tells you what is wrong, what is not, what to do first and roughly what it costs.

#### If a light comes on

Go to [Code Lookup](#codes), find the code, then follow the matching troubleshooting chapter. Each one has a flowchart you can follow step by step.

#### When it is time for service

Part III covers oil, tires, fluids, lubrication and the turbo engine's specific needs, with the correct Ford fluid specs and part numbers. Part V lists local Sumter parts stores and the Ford dealer.

#### Reading the callouts

!!! tip "Tip"
    Practical shortcuts and tricks that save time or money.

!!! warning "Warning"
    Safety items, or mistakes that can break something expensive.

!!! note "Judgment"
    An expert read of the data — reasoned, but not a Ford specification.

!!! example "Overkill"
    Above-and-beyond options. Nice to have, never required.


## Table of Contents {: #toc }

**Part I · The Truck**

- [A Field Manual for Your Truck](#welcome)
- [01 Executive Summary & Health Scorecard](#exec)
- [02 Vehicle Identity & Specifications](#identity)
- [03 Make & Model Background](#background)
- [04 How the 2018 F-150 Has Held Up](#heldup)
- [05 Mileage Assessment: Life at 162,000 Miles](#mileage)
- [06 Recalls, Service Bulletins & the Local Dealer](#recalls)

**Part II · Diagnostics**

- [07 Innova All-System Scan Results](#scan)
- [08 Live Sensor Data — Expert Interpretation](#live)
- [09 Code Lookup & Meanings](#codes)
- [10 Troubleshooting: Catalysts, O2 Sensors & Fuel Trim](#ts-cat)
- [11 Troubleshooting: Active Grille Shutter (P05B0)](#ts-shutter)
- [12 Troubleshooting: Network U-Codes & Battery](#ts-net)
- [13 Troubleshooting: Radio, SYNC & Audio (U3000)](#ts-audio)
- [14 Emissions Readiness & the Drive Cycle](#readiness)

**Part III · Maintenance**

- [15 The 160,000-Mile Maintenance Plan](#schedule)
- [16 Oil Changes Done Right](#oil)
- [17 Tires, Rotation & Torque](#tires)
- [18 Chassis & Body Lubrication](#lube)
- [19 Drivetrain: 10R80, Rear Axle & Driveshaft](#drivetrain)
- [20 Cooling System](#cooling)
- [21 Turbo Maintenance & Common 2.7L Issues](#turbo)
- [22 Interior Care](#interior)
- [23 Washing, Cleaning & Protection](#wash)
- [24 Towing Like a Pro](#towing)

**Part IV · Upgrades**

- [25 Performance Options](#perf)
- [26 Overkill Options](#overkill)

**Part V · Resources**

- [27 Parts, Tools & Local Stores in Sumter, SC](#parts)
- [28 Schematics & Diagram Library](#schematics)
- [29 Maintenance Record Log](#logs)
- [30 Industry Standards & Best Practices](#standards)
- [31 Glossary](#glossary)
- [32 References & Sources](#refs)
- [From the Team: GoC, PiD & Will Lipford](#ads)

## Part I · The Truck

*What this F-150 is, where it came from, how the generation has aged, and what 162,000 miles means for the road ahead.*

## 01 Executive Summary {: #exec }

Bottom line: this is a high-mileage but fundamentally healthy truck. The engine is running, cooling and boosting normally, there are no misfires, and the safety systems (ABS, airbags, tire-pressure monitoring) report clean. The two things that need attention are the **catalytic converters** (both banks flagged for low efficiency) and a **mild lean fuel-trim tendency** that should be checked before anyone spends money on converters.

| | | |
| --- | --- | --- |
| **Engine codes** | **3** | P0420 · P0430 (permanent) · P05B0 |
| **Network / body codes** | **3** | U3000-42 · U0121 · U0100 (history) |
| **Safety systems** | **CLEAN** | ABS · SRS · TPMS — no codes |
| **Emissions readiness** | **NOT READY** | CAT · EVAP · O2S incomplete |
| **Odometer** | **161,947** | ≈19,500 mi/yr over ~8.3 years (judgment) |
| **Open recalls (dealer)** | **0*** | *per Innova; confirm by VIN at NHTSA & Ford |

### Health scorecard

| Grade | Area | Reading |
| --- | --- | --- |
| **A−** | **Engine mechanical** | No misfire codes; misfire monitor complete. Idle 548–~700 rpm, smooth load response. Judgment from scan data — no compression or leak-down test performed. |
| **A** | **Cooling** | Coolant 183–201°F (avg 194°F) in a short ~56°F drive. Thermostat control looks normal. |
| **A−** | **Turbo & charge air** | Charge-air temp after intercooler 70–113°F; MAP up to 51 inHg absolute under load. No boost codes. |
| **B−** | **Fuel trim / air metering** | Long-term trims +6.5% (B1) and +8.2% (B2), B2 peaking at +14%. Mild lean tendency on both banks — check for vacuum/intake leaks, PCV, purge valve, MAF. |
| **C** | **Emissions / catalysts** | Permanent P0420 + P0430. CAT, EVAP and O2 monitors incomplete. South Carolina has no emissions test, but these codes matter for efficiency and resale. |
| **B** | **Grille shutter** | P05B0 — shutter "B" did not reach its stop. Usually debris, a broken vane or a tired actuator. Low urgency. |
| **B** | **Network & electrical** | U0121 (power steering ↔ ABS) current; U0100 (modem ↔ PCM) history. Classic signs of a low-voltage event — test the battery first. |
| **B** | **Audio / infotainment** | U3000-42 memory failure in the audio module. Start with resets and a software update; only replace if symptoms persist. |
| **A** | **Safety systems** | ABS, airbag (SRS) and TPMS modules report no trouble codes. 13 modules scanned. |

Grades are GoC judgment based on one scan and a 4 min 35 s live-data recording; they are a planning aid, not an inspection certificate.

### Action plan — in priority order

| # | Action | Why | Urgency | Rough cost |
| --- | --- | --- | --- | --- |
| 1 | **Confirm recalls by VIN** at nhtsa.gov/recalls and with Crossroads Ford of Sumter (Service 803-866-4932). Ask specifically about 25V-236 (brake master cylinder) and 21V-983 (tailgate latch). | Recall repairs are free; two apply to 2018 F-150s broadly. | Now | $0 |
| 2 | **Battery & charging test**; clean/tighten grounds; then clear all module codes and rescan after a few days. | U-codes often trace to voltage dips. Cheap to rule out. | This month | Free test; battery ≈$200–300 if needed **VERIFY** |
| 3 | **Lean-trim check**: smoke-test intake/PCV, inspect purge valve, clean the MAF sensor, check charge-pipe couplers. | A lean condition can contribute to catalyst codes — fix causes before converters. | This month | $0–150 DIY; shop smoke test ≈$100–200 **VERIFY** |
| 4 | **160k service**: oil & filter (FL-2062), cabin filter, engine air filter, tire rotation, lubrication, inspections. Spark plugs if not done near 100k. | Due now per Innova's 160k list and Ford intervals. | Now | Innova estimate ≈$2,054 for the full list |
| 5 | **Catalyst diagnosis**: graph upstream vs downstream sensors after items 2–4; replace converter(s) only if confirmed. | Permanent codes clear only after a verified repair. | Next 1–3 mo | Innova: ≈$1,360 per converter job estimate |
| 6 | **Grille shutter**: inspect and clean; replace actuator only if code returns. | Minor efficiency/warm-up effect. | When convenient | $0–$300 **VERIFY** |
| 7 | **Audio module**: soft reset → master reset → SYNC software update. | U3000-42 is often cured by software. | When convenient | $0 DIY |

!!! note "Judgment — the big picture"
    At almost 162,000 miles, a second-generation 2.7L EcoBoost with no misfires, normal coolant and charge-air temperatures, healthy fuel-rail pressure and only emissions-side codes is in better shape than many trucks of its age. Treat the catalyst codes as a diagnosis project, not an automatic $1,300+ purchase: the combination of positive fuel trims on *both* banks and converter codes on *both* banks points first to a shared upstream cause or simple age, and the data alone cannot tell which.

## 02 Vehicle Identity & Specs {: #identity }

The Vehicle Identification Number tells the story of how this truck left the factory. It was decoded through the NHTSA vPIC database, which confirmed that the 9th-digit check digit is valid, so the VIN is internally consistent.

![VIN anatomy for 1FTEW1CP1JFC23293 (original GoC illustration).](fig/vin.svg){: #f-vin }

*VIN anatomy for 1FTEW1CP1JFC23293 (original GoC illustration).*

<table><thead><tr><th colspan="2">Factory identity</th></tr></thead><tbody><tr><td>Year / make / model</td><td><strong>2018 Ford F-150</strong></td></tr><tr><td>Cab / body</td><td>SuperCrew (crew cab), pickup; "regular" bed per decode (5.5-ft box is the common SuperCrew bed <strong>VERIFY</strong>)</td></tr><tr><td>Drive</td><td>4x2 — rear-wheel drive</td></tr><tr><td>Engine</td><td>2.7L EcoBoost twin-turbo V6, DOHC 24-valve, port + direct injection, variable cam timing, ≈165 cu in (2,700 cc)</td></tr><tr><td>Rated output</td><td>325 hp @ 5,000 rpm · 400 lb-ft @ 2,750 rpm (Ford, 2018)</td></tr><tr><td>Transmission</td><td>10R80 10-speed automatic (2018 2.7L pairing; confirm by door-label code)</td></tr><tr><td>Fuel</td><td>Gasoline</td></tr><tr><td>Assembly plant</td><td>Dearborn, Michigan</td></tr><tr><td>Brakes</td><td>Hydraulic, 4-wheel disc with ABS</td></tr><tr><td>GVWR class</td><td>Class 2E: 6,001–7,000 lb (NHTSA vPIC)</td></tr><tr><td>Ship weight</td><td>4,487 lb (VIN decode)</td></tr><tr><td>Base MSRP (new)</td><td>$34,245 (VIN decode)</td></tr><tr><td>TPMS</td><td>Direct (sensors in each wheel)</td></tr><tr><td>Airbags</td><td>Front 1st row; side 1st &amp; 2nd rows (vPIC)</td></tr></tbody></table>

<table><thead><tr><th colspan="2">Service essentials</th></tr></thead><tbody><tr><td>Engine oil</td><td>SAE 5W-30 meeting Ford <strong>WSS-M2C946-B1</strong> (later 2018 printings; early printings list -A). Motorcraft XO-5W30-QSP.</td></tr><tr><td>Oil capacity</td><td><strong>6.0 qt (5.7 L)</strong> with filter</td></tr><tr><td>Oil filter</td><td>Motorcraft <strong>FL-2062</strong> (2.7L) — <em>not</em> FL-500S, which is the 3.3L/3.5L/5.0L filter</td></tr><tr><td>Engine air filter</td><td>Motorcraft FA-1883</td></tr><tr><td>Cabin air filter</td><td>Motorcraft FP-79</td></tr><tr><td>Spark plugs</td><td>Motorcraft SP-542 (later superseded; ask parts counter) <strong>VERIFY</strong></td></tr><tr><td>Transmission fluid</td><td>Motorcraft MERCON ULV (XT-12-QULV), WSS-M2C949-A; ≈13.1 qt dry fill</td></tr><tr><td>Rear axle</td><td>Motorcraft SAE 75W-85 synthetic hypoid (XY-75W85-QL), WSS-M2C942-A</td></tr><tr><td>Coolant</td><td>Motorcraft Orange prediluted VC-3DIL-B, WSS-M97B44-D2</td></tr><tr><td>Brake fluid</td><td>DOT 4 LV, Motorcraft PM-20, WSS-M6C65-A2</td></tr><tr><td>A/C refrigerant</td><td>R-1234yf (dealer/shop service only)</td></tr><tr><td>Fuel tank</td><td>26.0 gal (SuperCrew std); 36.0 gal optional</td></tr><tr><td>Tires</td><td>245/70R17 (XL SuperCrew 4x2 standard; VIN decode reads "17R245") <strong>VERIFY</strong></td></tr><tr><td>Lug nut torque</td><td><strong>150 lb-ft (204 Nm)</strong>, M14 × 1.5</td></tr></tbody></table>

!!! tip "Tip — the door-jamb label is the boss"
    The Safety Compliance Certification Label on the driver's door pillar lists the exact tire size and pressure, GVWR, the transmission code and the axle code. Photograph it and keep the photo on your phone; parts counters will ask for it.

!!! note "Judgment — which trim is this?"
    The base MSRP of $34,245, the 17-inch 245/70R17 tire size and the 2.7L engine are consistent with an **XL** SuperCrew 4x2 equipped with the optional 2.7L EcoBoost. Ford's trim isn't encoded directly in the VIN, so confirm with the window sticker (a Ford dealer can reprint it from the VIN) before ordering trim-specific parts.

## 03 Make & Model Background {: #background }

The F-Series has been America's best-selling pickup line for decades, and the 13th generation (model years 2015–2020) was the most radical change in its history: an aluminum-bodied truck riding on a high-strength steel frame, powered mostly by small, turbocharged engines.

### The 13th generation (2015–2020)

When Ford launched the 2015 F-150, it moved the cab, bed, doors, hood and tailgate from steel to a high-strength, military-grade aluminum alloy (Ford's description). Ford said the change cut up to roughly 700 lb compared with the previous truck, which it used to improve payload, towing and fuel economy. The fully boxed frame underneath remained steel, using more high-strength steel than before.

The aluminum body brought real ownership advantages — it does not rust like steel when the paint is chipped — and a few quirks. Aluminum reacts with steel fasteners and road salt (galvanic corrosion), and body repair requires shops with aluminum-specific tools and training. For an owner in South Carolina, the practical takeaways are simple: keep the underside rinsed, touch up deep chips, and choose an aluminum-certified body shop for collision work.

### The 2018 refresh

Model year 2018 was the mid-cycle update, and it was a big one under the skin:

- **New face and tail.** Redesigned grille, headlamps, front bumper, tailgate and taillamps.
- **Powertrain overhaul.** Ford described the 2018 lineup as its most advanced F-150 powertrain lineup ever. A new 3.3L V6 became the base engine; the 5.0L V8 was updated; the 2.7L and 3.5L EcoBoost engines got second-generation designs; a 3.0L Power Stroke diesel followed later in the model year.
- **10-speed automatic everywhere except the 3.3L.** The 10R80, co-developed by Ford and GM, became the transmission behind the 2.7L EcoBoost for 2018. The base 3.3L kept the 6-speed.
- **Auto Start-Stop standard** across F-150 engines (Ford press release, Aug 2017). It shuts the engine off at stops to save fuel and can be switched off with a dash button each drive.

### The second-generation 2.7L EcoBoost

The 2.7L "Nano" twin-turbo V6 arrived in 2015. For 2018 Ford released a second-generation version, and the most important change for a long-term owner is fuel delivery: the 2018 engine uses **both port fuel injection and direct injection**. Ford's 2018 announcements and contemporary road tests (Car and Driver, MotorTrend, KBB) all confirm the dual-injection setup, and Ford rated the engine at **325 hp and 400 lb-ft** — 25 lb-ft more torque than the first-generation engine.

#### Why dual injection matters

Direct injection sprays fuel straight into the cylinder, which allows higher compression and better efficiency, but it means fuel never washes over the back of the intake valves. Over time oil vapor from the crankcase ventilation can bake onto those valves as carbon. Port injectors spray upstream of the valves, keeping them cleaner. The 2018-and-later 2.7L uses port injection at lighter loads and direct injection when needed, which is why carbon buildup is much less of a concern on this truck than on a 2015–2017 2.7L.

#### Other second-gen changes (reported)

- Dual-chain cam drive and revised variable cam timing (VCT).
- Electronically controlled variable-displacement oil pump.
- Revised turbochargers.
- Composite (plastic) lower oil pan retained from the first generation.

Sources: Ford Media Center (2017), MotorTrend, Car and Driver, motorreviewer.com engine profile. Detailed internal changes are as reported by those sources **VERIFY**.

![2.7L EcoBoost top view showing Bank 1 (passenger side, cylinders 1-2-3) and Bank 2 (driver side, cylinders 4-5-6). Illustrative.](fig/engine_layout.svg){: #f-engine }

*2.7L EcoBoost top view showing Bank 1 (passenger side, cylinders 1-2-3) and Bank 2 (driver side, cylinders 4-5-6). Illustrative.*

!!! tip "Tip — "Bank 1" vs "Bank 2""
    Ford defines Bank 1 as the side containing cylinder 1. On this engine that is the passenger side. So **P0420 = passenger-side converter** and **P0430 = driver-side converter**. "Sensor 1" is upstream (before the converter), "Sensor 2" is downstream (after it).

## 04 How It Has Held Up {: #heldup }

Eight years and many millions of trucks later, the 2018 F-150 has a reputation that is generally solid, with a short, well-known list of weak spots. Knowing them helps you spot problems early.

### Reliability snapshot

Owner reports and independent reviews generally rate the second-generation 2.7L EcoBoost as one of the more durable engines in the 13th-generation lineup, especially in 2018-and-later form with port injection. The most-discussed problems on these trucks are not catastrophic engine failures; they are transmission shift quality, a handful of leak-prone parts and electronics.

As a quick, objective cross-check, the NHTSA complaints database lists **111 owner complaints** for the 2018 F-150 (all engines and configurations) as of this report. About **63** of them mention the transmission, and many describe harsh, delayed or unexpected shifts and downshifts. Engine and electrical complaints follow far behind.

| Area | What owners report | What it means for this truck |
| --- | --- | --- |
| **10R80 shift quality** | Harsh or clunky shifts, especially 1–2–3; occasional unexpected downshifts. Often improved with software updates and an adaptive relearn. | Ask the dealer whether the transmission software is current. A fluid service plus relearn can help at this mileage. |
| **Oil pan leaks (2.7L)** | The composite oil pan and its sealant joint can seep. Ford has issued service guidance for 2.7L pan leaks. | Look for oil on the pan rail at each oil change. A wet pan is a reseal or pan job, not an emergency. |
| **Cam phasers / VCT** | A brief rattle on cold start from the front of the engine on some EcoBoost engines. Ford issued bulletins for the 2.7L on some models (e.g. TSB 23-2049 for 2019–2023 Edge/Nautilus). | Listen on cold mornings. A 2–5 second rattle at start-up is worth mentioning to the dealer. |
| **Coolant seepage** | Water pump and coolant-line seepage at higher mileage. | Check the degas bottle monthly; look for orange crust at the front of the engine. |
| **Electronics** | SYNC freezes, audio dropouts, module communication codes after battery issues. | Matches your U3000/U0121/U0100 pattern — start with the battery. |
| **Body** | Aluminum resists rust, but steel fasteners and some steel parts (frame, hitch, brake lines) still corrode. | Rinse the underside, especially after beach trips. |

!!! note "Judgment"
    Compared with the first-generation 2.7L (2015–2017), the 2018 engine's port injection removes the biggest long-term worry (intake carbon), and nothing in this truck's scan suggests turbo, oil-pressure or timing problems. The weak points to watch at this mileage are seals and gaskets, ignition parts and the emissions hardware that is already flagging.

### Fuel economy & ownership costs

EPA ratings depend on configuration; look up this exact truck at fueleconomy.gov rather than relying on a single number. In real life, a 2.7L 4x2 SuperCrew that is driven gently on the highway typically does noticeably better than one used for short trips or towing. A gradual drop in fuel economy is one of the early signs of the lean-trim and catalyst issues discussed in Part II, so tracking it in the [fuel log](#logs) is genuinely useful.

## 05 Mileage Assessment {: #mileage }

161,947 miles is high for an eight-year-old truck — roughly 19,500 miles a year, compared with a U.S. average closer to 13,000–14,000 (judgment based on FHWA-style averages). High-mileage trucks that spent their life on the highway often age better than low-mileage trucks used for short trips.

![Typical service-life windows compared with this truck's mileage (GoC judgment; not Ford specifications).](fig/life.svg){: #f-life }

*Typical service-life windows compared with this truck's mileage (GoC judgment; not Ford specifications).*

### What 162k means, system by system

| System | Status | Assessment |
| --- | --- | --- |
| Engine core | Healthy | No misfires and normal temperatures. Many 2.7L engines exceed 200k with regular oil changes. Consider an oil analysis (see Overkill) to get a baseline. |
| Spark plugs & coils | Likely due | Ford's normal schedule replaces plugs at 100,000 mi. If there's no record of plugs since ~100k, they're due by 160k under severe use. Innova predicts a 13% chance of plug/coil work in the next 12 months. |
| Catalytic converters | Flagged | Permanent P0420/P0430. Converters often last 150k+; failure is accelerated by misfires, oil consumption and lean/rich running. |
| O2 sensors | Aging | Innova predicts 15% chance of O2 sensor replacement — the highest on its list. Original sensors at 162k respond more slowly. |
| Transmission | Service | Ford's normal interval for 10R80 fluid and filter is 150,000 mi. If it has never been done, it's due now. |
| Rear axle | Service | Ford's normal schedule also lists rear-axle fluid at 150,000 mi. Severe/towing use needs it sooner. |
| Coolant | Check records | Ford: first change at 100k mi or 6 years, then every 50k/3 years — so a second change is due around 150k. |
| Brakes | Inspect | Pads and rotors have probably been replaced at least once. Measure, don't guess. Also check the brake recalls (Chapter 06). |
| Suspension & steering | Inspect | Shocks, ball joints, tie-rod ends and bushings wear gradually. A bouncy ride or clunks over bumps are clues. |
| Turbos | Normal | No boost codes, normal charge-air temps. Innova predicts only 2–3% chance of turbo or wastegate work. |

!!! tip "Tip — buy-in-bulk maintenance"
    Doing the 150k–160k group together (transmission, axle, coolant, plugs) saves labor and gives you a known baseline for the next 100,000 miles. Keep every receipt in the [record log](#logs); documented maintenance adds real resale value on a high-mileage truck.

## 06 Recalls, Bulletins & Dealer {: #recalls }

Innova reported **0 open dealer recalls** for this VIN, plus **33 NHTSA recalls** and **515 technical service bulletins** at the model level. Model-level means "all 2018 F-150s", not this specific truck. The table below narrows NHTSA's list to what can apply to a 2.7L, 4x2, 10-speed SuperCrew.

The live NHTSA recalls API (queried Nov 30, 2026 for make=Ford, model=F-150, year=2018) returned **19 campaigns**. Innova's count of 33 likely includes related or superseded campaigns and other F-Series variants; the difference does not change the advice: **check this VIN**.

### Recalls that can apply to this configuration

| NHTSA # | Ford # | Component | Issue & remedy (summarized from NHTSA) |
| --- | --- | --- | --- |
| **25V-236** | 25S37 | Brake master cylinder | 2017–2018 F-150: master cylinder may leak fluid from the front circuit into the booster, reducing braking. Dealer replaces master cylinder (and booster if leaking). Expansion of 22V-150. Letters mailed Sept 2025. |
| **21V-983** | 21S53 | Tailgate latches | 2018 F-150 manual & power-release tailgates may unlatch while driving. Dealer replaces both latches. |
| **18V-213** | 18S09 | 10-speed transmission | Park roll pin may be missing, so the truck could roll in Park. Dealer inspects and installs pin. *Always set the parking brake.* |
| **18V-214** | 18S10 | Shift cable clip | Shift cable clip may not be seated, so gear may not match the lever. Dealer inspects/seats clip. |
| **18V-568** | 18S27 | Seat-belt pretensioner | 2015–2018 Regular & SuperCrew: pretensioner sparks could ignite B-pillar insulation in a crash. Dealer removes insulation and adds heat-resistant tape. |
| **19V-633** | 19C07 | Front seat recliner | Manual recliners may be missing a pawl, weakening the seat back. Dealer inspects/replaces (manual seats only). |
| **21V-155** | 21S10 | Continental tires | Some original-equipment Continental tires were over-cured and may fail. Only relevant if original tires are still fitted (unlikely at 162k). |
| **18V-894 / 19V-278** | 18S45 | Block heater cable | Only trucks with an engine block heater. Corroded cable could short. Dealer disables/replaces cable. |
| **20V-097 / 26V-373** | 20C03 | LED headlamp DRL | High-series LED headlamps with Autolamp only. DRLs may stay bright. 26V-373 (June 2026) re-covers trucks repaired incorrectly under 20V-097. |
| **24V-852** | 24C39 | Airbag warning label | Dashboard airbag label may be missing; Ford mails labels. |

**Not applicable to this truck** (different engine/body): 18V-392 & 17V-672 & 22V-150 (3.5L EcoBoost), 17V-669 & 26V-375 (3.3L with 6-speed), 17V-598 (Raptor SuperCab), 21E-027 (aftermarket MOOG ball joint, only if that part was installed). Ford customer service for recalls: **1-866-436-7332**.

!!! warning "Verify by VIN — every time"
    Recall applicability depends on build date and equipment. Enter **1FTEW1CP1JFC23293** at **nhtsa.gov/recalls** and at **ford.com/support/recalls**, and ask the dealer service desk to run an OASIS report, which also lists open Field Service Actions and Customer Satisfaction Programs that NHTSA doesn't show. New recalls can be issued at any time — 26V-373 was added in June 2026.

### Technical Service Bulletins (TSBs)

TSBs are Ford's repair instructions for known issues. They are not free repairs like recalls, but they tell a technician exactly how Ford wants a problem fixed. With 515 bulletins on the model, ask the dealer to check TSBs that match a *symptom*: transmission shift quality, oil pan leaks, cam-phaser rattle, SYNC/audio faults, grille shutter faults and catalyst-efficiency codes. Many are also searchable by VIN at nhtsa.gov.

### Your local Ford dealer

<table><thead><tr><th colspan="2">Crossroads Ford of Sumter</th></tr></thead><tbody><tr><td>Address</td><td>950 North Main Street, Sumter, SC 29150</td></tr><tr><td>Service</td><td><strong>803-866-4932</strong></td></tr><tr><td>Parts</td><td>803-877-6993</td></tr><tr><td>Sales</td><td>803-887-3836</td></tr><tr><td>Web</td><td>crossroadsfordsumter.com</td></tr></tbody></table>

Verified on the dealer's own contact page, Nov 30, 2026. Older listings show "McLaughlin Ford" at the same address.

#### What to ask the service advisor

1. "Please run an OASIS report on VIN 1FTEW1CP1JFC23293 for open recalls, FSAs and programs."
2. "Is the PCM and transmission software current?"
3. "Are there TSBs for P0420/P0430, P05B0 or U3000 on this truck?"
4. "Can you reprint the window sticker?"


## Part II · Diagnostics

*The scan, the live data and a step-by-step plan for every code on this truck — with flowcharts you can follow in the driveway.*

## 07 All-System Scan Results {: #scan }

Innova All-System Scan, report #129, run November 28, 2026 at 161,947 miles. Thirteen "other system" modules were scanned in addition to the engine, ABS, airbag and tire-pressure systems.

### Emissions readiness

Readiness monitors are self-tests the engine computer runs during normal driving. A monitor shows "incomplete" until its test has run since the last time codes were cleared or the battery was disconnected — or, as here, when a fault keeps the test from passing.

| Monitor | What it tests | Status |
| --- | --- | --- |
| **CAT** — Catalyst | Converter oxygen-storage efficiency, using the downstream O2 sensors | Incomplete |
| **EVAP** — Evaporative system | Fuel-vapor system for leaks and purge/vent valve function | Incomplete |
| **O2S** — Oxygen sensors | Sensor response speed and range | Incomplete |
| **HTR** — O2 sensor heaters | Heater circuits that bring sensors to operating temperature | Complete |
| **EGR** — Exhaust gas recirculation | EGR flow / control (on this engine largely via cam timing) | Complete |
| **MIS** — Misfire | Crankshaft speed variations that indicate misfire | Complete |
| **FUE** — Fuel system | Fuel trim within limits | Complete |
| **CCM** — Comprehensive components | Sensor and actuator circuits | Complete |

!!! tip "Good news for South Carolina"
    South Carolina does not require periodic emissions or safety inspections for passenger vehicles (SCDMV; KBB state list) **VERIFY** if the truck is ever registered in another state. "Not ready" won't block registration here, but the underlying codes still cost fuel economy and resale value.

### Trouble codes found

| Code | Module | Description | Type / status |
| --- | --- | --- | --- |
| **P0420** | Engine (OBD2) | Catalyst System Efficiency Below Threshold (Bank 1) | Permanent |
| **P0430** | Engine (OBD2) | Catalyst System Efficiency Below Threshold (Bank 2) | Permanent |
| **P05B0-00** | Engine (OEM) | Active Grille Air Shutter B Position Sensor Minimum/Maximum Stop Performance | Confirmed |
| **U3000-42** | Audio Control Module | Control Module — General Memory Failure | Current |
| **U0121-00** | Power Steering Control Module | Lost Communication With ABS Control Module A | Current |
| **U0100-00** | Telematic Control Unit | Lost Communication With ECM/PCM A | Not current |

**Systems with no codes:** ABS, SRS (airbags), TPMS, Accessory Protocol Interface Module (SYNC), Battery Energy Control Module B, DC-to-DC Converter, Gateway Module A, Occupant Classification, Parking Aid, Passenger Front Door, Steering Column Control, Transfer Case Control Module (listed by the tool even though this is a 4x2) and Trailer Module.

!!! note "What "permanent" means"
    Permanent DTCs (a 2010-era OBD-II requirement) cannot be erased with a scan tool or by disconnecting the battery. They clear only after the engine computer re-runs the failed test and passes it — proof the repair worked. So do not "clear and hope"; fix, then drive the monitor to completion.

### Warranty status

All factory coverage on a 2018 has expired by time and mileage: basic 3 yr/36k, powertrain 5 yr/60k, roadside 5 yr/60k, corrosion 5 yr. Innova lists an emissions warranty of 8 yr/80k for certain parts; that too has expired at 162k. The federal 8-year/80,000-mile warranty on major emissions components such as the catalytic converter applies only within those limits.

## 08 Live Sensor Data {: #live }

Recorded November 28, 2026 at 5:15 PM, 4 minutes 35 seconds, ambient about 56°F, transcribed from the Innova app. The drive covered idle, city speeds up to 47 mph and several moderate accelerations — a good, realistic sample.

![Engine and fuel parameters: min/avg/max against typical ranges for this kind of drive.](fig/live_engine.svg){: #f-live1 }

*Engine and fuel parameters: min/avg/max against typical ranges for this kind of drive.*

![Emissions, charge-air and sensor parameters. Wideband upstream sensors read in milliamps (0 mA ≈ stoichiometric).](fig/live_emis.svg)

*Emissions, charge-air and sensor parameters. Wideband upstream sensors read in milliamps (0 mA ≈ stoichiometric).*

### Full data table

<table><thead><tr><th>Parameter (PID)</th><th>Min</th><th>Avg</th><th>Max</th><th>Read</th></tr></thead><tbody><tr><td>Calculated load</td><td>12.2%</td><td>38.0%</td><td>84.7%</td><td>Normal for mixed city driving</td></tr><tr><td>Absolute load</td><td>7.8%</td><td>34.7%</td><td>153.7%</td><td>&gt;100% = boost; normal for a turbo engine</td></tr><tr><td>Engine coolant temp</td><td>183°F</td><td>194°F</td><td>201°F</td><td>Normal</td></tr><tr><td>Short-term fuel trim B1 / B2</td><td>−9.4 / −7.8%</td><td>−0.52 / −0.08%</td><td>8.6 / 10.9%</td><td>Normal moment-to-moment correction</td></tr><tr><td>Long-term fuel trim B1</td><td>−1.6%</td><td>+6.47%</td><td>11.7%</td><td>Lean tendency</td></tr><tr><td>Long-term fuel trim B2</td><td>2.3%</td><td>+8.22%</td><td>14.1%</td><td>Lean tendency</td></tr><tr><td>MAP (absolute)</td><td>6 inHg</td><td>17.2 inHg</td><td>51 inHg</td><td>Baro 30 inHg → peak ≈ 21 inHg (≈10 psi) boost</td></tr><tr><td>Engine speed</td><td>548 rpm</td><td>1,228 rpm</td><td>2,920 rpm</td><td>548 rpm idle low point is normal</td></tr><tr><td>Vehicle speed</td><td>0 mph</td><td>19.4 mph</td><td>47 mph</td><td>City drive</td></tr><tr><td>Spark advance</td><td>−4°</td><td>16.3°</td><td>33.5°</td><td>Normal; negative values are brief retard (idle control / knock / torque management)</td></tr><tr><td>Intake air temp (IAT / IAT11)</td><td>66°F</td><td>81.6 / 81.3°F</td><td>95°F</td><td>Normal under-hood heat soak at stops</td></tr><tr><td>Charge air after intercooler (IAT12)</td><td>70°F</td><td>93°F</td><td>113°F</td><td>Intercooler working</td></tr><tr><td>Throttle position (abs / relative)</td><td>11%</td><td>17.8 / 8.2%</td><td>50.2%</td><td>Normal</td></tr><tr><td>Accelerator pedal D / E</td><td>—</td><td>21.3 / 10.7%</td><td>—</td><td>Two redundant pedal sensors, as designed</td></tr><tr><td>Commanded throttle</td><td>1.2%</td><td>10%</td><td>67.1%</td><td>Normal</td></tr><tr><td>Fuel rail pressure</td><td>624 psi</td><td>1,059 psi</td><td>3,010 psi</td><td>Healthy DI range</td></tr><tr><td>Barometric pressure</td><td colspan="3">30 inHg</td><td>Sea-level-type reading for Sumter</td></tr><tr><td>O2 B1S2 / B2S2 (downstream)</td><td>0 V</td><td>0.649 / 0.655 V</td><td>0.84 V</td><td>Steady-high average; see interpretation</td></tr><tr><td>Wideband B1S1 / B2S1</td><td>−0.94 / −1.0 mA</td><td>0.019 / 0.046 mA</td><td>2.51 / 2.47 mA</td><td>Centered near 0 mA → controlling to stoich</td></tr><tr><td>Lambda B1S1 / B2S1</td><td colspan="3">1.026 / 0.988</td><td>Snapshot values, both near 1.00</td></tr><tr><td>Commanded EQ ratio</td><td colspan="3">0.952</td><td>Snapshot — slightly rich command (e.g. load/cat protection)</td></tr><tr><td>Catalyst temp B1 / B2 (calculated)</td><td>523°F</td><td>≈815°F</td><td>1,177°F</td><td>Normal operating range</td></tr><tr><td>Secondary O2 trim LGSO2FT1 / 2</td><td>—</td><td>3.4 / 4.1%</td><td>3.9 / 4.7%</td><td>Downstream sensor nudging the mixture</td></tr><tr><td>"STFT B1S2 / B2S2"</td><td colspan="3">99.2%</td><td>Placeholder value — not meaningful</td></tr><tr><td>Commanded EVAP purge</td><td>0%</td><td>23.6%</td><td>98.8%</td><td>Purge active</td></tr><tr><td>EVAP vapor pressure</td><td>−4 inH₂O</td><td>−0.68 inH₂O</td><td>0</td><td>Holding slight vacuum while purging</td></tr><tr><td>EGR commanded / actual</td><td>0 / 0%</td><td>5.8 / 5.9%</td><td>35.7 / 47.5%</td><td>Tracks command (error avg −0.1%)</td></tr><tr><td>EGR temp</td><td>104°F</td><td>137°F</td><td>176°F</td><td>Reported PID <strong>VERIFY</strong></td></tr><tr><td>Exhaust pressure EP_1</td><td>13.6 psi</td><td>15.3 psi</td><td>25.8 psi</td><td>Absolute; ≈atmospheric at idle</td></tr><tr><td>Fuel system status A / B</td><td colspan="3">16.4% / 74.1% each bank</td><td>Closed loop ≈74% of the time</td></tr></tbody></table>

![Average total fuel trim (short + long term) by bank.](fig/trim_total.svg)

*Average total fuel trim (short + long term) by bank.*

![Share of the recording in closed loop vs open loop.](fig/loop.svg)

*Share of the recording in closed loop vs open loop.*

### Expert interpretation

#### 1 · Fuel trims: a mild lean tendency on both banks

Fuel trim is the engine computer's running correction to the base fuel calculation. Positive numbers mean it is *adding* fuel because the upstream sensors see more oxygen than expected. Short-term trims average almost exactly zero, which means the long-term trims have already "learned" the correction: **+6.5% on Bank 1 and +8.2% on Bank 2**, with Bank 2 reaching +14.1%.

That is within the range most technicians consider acceptable (roughly ±10%), and no lean code (P0171/P0174) is stored. But a consistent positive trim on *both* banks is a classic sign of something common to both sides: unmetered air entering after the MAF sensor (intake coupler, PCV hose, intake gasket, brake-booster line), a purge valve leaking when it should be closed, a MAF sensor that reads slightly low because it is dirty, or slightly weak fuel delivery. An exhaust leak ahead of an upstream sensor can also make that bank look lean.

!!! note "Judgment"
    This is a "find it before it grows" item, not an emergency. A smoke test of the intake and PCV system plus a careful MAF cleaning is inexpensive and directly relevant to the catalyst codes. Recheck long-term trims at warm idle and at a steady 2,500 rpm afterward: if trims fall at higher rpm, the cause is almost certainly a vacuum leak; if they stay high everywhere, look at MAF or fuel delivery.

#### 2 · Downstream O2 sensors and the catalyst codes

Both downstream sensors average about **0.65 V** with a maximum of 0.84 V. The 0 V minimums almost certainly occur during deceleration fuel shut-off, when pure air passes through and every sensor reads lean — that is normal.

Here is the honest nuance: a *healthy* converter stores oxygen, so its downstream sensor usually sits fairly steady somewhere around 0.6–0.75 V. A *worn* converter can't buffer oxygen, so its downstream sensor starts to switch up and down, mirroring the upstream signal. An *average* value cannot show switching activity — only a graph can. The averages here look like what a working converter produces, yet the engine computer has stored permanent efficiency codes on both banks, which means its own test (which compares upstream and downstream activity under specific conditions) found the converters below threshold.

!!! note "Judgment — how to read this"
    The data is consistent with **age-related converter wear at 162k** that shows up during the PCM's test conditions, possibly aggravated by the lean trim. It does not by itself prove the converters are dead. The positive secondary-O2 trims (LGSO2FT 3.4% / 4.1%) show the computer using the downstream sensors to fine-tune mixture, which is normal. The next step is to graph B1S2 and B2S2 against the upstream sensors at a steady 2,500 rpm with the engine fully warm (see Chapter 10).

#### 3 · Cooling, charge air and turbos

Coolant rose from 183°F to 201°F during the drive and averaged 194°F — a normal warm-up and operating range. After the intercooler, charge-air temperature (IAT12) averaged 93°F and peaked at 113°F on a 56°F day, which shows the intercooler shedding heat as it should. Manifold pressure reached 51 inHg absolute against 30 inHg barometric, about 21 inHg (≈10 psi) of boost during the harder accelerations — perfectly normal for light-to-moderate throttle.

#### 4 · Fuel system pressure

Direct-injection rail pressure ranged from 624 psi at idle to 3,010 psi under load, averaging 1,059 psi. That is the expected pattern for a modern gasoline DI system: low hundreds at idle, rising to a few thousand psi under load. No sign of a weak high-pressure pump.

#### 5 · EVAP and the incomplete monitor

Commanded purge cycled from 0 to nearly 99% and tank vapor pressure moved from 0 to −4 inH₂O, which shows the purge valve opening and the system holding a light vacuum. The EVAP monitor is likely incomplete simply because its strict enable conditions (cold soak, fuel level between about ¼ and ¾, steady cruise) have not lined up since the last reset. Innova does give the purge valve a 7% failure probability; it's also a suspect for the lean trim if it leaks when closed.

#### 6 · Everything else

Spark advance (−4° to 33.5°), throttle and pedal readings, catalyst temperatures (523–1,177°F) and the loop status (closed loop about 74% of the recording, open loop during warm-up, decel and heavier throttle) are all unremarkable. The "STFT B1S2/B2S2 = 99.2%" values are a placeholder the app shows for an unsupported PID and should be ignored.


## 09 Code Lookup & Meanings {: #codes }

Every OBD-II trouble code follows the same structure, defined by SAE J2012 (and its ISO twin, ISO 15031-6). Once you can read the structure, any code becomes less mysterious.

#### Anatomy of a code: P0420

|  |  |
| --- | --- |
| **P** | System: **P**owertrain · **B**ody · **C**hassis · **U** network |
| **0** | 0 = generic (SAE-defined, same on every car) · 1 = manufacturer-specific · 2/3 = mixed ranges |
| **4** | Sub-system: 1–2 fuel/air · 3 ignition/misfire · 4 emissions controls · 5 speed/idle · 6 computer · 7–9 transmission |
| **20** | Specific fault |

#### The two digits after the dash

Ford and other makers add a **Failure Type Byte** after the code, like **U3000-42** or **P05B0-00**. Defined in SAE J2012, it describes *how* the circuit or component failed: -00 means no extra detail, -42 means "general memory failure", -1C a circuit voltage out of range, and so on. Write it down; it narrows the diagnosis.

#### Code states

**Pending** — failed once, not confirmed. **Confirmed/Current** — failed and the light may be on. **History/Not current** — happened before, not now. **Permanent** — can't be cleared until the system passes its test.

### This truck's codes in plain English

| Code | Meaning | Common causes on this truck | Go to |
| --- | --- | --- | --- |
| **P0420** | Bank 1 (passenger) catalyst efficiency below threshold | Aged converter; lean/rich running; exhaust leak; slow downstream O2 sensor; misfire history | [Ch. 10](#ts-cat) |
| **P0430** | Bank 2 (driver) catalyst efficiency below threshold | Same as P0420 — two-bank codes suggest a shared cause or simple age | [Ch. 10](#ts-cat) |
| **P05B0-00** | Active grille shutter "B" position sensor didn't reach its min/max stop | Debris or broken vanes, ice, actuator wear, connector corrosion, front-end damage | [Ch. 11](#ts-shutter) |
| **U3000-42** | Audio control module — general memory failure | Corrupted software or memory after a voltage event; module fault | [Ch. 13](#ts-audio) |
| **U0121-00** | Power steering module lost communication with ABS | Low battery / voltage dip, connector or ground issues, CAN wiring, ABS module fault | [Ch. 12](#ts-net) |
| **U0100-00** | Telematics unit lost communication with engine computer (history) | Usually logged during a low-voltage event or crank; often harmless if it doesn't return | [Ch. 12](#ts-net) |

### Reference: codes commonly seen on F-150s & EcoBoost engines

Generic descriptions follow SAE J2012. "Common F-150/EcoBoost causes" are typical field causes (judgment), not a substitute for pinpoint testing.

| Code | Description | Common F-150 / EcoBoost causes |
| --- | --- | --- |
| P0010–P0017 | Camshaft position actuator circuit / cam-crank correlation | VCT solenoid, oil level/quality, timing-chain stretch, phaser wear |
| P0016 / P0018 | Crank/cam correlation bank 1 / bank 2 | Timing chain or phasers; low oil |
| P0101 / P0102 / P0103 | MAF range/performance, low, high | Dirty MAF, intake leak, damaged air filter box seal |
| P0111 / P0112 / P0113 | Intake air temperature sensor | Sensor or connector |
| P0128 | Coolant below thermostat regulating temperature | Thermostat stuck open, low coolant |
| P0171 / P0174 | System too lean bank 1 / bank 2 | Vacuum/PCV leak, MAF, purge valve, fuel delivery — *watch this one on your truck* |
| P0172 / P0175 | System too rich bank 1 / bank 2 | Leaking injector, purge stuck open with full canister, sensor fault |
| P0191 / P0087 / P0088 | Fuel rail pressure sensor / too low / too high | High-pressure pump, low-side pump, sensor |
| P0234 | Turbo overboost | Wastegate stuck closed, boost control fault |
| P0299 | Turbo underboost | Boost leak (couplers, intercooler), wastegate stuck open, intake restriction |
| P0300–P0306 | Random / cylinder-specific misfire | Spark plugs, coils, injectors; intercooler condensation in humid weather (EcoBoost) |
| P0325 / P0330 | Knock sensor circuit | Sensor or wiring |
| P0420 / P0430 | Catalyst efficiency below threshold | See Chapter 10 |
| P0442 / P0455 / P0456 | EVAP small / large / very small leak | Loose fuel cap or capless filler seal, filler neck, purge/vent valve, hoses |
| P0443 / P0459 / P0497 | EVAP purge valve circuit / low purge flow | Purge valve, hose routing |
| P0506 / P0507 | Idle lower / higher than expected | Dirty throttle body, vacuum leak |
| P0562 / P0563 | System voltage low / high | Battery, alternator, grounds, BMS |
| P0700 / P0730 / P0731–P0736 | Transmission control / incorrect gear ratio | Fluid level/condition, solenoid body, software (10R80) |
| P0741 | Torque converter clutch stuck off | Fluid, TCC solenoid, converter |
| P1450, P1451 | Ford: EVAP unable to bleed vacuum / vent circuit | Vent valve, blocked vent line |
| P219A / P219B | Bank 1 / 2 air-fuel ratio imbalance | Injector imbalance, intake leak on one bank |
| P2195–P2198 | O2 sensor signal biased/stuck lean or rich | Aged upstream sensor, exhaust leak |
| P2270–P2273 | Downstream O2 signal stuck lean / rich | Downstream sensor, exhaust leak near sensor |
| C0040–C0051 | Wheel speed sensor circuits | Sensor, tone ring, wiring (ABS/traction light) |
| U0073 | Control module communication bus off | CAN short, module fault, water intrusion |
| U0100 | Lost communication with ECM/PCM | Voltage dip, PCM power/ground, CAN |
| U0121 | Lost communication with ABS | Voltage dip, ABS connector, CAN |
| U0140 / U0151 / U0155 | Lost comm with BCM / restraints / cluster | As above |
| U0184 / U0253 | Lost comm with radio / accessory protocol interface (SYNC) | Audio/SYNC power, CAN, module fault |
| U3000 | Control module (internal) fault — byte gives detail | Software/memory; reprogram before replacing |

!!! tip "Tip — free code reading in Sumter"
    AutoZone, Advance Auto Parts and O'Reilly stores commonly offer free check-engine code reading (call ahead). But you already own an Innova tool that does more: it reads all modules and live data. Save each scan report with the date and mileage.

## 10 Catalysts, O2 & Fuel Trim {: #ts-cat }

The goal is to spend money only on the part that is actually bad. Converters are expensive; O2 sensors, intake leaks and exhaust leaks are not. Work through this chapter in order.

### How the catalyst test works

Each bank has a three-way catalytic converter downstream of its turbo. An upstream air-fuel sensor (Sensor 1, a wideband on this engine) measures exhaust before the converter; a downstream oxygen sensor (Sensor 2) measures after it. A healthy converter stores and releases oxygen, smoothing out the oscillations the upstream sensor sees, so the downstream signal stays fairly flat. As the converter ages, it stores less oxygen and the downstream signal starts to follow the upstream one. When the PCM's comparison crosses its calibrated threshold during the monitor's test conditions, it sets P0420 (Bank 1) or P0430 (Bank 2).

![Exhaust layout: turbo → upstream sensor → converter → downstream sensor, one per bank. Illustrative.](fig/exhaust.svg){: #f-exhaust }

*Exhaust layout: turbo → upstream sensor → converter → downstream sensor, one per bank. Illustrative.*

![What healthy vs worn converter signals look like when graphed. Synthetic, illustrative traces.](fig/o2wave.svg){: #f-o2 }

*What healthy vs worn converter signals look like when graphed. Synthetic, illustrative traces.*

### Step-by-step procedure

1. **Fix everything else first.** Misfires, lean/rich trim, O2 heater or EVAP faults can all cause or mimic catalyst codes. On this truck, the lean trim (Chapter 08) comes first.
2. **Ask about software.** Ford has updated catalyst-monitor calibrations on many vehicles over the years. The dealer can check whether a newer PCM calibration exists for this VIN. Innova rates PCM reprogramming at 1% probability — low, but cheap to ask about.
3. **Look and listen for exhaust leaks.** With the engine cold, start it and listen around the turbo outlets, down-pipes, flex joints and sensor bosses. Black soot streaks are a giveaway. A leak before a downstream sensor can pull in outside air and confuse the test.
4. **Graph the sensors.** Fully warm the engine (drive 15+ minutes). In the Innova live-data screen, graph B1S1/B2S1 (or lambda) together with B1S2/B2S2. Hold 2,500 rpm in Park for two minutes, then drive at a steady 45–55 mph.
5. **Interpret.** If the downstream sensor stays fairly flat (roughly 0.5–0.8 V) while upstream is active, the converter is still storing oxygen; suspect a lazy downstream sensor, wiring or a leak. If the downstream trace switches in step with upstream, the converter's storage is worn.
6. **Test the downstream sensor.** A good sensor should snap above about 0.8 V on a quick throttle blip (rich) and drop near 0.1 V on decel fuel cut (lean). Sluggish sensors at 162k are common — Innova gives O2 sensor replacement the highest probability on its list (15%).
7. **Optional confirmation.** After a hard drive, an infrared thermometer usually shows the converter outlet at least as hot as the inlet when the converter is working (judgment — a rough field check, not definitive). A shop can also measure exhaust back-pressure to rule out a clogged converter.
8. **Replace correctly.** If converters are confirmed, buy a direct-fit, EPA-compliant replacement (CARB-approved if the truck ever goes to a CARB state) and fix the root cause first so the new converter isn't damaged.
9. **Verify.** Clear codes, complete the drive cycle (Chapter 14) and confirm the CAT monitor reads "complete" and the permanent codes are gone.

<a id="f-flowcat"></a>

**P0420 / P0430 diagnostic flowchart.**

```mermaid
flowchart TB
  start["P0420 + P0430 stored (permanent)\nCAT monitor incomplete"]
  fix["Fix other engine faults first\n(misfire, lean/rich trim, O2 heater, EVAP).\nAsk the dealer about recalls, TSBs and PCM software."]
  leak{"Exhaust leak at turbo outlet,\nflex joint or near the downstream sensors?"}
  repairLeak["Repair leak. Clear codes, re-test."]
  trim{"Total fuel trims within about\n±10% on both banks?"}
  leanFirst["Diagnose fuel trim first\n(see Lean-Trim flowchart)."]
  graph["Fully warm engine. Graph S1 (upstream)\nand S2 (downstream) at steady 2,500 rpm\nand at 45–55 mph cruise."]
  s2ok{"Downstream S2 fairly steady\n(≈0.5–0.8 V) while upstream is active?"}
  suspectS2["Converter probably still storing oxygen.\nSuspect S2 sensor, wiring, exhaust leak or software.\nTest S2 response."]
  worn["S2 switches like S1 → converter oxygen\nstorage is worn. Check for rattles, damage, restriction."]
  replace["Replace converter(s) with an EPA-compliant\ndirect-fit unit. Fix root causes first."]
  clear["Clear codes → drive cycle → CAT monitor\nComplete; permanent codes self-erase."]
  start --> fix --> leak
  leak -->|YES| repairLeak
  leak -->|NO| trim
  trim -->|NO| leanFirst
  trim -->|YES| graph --> s2ok
  s2ok -->|YES| suspectS2
  s2ok -->|NO| worn --> replace --> clear
```

*Illustrative flowchart by GoC. Voltages are typical narrowband behaviour, not Ford limits. Confirm with Ford service information.*

### The lean-trim connection

Because both banks run slightly lean and both converters are flagged, find out whether the lean trim has a single cause. The flowchart below is the fastest path.

<a id="f-flowlean"></a>

**Positive fuel trim (lean) diagnostic flowchart.**

```mermaid
flowchart TB
  start["Long-term trims positive on BOTH banks\n→ common cause is likely"]
  easy["Check the easy stuff: air filter, intake tube clamps\nafter the MAF, oil fill cap and dipstick seal, PCV hoses."]
  idle{"Trims high at idle but closer to 0 at 2,500 rpm?"}
  vac["Unmetered air (vacuum leak). Smoke-test intake, PCV,\nintake gaskets, brake-booster line, purge valve stuck open."]
  all{"Trims high at ALL loads and rpm?"}
  maf["MAF under-reading or low fuel delivery.\nClean MAF (MAF-safe cleaner only), check low-side\nfuel pressure, injector balance."]
  exh["Rule out exhaust leaks ahead of the upstream sensors\n(they create a false-lean reading)."]
  boost["Smoke-test charge pipes and intercooler at low pressure\n(boost leaks show under load)."]
  done["Repair → clear codes/KAM → re-check:\nLTFT should settle within about ±5%."]
  start --> easy --> idle
  idle -->|YES| vac
  idle -->|NO| all
  all -->|YES| maf
  all -->|NO| exh --> boost --> done
```

*Illustrative flowchart by GoC. ±5% / ±10% are common rules of thumb, not Ford limits.*

#### Vacuum and boost leak checks — tips & tricks

- **Smoke test:** The most reliable way to find intake leaks. Many shops charge a modest fee; a DIY smoke machine is in the Overkill section.
- **PCV system:** Inspect PCV hoses and connections for cracks and loose quick-connects. A split PCV hose is a classic unmetered-air source.
- **Oil fill cap and dipstick:** A missing or poorly sealed cap is a real vacuum leak on many engines. Check the cap's O-ring.
- **MAF sensor:** Remove it (usually two screws) and spray only with MAF-specific cleaner. Never touch the sensing element or use brake or carb cleaner. Let it dry completely.
- **Purge valve:** With the engine off, the purge valve should be closed — air shouldn't pass from the canister side to the engine side. A leaking purge valve can cause lean idle trims (Innova: 7% probability).
- **Charge pipes:** Boost leaks show up under load. Check couplers and clamps at the turbos, intercooler and throttle body for oil film or loose clamps.

### Parts you might need

| Part | Notes | Innova estimate |
| --- | --- | --- |
| Downstream O2 sensor (each) | Bank-specific connector/length — order by VIN and bank. 22 mm O2 socket. | ~$503 (sensor replacement job) |
| Catalytic converter (per bank) | Direct-fit, EPA-compliant; check gaskets and hardware included | ~$1,360 (8% probability) |
| EVAP purge valve | Order by VIN | ~$413 (7% probability) |
| O2 sensor wiring repair | Check for heat damage near turbos | ~$228 (2% probability) |
| Exhaust gaskets / clamps | Replace any gasket you disturb | — |

!!! warning "Warning — no "cat delete" shortcuts"
    Removing a converter, installing a "test pipe", or using an O2 "spacer/defouler" to hide a P0420 is illegal tampering under the federal Clean Air Act, even in states without an emissions test, and can bring fines. It also makes the truck harder to sell. Replace with a compliant converter instead.

## 11 Active Grille Shutter {: #ts-shutter }

Behind the grille, motorized vanes open and close to manage airflow. Closed, they cut aerodynamic drag on the highway and help the engine warm up faster; open, they let air through the radiator, condenser and intercooler when cooling is needed.

![How an active grille shutter works — closed vs open. Illustrative.](fig/shutter.svg){: #f-shutter }

*How an active grille shutter works — closed vs open. Illustrative.*

### What P05B0 means

The PCM commands the shutter actuator and watches a position sensor. P05B0 says shutter assembly "B" did not reach its learned minimum or maximum stop — in other words, it couldn't fully open or close, or the sensor didn't report it did. Ford designates the shutter assemblies A and B; which physical shutter is "B" on this truck should be confirmed in Ford service information **VERIFY**.

### Is it safe to drive?

Generally yes. Shutter systems are typically designed to default toward open so the engine still gets cooling air **VERIFY**. Watch the temperature gauge, especially when towing in summer. The main effects of a stuck shutter are slightly lower highway fuel economy (if stuck open) or a cooling concern (if stuck closed).

### Step-by-step

1. **Look.** With a flashlight, inspect through the grille openings and from below the bumper. Leaves, pine straw, bugs, plastic bags, broken vanes and impact damage are the usual suspects.
2. **Clean.** Gently remove debris; a garden hose from behind (engine cold) helps. Don't pry the vanes.
3. **Wiggle-test with the key off.** Vanes should move without binding when nudged gently. Don't force them against the actuator.
4. **Check the connector.** The actuator lives in a wet, salty environment. Look for green corrosion, bent pins and chafed wiring. Dielectric grease on the seal (not the pins) helps keep water out.
5. **Clear and command.** Clear the code. If your scan tool supports bi-directional control, command the shutters open and closed and watch them move. Otherwise drive and see if the code returns.
6. **Replace if needed.** If vanes bind or the actuator doesn't respond, replace the actuator or the shutter assembly (order by VIN through the Ford parts counter, 803-877-6993). Some replacements require a relearn with a scan tool.

<a id="f-flowshut"></a>

**P05B0 diagnostic flowchart.**

```mermaid
flowchart TB
  start["P05B0-00 Active Grille Air Shutter B\nposition sensor min/max stop performance"]
  look["Look behind the grille: leaves, bugs, ice,\nbroken or bent vanes, front-end damage, loose mounting."]
  vanes{"Vanes move freely and undamaged?"}
  clean["Clean / free the vanes or replace the shutter assembly."]
  harness["Check actuator connector and harness:\ngreen corrosion, bent pins, chafing.\nVerify power and ground per Ford wiring diagram."]
  command["Clear code. Command shutters open/closed\nwith a bi-directional scan tool if supported."]
  stays{"Full travel and code stays clear after several drives?"}
  mon["Monitor. Log date and mileage in the record section."]
  replace["Replace actuator/assembly\n(verify part by VIN at dealer parts)."]
  start --> look --> vanes
  vanes -->|NO| clean
  vanes -->|YES| harness --> command --> stays
  stays -->|YES| mon
  stays -->|NO| replace
```

!!! tip "Tip — winter and pine-straw season"
    Ice can freeze shutters in place and set a code that clears itself when things thaw. In the Carolinas, pine straw and leaves are the more likely culprits. A quick look behind the grille at every oil change prevents most shutter codes.


## 12 Network U-Codes & Battery {: #ts-net }

Modern trucks are rolling computer networks. The F-150's modules talk over several Controller Area Network (CAN) buses joined by a gateway module. "U" codes mean one module stopped hearing another — and the number-one cause is not a bad module, it's **voltage**.

![Simplified CAN network topology with the modules that reported codes on this truck. Illustrative.](fig/can_topo.svg){: #f-can }

*Simplified CAN network topology with the modules that reported codes on this truck. Illustrative.*

### Your two network codes

**U0121-00 (current), in the Power Steering Control Module:** the electric power-steering module lost contact with the ABS module. The power-steering module uses vehicle speed and stability data from ABS to tune steering assist. If the message stops, the module logs the fault; steering assist normally continues, though assist feel may change and a warning may appear. Because the ABS module itself reported no codes, this is most likely an intermittent event rather than a dead ABS module (judgment).

**U0100-00 (not current), in the Telematics Control Unit (modem):** the modem once lost contact with the engine computer. Modules routinely log this kind of code when battery voltage sags during cranking, a jump-start, or a battery replacement. As a history code, it's informational unless it comes back.

!!! warning "Warning — if steering or brakes ever feel wrong"
    If the steering suddenly becomes heavy, or the ABS, traction or brake warning lights come on, have the truck checked promptly. Communication faults between steering and ABS are worth taking seriously even when they turn out to be minor.

### Step 1 — Battery and charging (do this first)

![Approximate resting-voltage state of charge for a 12 V battery.](fig/battery.svg){: #f-batt }

*Approximate resting-voltage state of charge for a 12 V battery.*

1. **Resting voltage:** after the truck has sat at least an hour, measure across the battery posts. Below about 12.4 V means the battery is meaningfully discharged.
2. **Load or conductance test:** AutoZone, Advance and O'Reilly stores in Sumter commonly test batteries and charging systems free (call ahead). A conductance tester compares the battery's measured cold-cranking capability with its rating.
3. **Cranking voltage:** should not drop much below about 9.6–10 V during cranking (general rule of thumb).
4. **Charging voltage:** Ford trucks use "smart charging" that varies alternator output with temperature and battery state, so readings anywhere from the high 12s to the high 14s can be normal. Use the parts-store tester's charging test rather than a single voltmeter reading.
5. **Battery age:** look for a date sticker. Most batteries in Carolina heat last roughly 3–5 years (judgment).
6. **Connections:** clean the terminals, tighten the clamps, and check the battery negative-to-body ground and the engine-to-body ground strap for corrosion.

!!! tip "Tip — reset the Battery Management System after replacing the battery"
    The F-150 has a battery monitoring sensor on the negative cable. After installing a new battery, the BMS should be reset so the charging strategy and Auto Start-Stop work correctly. Ford's owner's manual gives a reset procedure using the ignition, high beams and brake pedal; a scan tool can also do it. Follow the exact steps for your printing of the manual **VERIFY**. Also, avoid clamping charger or jumper negatives onto the battery post past the sensor — use the engine/body ground point the manual specifies.

### Step 2 — Clear, drive, rescan

With a healthy battery and clean grounds, clear codes from all modules, drive normally for two or three days, then rescan everything. If U0121 and U0100 don't return, log the event and move on.

### Step 3 — If codes return

- Inspect the connector at the ABS module (in the engine compartment, where the brake lines meet the hydraulic unit) and at the power-steering module for corrosion or water intrusion.
- At the OBD-II connector (DLC) with the battery disconnected, resistance between pins 6 (CAN-High) and 14 (CAN-Low) should be about **60 Ω** — two 120 Ω termination resistors in parallel. About 120 Ω means one end is open; near 0 Ω means a short.
- Key on, engine off: CAN-High typically measures about 2.5–3.5 V and CAN-Low about 1.5–2.5 V to ground on a working high-speed bus (generic ISO 11898 behavior).
- Remember that pins 6/14 reach only the main diagnostic bus; other buses use other DLC pins. Pinpoint testing beyond this needs Ford wiring diagrams and FDRS (Ford's dealer diagnostic software).

<a id="f-flownet"></a>

**Network and battery diagnostic flowchart.**

```mermaid
flowchart TB
  start["Lost-communication codes (U01xx)"]
  write["Write down every code and whether it is current or history.\nNote recent jump-starts or battery work."]
  test["Test battery (conductance/load) and charging.\nInspect terminals, battery-to-body and engine-to-body grounds."]
  batt{"Battery, charging and grounds good?"}
  fixBatt["Charge or replace battery, clean/tighten grounds,\nreset Battery Management System (BMS)."]
  clear["Clear ALL module codes. Drive normally 2–3 days.\nRescan every module."]
  back{"Codes come back?"}
  old["Likely an old low-voltage event. Log it and move on."]
  conn["Inspect connectors at the silent module\n(ABS for U0121, PCM for U0100) for water/corrosion."]
  can["Battery disconnected: ≈60 Ω across DLC pins 6–14.\nKey on: CAN-H ≈2.5–3.5 V, CAN-L ≈1.5–2.5 V."]
  shop["Pinpoint wiring/module fault — shop or dealer with Ford FDRS."]
  start --> write --> test --> batt
  batt -->|NO| fixBatt --> clear
  batt -->|YES| clear
  clear --> back
  back -->|NO| old
  back -->|YES| conn --> can --> shop
```

*Illustrative flowchart by GoC. Voltage/resistance values are generic high-speed CAN references (ISO 11898 / SAE J2284); verify in Ford wiring diagrams.*

| DLC pin (SAE J1962) | Function |
| --- | --- |
| 4 | Chassis ground |
| 5 | Signal ground |
| 6 | High-speed CAN High (ISO 15765) |
| 14 | High-speed CAN Low (ISO 15765) |
| 16 | Battery positive (always hot) |
| Others | Manufacturer-assigned (Ford uses additional pins for other buses) **VERIFY** |

### Parasitic drain (if the battery keeps going flat)

Connect an ammeter in series with the negative cable, close the doors (latch the door switches with a screwdriver if the hood/doors must stay open), and wait for modules to go to sleep — on modern Fords this can take 30 minutes or more. A sleeping truck typically draws well under 50 mA (general rule). Pull fuses one at a time to find a circuit that's drawing too much.

## 13 Radio, SYNC & Audio {: #ts-audio }

The audio system on a 2018 F-150 is split across modules: the Audio Control Module (ACM) handles the radio tuner and amplifier functions, while the Accessory Protocol Interface Module (APIM) runs SYNC — phone pairing, voice commands, USB and the screen. This truck's ACM reported **U3000-42, general memory failure**; the APIM reported no codes.

### Which system do you have?

| System | How to tell | Notes |
| --- | --- | --- |
| Base AM/FM radio | Small display, physical buttons only, no "SYNC" logo | Simplest system |
| SYNC (4.2-in screen) | Small color screen in the center stack, SYNC voice button on wheel | Common on XL with option packs |
| SYNC 3 (8-in touchscreen) | Large touchscreen, Apple CarPlay / Android Auto | XLT and above, optional on some XL **VERIFY** |

### Common symptoms

- No sound from speakers but the screen works (ACM/amplifier side).
- Screen frozen, black, or rebooting (APIM side).
- Bluetooth won't pair or keeps dropping.
- Radio presets or settings forgotten (consistent with a memory fault).
- Battery drains overnight (a module not going to sleep).

### Step-by-step fixes — least invasive first

1. **Soft reset by sleep:** turn the truck off, open and close the driver's door, lock it and walk away until the screen and accessory power shut down (allow a few minutes). Restart.
2. **SYNC 3 reboot:** with the system on, press and hold the Power (volume) button and the Seek-Right (▶▶|) button together for about 10 seconds until the screen goes dark and restarts. This is widely used by owners and dealers **VERIFY** for your software version.
3. **Check fuses and voltage:** radio/SYNC fuses are listed in the fuse chapter of the owner's manual. Low battery voltage causes many of these faults — see Chapter 12.
4. **Master reset:** in SYNC 3, go to Settings → General → Master Reset (wording varies by version). This erases paired phones, presets and settings; write your presets down first.
5. **Update software:** Ford publishes SYNC updates at **ford.com/support/sync-maps-updates**. Enter the VIN to see if an update exists; install via USB stick or have the dealer do it. Updates fix many freezing and Bluetooth bugs.
6. **Clear and rescan:** clear U3000-42 and rescan after a week. A one-time memory fault may never return.
7. **Dealer diagnosis:** if audio is dead or the code returns, the ACM may need reprogramming or replacement. Replacement modules generally need to be programmed to the VIN with Ford software.

<a id="f-flowaudio"></a>

**Radio / SYNC / audio troubleshooting flowchart.**

```mermaid
flowchart TB
  start["No sound, frozen screen, reboots, or U3000-42"]
  idsys["Identify the system: base AM/FM, SYNC\n(small 4.2-in screen) or SYNC 3 (8-in touchscreen)."]
  soft["Soft reset: key off, open and close driver door,\nwait until the screen and accessory power shut off, restart."]
  fixed{"Fixed?"}
  done["Done. Note it in the log."]
  reboot["SYNC 3: hold Power + Seek-Right about 10 s to reboot\n(commonly cited; verify). Check fuses and battery voltage."]
  master["Master reset (Settings → General → Master Reset).\nErases phones and presets."]
  update["Update software: ford.com SYNC updates (USB) or dealer reflash."]
  still{"Still no audio or U3000-42 returns?"}
  mon["Monitor. A history-only memory fault may not recur."]
  dealer["Dealer diagnosis of ACM / APIM.\nReplacement modules usually need programming."]
  start --> idsys --> soft --> fixed
  fixed -->|YES| done
  fixed -->|NO| reboot --> master --> update --> still
  still -->|NO| mon
  still -->|YES| dealer
```

*Illustrative flowchart by GoC. Menu names vary by SYNC software version; follow your owner's manual.*

!!! tip "Tricks that help"
    Delete the truck from your phone's Bluetooth list *and* delete the phone from SYNC, then re-pair — fixes most pairing problems. Use a good-quality data cable for CarPlay/Android Auto; cheap charge-only cables cause dropouts. For USB updates, use a freshly formatted stick of the size and format Ford specifies.

!!! warning "Warning"
    Don't disconnect the battery as a "reset" unless needed for another reason: it erases learned values in other modules too and may set more U-codes. If you do, reset the BMS afterward and expect the idle and transmission to relearn for a few drives.

## 14 Readiness & Drive Cycle {: #readiness }

After a repair — or any time codes are cleared or the battery is disconnected — the readiness monitors reset to "incomplete". Normal mixed driving over a week usually completes them; the pattern below gets most of them done faster.

![Generic OBD-II readiness drive pattern. Ford's exact enable criteria differ by monitor.](fig/drivecycle.svg){: #f-cycle }

*Generic OBD-II readiness drive pattern. Ford's exact enable criteria differ by monitor.*

### How to complete the monitors

1. **Cold soak:** let the truck sit at least 6–8 hours (overnight) with fuel between ¼ and ¾ of a tank. Many EVAP tests won't run outside that window.
2. **Start and idle** for about two minutes with A/C and accessories off.
3. **Accelerate gently** to 40–55 mph and hold a steady speed for 8–10 minutes on a flat road. This is when the catalyst and O2 monitors typically run.
4. **Coast down** without braking from about 55 to 20 mph (decel fuel shut-off helps O2 tests).
5. **Stop and idle** for 2–3 minutes.
6. **Repeat** over a couple of days, then check readiness with the Innova tool.

![EVAP system overview. Illustrative.](fig/evap.svg){: #f-evap }

*EVAP system overview. Illustrative.*

!!! note "Judgment — what to expect on this truck"
    EVAP and O2S should complete once the lean-trim cause is addressed and the truck sees a few cold starts and steady cruises. The CAT monitor will remain incomplete (or fail) until the catalyst efficiency issue is resolved, and P0420/P0430 will stay "permanent" until it passes.

!!! tip "Tip — capless fuel filler"
    F-150s of this era use Ford's Easy Fuel capless filler. Use the Ford capless-filler funnel (normally supplied with the truck; check the jack and tool storage) **VERIFY** when filling from a gas can, and keep the filler door area clean; dirt in the flapper can cause EVAP leak codes. Innova lists the filler neck at 3% probability.


## Part III · Maintenance

*The right fluids, the right parts and the right intervals — plus the tips that keep a twin-turbo truck happy past 200,000 miles.*

## 15 The 160,000-Mile Plan {: #schedule }

Innova's scan includes a 160,000-mile maintenance list with an estimated total of **$2,053.62**, plus a list of repairs it predicts may be needed within 12 months or 15,000 miles. Here they are, annotated for this truck.

### Innova 160k list — annotated

| Item (as listed by Innova) | Applies? | GoC notes |
| --- | --- | --- |
| **Change engine oil & filter** (6 qt + 1 filter) | Yes | 5W-30 to WSS-M2C946-B1, 6.0 qt, Motorcraft FL-2062. See Chapter 16. |
| Lube lock cylinders, latches, hinges & pivots | Yes | Chapter 18. |
| Lubricate weatherstripping (silicone grease) | Yes | Prevents sticking and squeaks. |
| **Replace cabin air filter** | Yes | Motorcraft FP-79, behind the glovebox. |
| Clean engine air filter | Yes | Paper filters are replaced, not cleaned — FA-1883. |
| Drain water from separator | No | Diesel item; doesn't apply to the 2.7L gas engine. |
| Fill/replace Diesel Exhaust Fluid | No | Diesel item. |
| Inspect air filter restriction gauge | Maybe | Only if equipped; most gas F-150s don't have one. |
| Inspect automatic transmission fluid | Yes | 10R80 has no conventional dipstick; check per Ford procedure. Fluid change due at 150k (normal schedule). |
| Inspect battery performance | Yes | Especially important given the U-codes — Chapter 12. |
| Inspect body drains | Yes | Door bottoms, cowl, cab corners; clear pine straw. |
| Inspect brake system | Yes | Pads, rotors, hoses, fluid — and the master cylinder recall. |
| Inspect cooling system, hoses & clamps | Yes | Chapter 20. |
| Inspect driveshaft boots | Partial | RWD trucks have no CV boots; inspect driveshaft U-joints and slip yoke instead. |
| Inspect driving hazard alert / exhaust / cat / heat shields | Yes | Look for exhaust leaks — relevant to P0420/P0430. |
| Inspect fluid levels, leaks, lights, A/C, heater, radiator, condenser, seat belts, steering, suspension, tires, windshield, wipers | Yes | Standard multi-point inspection. |
| Lubricate front axle U-joints | No | 4x4 item; this truck is 4x2. |
| Reset oil life indicator | Yes | Via the instrument cluster menu. |
| Rotate tires, inspect wear, adjust pressure | Yes | Chapter 17. |

### Predicted repairs (next 12 months / 15,000 miles)

| Probability | Repair | Innova est. | GoC take |
| --- | --- | --- | --- |
| **15%** | Replace oxygen sensor(s) | $502.56 | Most likely item; test before buying (Ch. 10). |
| **13%** | Replace ignition coil(s) and spark plugs (6 plugs, 1 coil) | $390.41 | Do plugs proactively if overdue. |
| **8%** | Replace catalytic converter(s) | $1,359.58 | Already flagged by codes — diagnose first. |
| **7%** | Replace EVAP purge control valve | $412.57 | Also a lean-trim suspect. |
| 3% | Replace fuel filler neck housing | $712.73 | Only if EVAP leak codes appear. |
| 3% | Replace turbocharger wastegate solenoid | $323.31 | No boost codes now. |
| 2% | Replace turbocharger assembly | $2,589.69 | Low risk; protect with oil changes. |
| 2% | Replace ambient air temperature sensor | $78.28 | Cheap; near the grille. |
| 2% | Repair oxygen sensor wiring | $227.88 | Check near hot turbo areas. |
| 1% | Reprogram PCM | $171.58 | Ask about calibration updates. |

Costs and probabilities are Innova's estimates as printed in report #129; actual prices vary.

### Ford intervals that matter now

| Item | Ford normal schedule (2018 F-150) | At 162k |
| --- | --- | --- |
| Engine oil & filter | Per Intelligent Oil-Life Monitor, up to 10,000 mi / 1 yr | GoC suggests 5,000 mi (judgment — turbo, heat, age) |
| Spark plugs | Replace every 100,000 mi | Due again ~200k; confirm the last change |
| Engine coolant | First at 100,000 mi / 6 yrs, then every 50,000 mi / 3 yrs | Due around 150k |
| Automatic transmission fluid & filter | Every 150,000 mi | Due now if never done |
| Rear axle fluid | Every 150,000 mi (normal); sooner for towing/severe | Due now if never done |
| Engine air filter | Every 30,000 mi (more often in dust) | Replace |
| Cabin air filter | Every 20,000 mi | Replace |
| Tire rotation | Every oil change interval | Rotate |

Intervals as summarized from Ford's 2018 scheduled-maintenance guide by NOLN/f150hub; Ford's "special operating conditions" schedule (towing, extensive idling, dusty roads, short trips) is more frequent **VERIFY**.

## 16 Oil Changes Done Right {: #oil }

Oil is the lifeblood of a turbo engine. It lubricates the crankshaft and cam bearings, operates the variable cam timing, and cools and lubricates two turbochargers spinning at very high speed. Clean oil of the right specification is the single best investment you can make in this engine.

| | | |
| --- | --- | --- |
| **Spec** | **SAE 5W-30** | Ford WSS-M2C946-B1 (API certified, ILSAC "starburst") |
| **Capacity** | **6.0 QT** | 5.7 L, with filter (Ford owner's manual) |
| **Filter** | **FL-2062** | Motorcraft, 2.7L EcoBoost |

!!! warning "Correction to a common assumption"
    FL-500S is the right filter for the 3.3L, 3.5L EcoBoost and 5.0L V8 — **not** for the 2.7L. Ford's 2018 F-150 owner's manual lists **FL-2062** for the 2.7L EcoBoost. If a Motorcraft filter isn't available, Ford says to use a filter that meets SAE/USCAR-36. Always confirm fitment by engine at the counter.

### Choosing the oil

Ford lists Motorcraft SAE 5W-30 (XO-5W30-QSP synthetic blend) or any 5W-30 that meets Ford specification WSS-M2C946-B1. Earlier 2018 manual printings listed WSS-M2C946-A; later printings list -B1. Oils that meet the newer API SP / ILSAC GF-6A standards and state the Ford specification on the label are the safe choice. Ford advises against supplemental oil additives. For extreme cold (−22°F / −30°C and below) Ford lists 0W-30 meeting WSS-M2C953-A1 — not a concern in Sumter.

!!! tip "Tip — full synthetic is a smart upgrade"
    A full-synthetic 5W-30 that carries the Ford WSS-M2C946-B1 approval resists heat breakdown better around the turbos. That matters more than the brand name. Look for the specification on the back label.

### Step-by-step oil change

1. **Warm the engine** for a few minutes so oil drains well, then shut it off. Park level and set the parking brake.
2. **Lift safely.** A 4x2 F-150 is usually high enough to drain without lifting. If you lift, use rated jack stands on the frame — never work under a truck on a jack alone.
3. **Drain:** remove the drain plug from the oil pan into a 10-qt+ drain pan. Inspect the drain-plug gasket/seal and replace it.
4. **Filter:** remove the old FL-2062 (cap/end wrench or band wrench). Make sure the old gasket came off with it. Lightly oil the new filter's gasket. Hand-tighten per the instructions printed on the filter.
5. **Reinstall the drain plug** — snug, not gorilla-tight. This engine uses a composite (plastic) oil pan; over-tightening can damage the threads or seal. Use Ford's torque spec from service info **VERIFY**.
6. **Fill** with about 5.5 qt, start the engine for 30 seconds, check for leaks, shut off, wait several minutes, then top up to the dipstick's full mark (approximately 6.0 qt total). Don't overfill.
7. **Reset the oil-life monitor** through the instrument cluster settings menu.
8. **Record** date, mileage, oil brand/spec and filter in the [log](#logs).

!!! tip "Tips & tricks"
    Look at the oil pan seam with a flashlight every change. A damp pan rail is the earliest warning of the 2.7L pan-leak issue. Check the dipstick at every second fuel fill. A turbo engine that is using oil will show it early. Recycle used oil and filters free at most Sumter parts stores (AutoZone, Advance, O'Reilly and Walmart Auto Care commonly accept them — call first). If you tow often in summer, shorten the interval to 3,000–5,000 miles (judgment).

### Oil standards in one minute

**SAE J300** defines viscosity grades (the "5W-30"). **API** service categories (SN, SN Plus, SP) define performance for gasoline engines; the API "donut" shows the category and viscosity. **ILSAC** GF-5/GF-6A is the "starburst" for fuel-economy-certified passenger oils. Ford's own **WSS-M2C946** specification is what matters most for this engine — it's the requirement printed in the manual.

## 17 Tires, Rotation & Torque {: #tires }

Tires are the only part of the truck touching the road. Rotation evens out wear, correct pressure keeps the tires cool and efficient, and correct lug-nut torque keeps the wheels on.

| | | |
| --- | --- | --- |
| **Tire size (XL 4x2)** | **245/70R17** | Confirm on the door-jamb label |
| **Lug nut torque** | **150 LB-FT** | 204 Nm · M14 × 1.5 · re-check after 100 mi |
| **Rotation** | **5–7.5K MI** | Or with every oil change |

### Understanding the tire size

**245/70R17**: 245 mm section width, sidewall height 70% of the width, R = radial construction, fits a 17-inch wheel. The VIN decoder's "17R245" is the same information scrambled. Load index and speed rating follow the size on the sidewall; replacement tires should match or exceed the original load index. Always confirm against the tire placard, because some trucks are fitted with optional sizes.

### Rotation pattern

![Rearward-cross rotation for a rear-wheel-drive truck, with the 5-tire variation. Illustrative — follow the owner's manual pattern if it differs.](fig/rotation.svg){: #f-rot }

*Rearward-cross rotation for a rear-wheel-drive truck, with the 5-tire variation. Illustrative — follow the owner's manual pattern if it differs.*

1. Loosen lug nuts slightly while the truck is on the ground.
2. Lift with a floor jack at the manual's lift points and support on jack stands.
3. Move tires per the diagram. Clean the hub faces and wheel mounting surfaces of rust and debris.
4. Thread all lug nuts by hand, snug them in a star pattern, lower the truck, then torque to **150 lb-ft** in a star pattern with a calibrated torque wrench.
5. Set tire pressures cold to the door-placard value.
6. Re-torque after about 100 miles (Ford's guidance after a wheel is removed).

!!! warning "Warning — impact guns and lug nuts"
    Don't let anyone run lug nuts on with an impact gun at full power. Over-torque stretches studs and warps rotors; under-torque lets wheels loosen. Ask the tire shop to finish with a torque wrench or torque sticks, and check it yourself.

### TPMS

This truck has direct TPMS — a sensor in each wheel. After rotation, F-150s of this era generally relearn wheel positions automatically after driving, or the system may need a relearn with a TPMS tool **VERIFY**. Sensor batteries typically last 7–10 years (judgment); at eight years old, expect sensors to begin failing. Replace them when tires are replaced to save labor.

### Inspection tips

- **Tread:** replace at 2/32" (legal minimum in most states); for wet-road safety, many experts suggest 4/32". Use the penny/quarter test or a tread gauge.
- **Age:** read the DOT date code (last four digits = week and year). Many manufacturers suggest replacing tires around 6–10 years old regardless of tread.
- **Wear patterns:** inside/outside edge wear points to alignment; center wear to over-inflation; both edges to under-inflation; cupping to worn shocks.
- **Alignment:** get it checked when replacing tires or after hitting a big pothole.


## 18 Chassis & Body Lubrication {: #lube }

Most modern F-150 suspension and steering joints are sealed for life — there are no grease fittings to pump. "Chassis lube" on this truck is mostly about the driveline, latches, hinges, seals and anything that pivots.

### Lubrication chart

| Point | Lubricant (Ford spec where listed) | How / when |
| --- | --- | --- |
| Door, hood and tailgate hinges; door checks | Motorcraft Multi-Purpose Grease Spray XL-5-A (ESB-M1C93-B) or white lithium spray | Every oil change; wipe off excess |
| Hood latch & safety catch | Multi-purpose grease spray | Every oil change; important for safety |
| Tailgate latches & cables | Light spray lubricant; keep clean | Twice a year — and check the tailgate-latch recall |
| Lock cylinders | Motorcraft Penetrating & Lock Lubricant XL-1 | Once a year |
| Weatherstripping | Silicone grease / silicone dielectric compound | Twice a year; prevents sticking and squeaks |
| Parking brake linkage & pivots; brake pedal pivot | Motorcraft Premium Long-Life Grease XG-1-E1 (ESA-M1C75-B) | As needed when serviced |
| Driveshaft U-joints & slip yoke | Inspect; grease only if fittings are present (NLGI #2 chassis grease) | Every oil change — inspect for play and rust dust |
| Spare-tire winch / cable | Light spray lubricant | Lower and raise the spare twice a year so it doesn't seize |
| Trailer hitch receiver & ball | Light grease on ball; anti-seize on pin | Before each towing season |
| Battery terminals | Terminal protector spray after cleaning | Once a year |

!!! tip "Tip — lower the spare"
    The underslung spare tire's winch can rust solid on trucks that never use it. Lowering and re-raising it twice a year (using the jack handle through the bumper access hole) means it'll work on the side of the road when you need it.

!!! tip "Tip — "lifetime" joints still need eyes"
    Sealed ball joints and tie-rod ends can't be greased, but their rubber boots can tear. A torn boot means water gets in and the joint will fail early. Look at every boot during rotations.

## 19 Drivetrain {: #drivetrain }

Power flows from the engine through the 10R80 10-speed automatic, down a driveshaft, to the rear axle. With no transfer case or front axle, a 4x2 truck's drivetrain is simpler — but at 162,000 miles, its fluids are likely due.

![Rear-wheel-drive drivetrain layout. Illustrative.](fig/drivetrain.svg){: #f-drive }

*Rear-wheel-drive drivetrain layout. Illustrative.*

### 10 R80 10-speed automatic

|  |  |
| --- | --- |
| **Fluid** | Motorcraft MERCON ULV, XT-12-QULV, spec WSS-M2C949-A. **Use only MERCON ULV** — Ford warns other fluids may damage the transmission. |
| **Capacity** | ≈13.1 qt approximate dry fill (owner's manual). A drain-and-fill replaces only part of that. |
| **Interval** | Fluid & filter every 150,000 mi (normal); more often under severe use |
| **Filter** | Motorcraft FT-188 is listed for this engine group **VERIFY** |

The 10R80 has no traditional dipstick. Checking and filling is done at a fill/check plug with the fluid at a specific temperature, read from the scan tool — which is why this is usually a shop job. After a fluid change, many technicians perform a "transmission adaptive relearn" so the transmission recalibrates its shift timing.

!!! note "Judgment — should you change fluid at 162k?"
    Yes, if there is no record of it. The old "never change fluid on a high-mileage transmission" rule comes from older designs; Ford's own schedule calls for a 150k change. Use a shop that follows Ford's fill-and-check procedure and uses MERCON ULV. A drain-and-fill (or two, a few hundred miles apart) is gentler than a pressure flush.

#### Common 10R80 complaints & tips

- **Harsh or clunky low-gear shifts:** ask the dealer about TCM software updates and an adaptive relearn.
- **Shift "hunting" when towing:** use Tow/Haul mode and, if needed, lock out upper gears with the progressive range select (+/- button on the shifter).
- **Recalls:** make sure 18V-213 (park roll pin) and 18V-214 (shift cable clip) were completed.

### Rear axle

|  |  |
| --- | --- |
| **Axle** | 8.8-inch or 9.75-inch, depending on build. The door-label axle code identifies size, ratio and whether it's an electronic locker or limited-slip. |
| **Lubricant** | Motorcraft SAE 75W-85 Premium Synthetic Hypoid Gear Lubricant, XY-75W85-QL, spec WSS-M2C942-A |
| **Capacity** | About 2.0–2.8 qt depending on axle; fill to the level Ford specifies below the fill hole **VERIFY** |
| **Friction modifier** | Some limited-slip axles need Ford friction modifier added **VERIFY** |
| **Interval** | Every 150,000 mi under normal use; Ford calls for more frequent changes if you tow heavily — check the "special operating conditions" schedule. |

!!! tip "Tips & tricks"
    Always loosen the **fill** plug before the drain plug or cover — if you can't refill it, you don't want it empty. Look at the drained gear oil: a fine gray paste on a magnetic plug is normal wear; chunks or chips are not. Check the axle vent hose; a clogged vent pushes oil past the seals. Gear oil smell is strong — do it outside and wear gloves.

### Driveshaft & U-joints

Depending on wheelbase and configuration, the driveshaft may be one-piece or two-piece with a center support bearing **VERIFY**. Inspect at every oil change:

- **U-joint play:** with the truck in Neutral and parked safely (wheels chocked), twist the driveshaft by hand and watch the joints. Any visible movement between the yoke and the cross means wear.
- **Rust dust:** reddish-brown powder around U-joint caps signals dry, worn needle bearings.
- **Center bearing:** a cracked rubber mount causes a vibration or clunk on take-off.
- **Symptoms:** clunk shifting into Drive/Reverse, vibration that increases with speed, or a squeak at low speed.

## 20 Cooling System {: #cooling }

A turbo engine produces concentrated heat, and its coolant does double duty — it also cools the turbocharger center housings. The scan shows coolant behaving normally (183–201°F), so the job here is prevention.

![Simplified cooling circuit including the turbo coolant lines. Illustrative.](fig/cooling.svg){: #f-cool }

*Simplified cooling circuit including the turbo coolant lines. Illustrative.*

|  |  |
| --- | --- |
| **Coolant** | Motorcraft Orange Prediluted Antifreeze/Coolant VC-3DIL-B, spec WSS-M97B44-D2. Already mixed 50/50 — add straight. |
| **Capacity** | See the owner's manual capacity table for the 2.7L; 2018 gas engines range roughly 13.6–15.2 qt **VERIFY** |
| **Interval** | 100,000 mi / 6 yrs first, then every 50,000 mi / 3 yrs |
| **Where to check** | The degas (overflow) bottle, engine cold, between MIN and MAX |

### Monthly checks

- Coolant level in the degas bottle (cold engine). A slow drop means a leak somewhere.
- Orange or white crust at hose ends, at the front of the engine near the water pump, or at the turbo coolant fittings.
- A sweet smell after driving or steam from under the hood.
- Fan operation and radiator/condenser fins — pine straw and bugs block airflow (and the grille shutters, Chapter 11).
- **Water pump watch:** Water pump seepage is a known higher-mileage wear item on EcoBoost engines. Catching a small weep early is far cheaper than an overheated engine. Use a flashlight and look at the front of the engine around the pump area at every oil change. If coolant use is steady but nothing is visible outside, ask a shop for a cooling-system pressure test.

!!! warning "Warning"
    Never open the degas cap on a hot engine — the system is pressurized and coolant can flash to steam. Don't mix coolant types; Ford's orange coolant should not be mixed with green or other chemistries. Bleeding air after a coolant change matters on this engine; follow Ford's fill procedure or let a shop do it.


## 21 Turbo Care & 2.7L Issues {: #turbo }

The 2.7L uses two small turbochargers, one per bank, to make big-engine torque from a small engine. Turbos are durable when they get clean oil, good cooling and a little mechanical sympathy. This chapter covers the turbo habits that matter and the engine's known weak spots, with fixes.

![Turbo oil and coolant circuits. Illustrative.](fig/turbo_circ.svg){: #f-turbo }

*Turbo oil and coolant circuits. Illustrative.*

### Turbo habits that pay off

1. **Warm up gently.** Drive easily for the first few miles; avoid full boost until coolant is near normal temperature.
2. **Cool down after hard use.** After towing, climbing or a hard highway run, let the engine idle 30–60 seconds before shutting it off so oil and coolant carry heat away from the turbo bearings (judgment; modern turbos are water-cooled, but it's cheap insurance).
3. **Change oil on time** with the right spec (Chapter 16). Turbo bearings are the first victims of old, thin or sludgy oil.
4. **Keep the air filter fresh.** A turbo pulls hard on the intake; a restricted filter makes it work harder.
5. **Use quality fuel.** Ford rates the 2.7L for regular unleaded; premium can deliver a bit more performance on EcoBoost engines, especially when towing in heat (Ford's engine notes) **VERIFY**. Top Tier detergent gasoline helps keep injectors clean.

### Known issues, fixes & tips

| Issue | Symptoms | Fix | Tip |
| --- | --- | --- | --- |
| **Composite oil pan leaks** | Oil on the pan seam or drips; low oil between changes | Reseal or replace the pan per Ford's updated procedure; dealers have service guidance for 2.7L pan leaks | Don't over-tighten the drain plug. Inspect the seam at every change. |
| **Cam phasers / VCT** | 2–5 s rattle at cold start from the front cover; possibly cam-correlation codes (P0016/P0018, P0010–P0017) | Replace VCT units per Ford bulletin when applicable | Correct oil spec and level are critical — VCT units are oil-pressure operated. |
| **Wastegate rattle** | Metallic rattle on decel or light throttle | Wastegate linkage/actuator repair or turbo replacement | Much more commonly reported on 3.5L EcoBoost; uncommon on the 2.7L. Rule out loose heat shields first. |
| **Turbo oil & coolant lines** | Oil seepage or coolant crust at line fittings; smoke smell | Replace lines/crush washers; never reuse copper washers | Look at both turbos with a flashlight during oil changes. |
| **Intercooler condensation** | Stumble or misfire under hard acceleration on humid days after cruising | Ford addressed this on earlier EcoBoost trucks with revised parts and calibrations; check TSBs | Avoid flooring it right after a long steady cruise in heavy humidity. |
| **Carbon buildup** | Rough idle, hesitation, misfires | Intake-valve cleaning (walnut blast) when diagnosed | Much reduced on 2018+ 2.7L thanks to port injection. |
| **Water pump** | Coolant loss, crust at front of engine, sweet smell | Replace pump and gasket; refill with Motorcraft orange coolant | Small weeps grow — act early. |
| **Spark plugs & coils** | Misfire under boost, especially when towing | Replace plugs (SP-542 or current superseding part) at the right gap; coils as needed | Turbo engines are hard on plugs; consider shorter intervals if towing. |
| **PCV & oil vapor** | Oil film in charge pipes, lean trims if a hose leaks | Replace cracked PCV hoses/valves | Relevant to your lean trim — inspect now. |
| **Boost leaks** | Sluggish power, P0299 | Tighten/replace couplers and clamps; smoke test | Oily residue at a coupler is the giveaway. |

**Quick triage for a low-power or boost complaint.**

<a id="f-flowboost"></a>

**Low power / boost complaint flowchart.**

```mermaid
flowchart TB
  start["Sluggish, hesitation, or reduced power"]
  scan["Scan all modules. Note any P0299 (underboost),\nP0234 (overboost), misfire or fuel-trim codes."]
  inspect["Inspect charge pipes, coupler clamps and intercooler\nfor oil film, splits, loose clamps."]
  map{"Boost/MAP rises smoothly under load?"}
  other["Check ignition (plugs/coils), fuel pressure,\ncarbon on valves, exhaust restriction."]
  turbo["Wastegate actuators/linkage, boost-control circuits,\nturbo shaft play and oil seepage."]
  repair["Repair the specific fault. Never let a shop just add boost."]
  start --> scan --> inspect --> map
  map -->|YES| other
  map -->|NO| turbo --> repair
```

### The plastic oil pan, explained

The 2.7L's lower oil pan is a composite (glass-reinforced plastic) part. It saves weight and reduces noise, but the joint between the pan and the aluminum block relies on sealant that can lose adhesion with years of heat cycles. A leaking pan doesn't mean the engine is failing; it means the pan needs to be resealed or replaced. The job is labor-intensive, so many owners wait until a seep becomes a drip, topping off as needed.

!!! tip "Tricks from the shop floor"
    Use a clean drain pan and a paper towel under the engine overnight to tell oil (amber/black), coolant (orange, sweet) and transmission fluid (red/amber, distinct smell) leaks apart. A UV dye kit and a cheap UV flashlight make slow leaks obvious. Photograph suspected leaks with the date; compare at the next oil change.

## 22 Interior Care {: #interior }

A truck interior takes more abuse than most: work boots, tools, dogs, sun and Carolina humidity. A little routine care keeps it looking and smelling good for years.

#### Routine (monthly)

- Vacuum carpets and seats, including under and between seats where debris collects.
- Wipe dash, door panels and console with a damp microfiber cloth and a pH-neutral interior cleaner.
- Clean glass inside with an ammonia-free cleaner (safe for tint).
- Shake out and wash all-weather floor mats.

#### Seats

- **Cloth:** upholstery cleaner and a soft brush; blot, don't scrub. Extract with a wet-vac if heavily soiled.
- **Vinyl (common on XL):** mild soap and water; avoid harsh solvents that dry it out.
- **Leather (if equipped):** leather-specific cleaner, then conditioner two to four times a year.

#### Screens and controls

- Clean the SYNC screen and cluster with a dry microfiber; slightly damp if needed. Never spray cleaner directly on screens.
- Avoid silicone "shine" products on the steering wheel and pedals — they make them slippery.

#### Air & odor

- Replace the cabin filter (FP-79) every 20,000 miles; sooner with pollen, dust or pets.
- Musty A/C smell: run the fan on high with A/C off for a few minutes before parking to dry the evaporator. An evaporator foam cleaner is the next step.
- Check door-bottom and cowl drains (Chapter 15) — blocked drains can let water reach the carpet.

#### Sun protection

- Use a windshield sunshade in summer; UV and heat crack dashboards and fade fabrics.
- A UV-protectant interior dressing (matte finish) on vinyl and plastics.

!!! tip "Tip — under the rear seat"
    The SuperCrew's rear seat bottoms flip up, revealing a flat load floor and, depending on options, storage bins. Clean under there twice a year; it's where lost tools, food wrappers and moisture hide.

!!! tip "Tip — the seat-belt check"
    Pull each belt fully out and let it retract. Belts should retract smoothly and lock on a sharp tug. Clean them with mild soap and water only — never bleach. Remember the pretensioner and recliner recalls (Chapter 06).

## 23 Washing & Protection {: #wash }

The aluminum body won't rust like steel, but paint still fades, aluminum still corrodes where it touches steel, and the frame, hitch, brake lines and fasteners are steel. Washing is protection, not just appearance.

### The two-bucket hand wash

1. Wash in the shade with the paint cool to the touch.
2. Rinse the whole truck top to bottom to remove loose grit.
3. Use two buckets: one with pH-neutral car shampoo, one with clean rinse water (grit guards help). Wash with a microfiber mitt top-down, rinsing the mitt after each panel.
4. Wheels and tires last, with a separate brush and bucket. Use a wheel cleaner that's safe for the wheel finish.
5. Rinse thoroughly and dry with a large microfiber drying towel or a leaf blower to prevent water spots.

### Aluminum-body specifics

- Avoid harsh acidic or highly alkaline cleaners ("truck wash" brighteners, some wheel acids) on bare or exposed aluminum.
- Touch up deep chips promptly; exposed aluminum oxidizes (white powder) and can creep under paint.
- Galvanic corrosion appears where aluminum meets steel (hinges, fasteners, bed rails). Rinse those seams well.
- For collision repair, use a body shop trained and equipped for aluminum F-150 repair.

### Bed & undercarriage

- **Bed:** sweep out debris; rinse drain holes. A bed liner protects against dents and scratches (spray-in liners protect best against corrosion trapping).
- **Undercarriage:** after beach trips, salted roads or mud, rinse the frame, wheel wells, suspension and brake lines with an undercarriage sprayer. Salt air near the coast is relentless.
- **Engine bay:** a gentle wipe-down is fine. Avoid high-pressure water on electrical connectors, the alternator and the intake.

### Protection — good, better, best

| Option | Lasts | Notes |
| --- | --- | --- |
| Spray wax / sealant | Weeks to a few months | Easy, cheap, applied after washing |
| Paste wax or polymer sealant | 2–6 months | More gloss and protection; seasonal |
| Consumer ceramic coating / ceramic spray | 6–12+ months | Hydrophobic, easier washing; requires clean decontaminated paint |
| Professional ceramic coating | Multi-year (per installer) | Paint correction first; see the Overkill section |
| Paint protection film (PPF) | Years | For hood, bumper and mirrors against rock chips |

!!! warning "Avoid"
    Dish soap (strips wax and dries trim), automatic washes with stiff brushes (swirl marks), and drying with bath towels or chamois on dusty paint. High-pressure wands too close to badges, decals or paint chips will lift them.

## 24 Towing Like a Pro {: #towing }

The 2.7L EcoBoost is a strong tow engine thanks to its 400 lb-ft of torque at low rpm. But towing capacity depends on the exact configuration, and the label on the door and Ford's towing guide — not a brochure headline — are what govern.

### 2018 2.7L 4x2 SuperCrew ratings

| Axle ratio | Wheelbase / box | Package | Max conventional trailer | GCWR |
| --- | --- | --- | --- | --- |
| 3.55 | 145" (5.5-ft) or 157" (6.5-ft) | — | 7,700 lb | 12,700 lb |
| 3.73 | 145" or 157" | — | 8,300 lb | 13,300 lb |
| 3.73 | 145" | 2.7L Payload Package | 8,200 lb | 13,300 lb |
| 3.73 | 157" | 2.7L Payload Package | 9,000 lb | 14,100 lb |

Source: Ford 2018 RV & Trailer Towing Guide as compiled by TowingIQ. Maximum ratings require a weight-distributing hitch; Ford notes that trailers over 5,000 lb require the Trailer Tow Package or Max Trailer Tow Package. Your truck's exact rating depends on its axle ratio and equipment **VERIFY**.

!!! warning "The numbers that actually limit you"
    **GVWR** (door label): the truck's maximum loaded weight, including passengers, cargo and trailer tongue weight. **Payload** (door "Tire and Loading Information" label): what you can add to the truck. Tongue weight counts against it — this is the limit most people hit first. **GCWR**: truck + trailer combined. **Hitch rating**: the receiver label limits weight-carrying vs weight-distributing loads.

### Set-up checklist

1. **Tongue weight:** aim for about 10–15% of the loaded trailer weight for conventional trailers. Too little causes sway; too much overloads the rear axle.
2. **Weight-distributing hitch** for heavier trailers (required by Ford above certain weights); set it up so the front fender height returns close to its unhitched height.
3. **Trailer brakes:** if equipped, the integrated trailer brake controller (dash) needs the trailer type and gain set; adjust gain so the trailer brakes firmly without locking up at about 20 mph. Without the factory controller, install a proportional aftermarket controller. Most states require trailer brakes above a certain weight; South Carolina's threshold should be checked **VERIFY**.
4. **Safety chains** crossed under the tongue; breakaway cable attached to the truck, not to the chains.
5. **Lights:** test brake, turn and running lights before every trip.
6. **Tires:** set truck tires to the placard's loaded pressure and trailer tires to their sidewall maximum (cold).
7. **Mirrors:** extend or add towing mirrors so you can see down the trailer sides.

![4-pin flat and 7-way RV blade connector functions. Illustrative — confirm with a tester.](fig/trailer.svg){: #f-trailer }

*4-pin flat and 7-way RV blade connector functions. Illustrative — confirm with a tester.*

### Driving tips

- **Tow/Haul mode:** press the Tow/Haul button. It holds gears longer, adds engine braking on downhills and reduces gear hunting.
- **Auto Start-Stop:** turn it off when towing in traffic for smoother take-offs.
- **Speed:** keep it moderate — many trailer tires are rated for 65 mph or less. Leave triple the following distance.
- **Downhills:** let Tow/Haul and lower gears do the braking; use the brakes in firm, short applications rather than riding them.
- **Sway:** don't brake hard on the truck. Lift off the throttle, hold the wheel steady and apply the trailer brakes alone with the controller's manual lever if needed.
- **Heat:** watch the coolant and transmission temperature gauges on long climbs in summer. Ease off if they rise.
- **After the trip:** let the engine idle briefly before shutdown (turbo cool-down), and re-check lug nuts after the first 50–100 miles of a long tow.

!!! tip "Tip — Pro Trailer Backup Assist"
    Some 2018 F-150s have Ford's Pro Trailer Backup Assist knob (on the dash, left of the steering wheel) **VERIFY**. It lets you steer a trailer backwards with a knob. It requires a sticker placed on the trailer tongue and a setup in the cluster. If this truck doesn't have it, practice backing in an empty lot with hands at the bottom of the wheel: move your hand the way you want the trailer to go.


## Part IV · Upgrades

*Sensible performance options with honest caveats — and a clearly labeled list of over-the-top extras for the enthusiast in all of us.*

## 25 Performance Options {: #perf }

The 2.7L EcoBoost responds well to tuning because boost is controlled by software. But this is a 162,000-mile truck with active catalyst codes, so the right order is: **fix, maintain, then modify**.

!!! warning "Read first — emissions & legal caveats"
    The federal Clean Air Act prohibits removing or disabling emissions equipment and selling or installing "defeat devices" on road vehicles — in every state, including South Carolina, which has no emissions test. The EPA has pursued enforcement against tuners and installers. Look for parts with a **CARB Executive Order (EO) number**. An EO means the part was shown not to increase emissions and is legal for street use in California — a good proxy for "emissions-legal" everywhere. A tune can't fix the catalyst codes, and many tunes require healthy converters to stay code-free. Never use a tune to hide P0420/P0430. Any modification can complicate dealer diagnosis. Keep the original parts and the stock calibration file.

### Options, ranked by sense

| Upgrade | What it does | Caveats | GoC rating |
| --- | --- | --- | --- |
| **Maintenance "tune-up"** | Fresh plugs at the correct gap, clean MAF, new air filter, fixed vacuum/boost leaks, fresh fluids | None — this is the best "performance mod" for a 162k truck | Do first |
| **Emissions-legal tune** (EO-numbered handheld tuner or custom tune from a reputable tuner) | Raises boost and adjusts timing and shift points; noticeable torque gains on EcoBoost engines are widely reported | Requires premium fuel for most "performance" maps; more heat and stress on a high-mileage engine and transmission; verify the specific product's EO status | Maybe, after repairs |
| **Cold-air intake** | Lower-restriction filter box and tube; more induction sound | Gains on a turbo engine are usually small on their own; must keep the MAF housing calibrated; choose EO-numbered kits | Mostly sound |
| **Upgraded intercooler** | Larger core lowers charge-air temperature, reducing heat soak when towing or in summer | Your IAT12 is already normal; benefit is greatest with a tune or heavy towing | Good for towing |
| **Charge pipe upgrade** | Metal pipes replace plastic ones that can crack at higher boost | Mainly needed with a tune | With a tune |
| **Cat-back exhaust** | Replaces muffler and tailpipe after the converters; changes sound | Little power gain on turbo engines; drone on highway; keep converters and sensors untouched | Sound only |
| **Oil catch can** | Traps oil mist in the PCV path before it reaches the intake | Must be emptied; quality and emissions legality vary | Optional |
| **Throttle controller** | Changes pedal response mapping only | No real power gain; feels quicker | Feel only |
| **Downpipes / cat deletes / "off-road" tunes** | Remove or bypass converters | **Illegal for road use**; will set codes; can bring fines | Don't |

### Smart, practical upgrades

- **Quality all-terrain or highway tires** in the factory size and load index — the most noticeable upgrade for ride and grip.
- **LED interior and bed lighting** — helpful and low-risk.
- **Factory-style trailer brake controller** if the truck lacks one (Ford parts counter can confirm what the truck is pre-wired for).
- **Bed liner and tonneau cover** — protect the bed and may modestly help highway aerodynamics.

## 26 Overkill Options {: #overkill }

!!! example "⚠ Overkill zone — clearly not required"
    Everything in this chapter goes beyond what Ford requires and beyond what most owners need. These are for the person who wants to know everything about the truck, keep it forever, or just enjoys doing it right twice. None of these items are needed to keep the truck safe and reliable.

### Diagnostics overkill

!!! example "Overkill · oil analysis"
    Send a sample of used oil to an independent lab (for example Blackstone Laboratories) for a spectrographic analysis. It reports wear metals, fuel dilution, coolant contamination and how much life was left in the oil. Do it at two consecutive oil changes to establish a baseline for this engine at 162k.

!!! example "Overkill · smoke machine in the garage"
    Buy a DIY EVAP/intake smoke machine and find every vacuum, boost and EVAP leak yourself — directly useful for this truck's lean trim. Use the low-pressure setting for intake work.

!!! example "Overkill · pro-level scan tool"
    A bi-directional, Ford-capable scan tool (or Ford's own FDRS subscription with a VCM interface) lets you command the grille shutters, run self-tests, perform transmission and BMS relearns, and program modules.

!!! example "Overkill · borescope the cylinders"
    A cheap USB/phone borescope through the spark-plug holes during a plug change shows cylinder walls, piston tops and (on some angles) valve condition. Great for peace of mind at 160k.

### Engine & drivetrain overkill

!!! example "Overkill · do the whole 150k group at once"
    Coolant change plus new thermostat and hoses Transmission fluid and filter with a Ford relearn Rear axle fluid Spark plugs *and* all six coils Serpentine belt, tensioner and idler Brake fluid flush (DOT 4 LV)

!!! example "Overkill · proactive VCT/phaser and timing service"
    Replace cam phasers and timing components before they rattle, while the front cover is off for a water pump. Expensive, but buys long-term quiet.

!!! example "Overkill · reseal the oil pan before it leaks"
    Pull the composite pan and reseal it with Ford's updated parts and procedure, or replace it with an updated pan if Ford supersedes it. Aftermarket metal pans may exist — confirm fit and quality **VERIFY**.

!!! example "Overkill · walnut blast the intake valves"
    Even with port injection, a professional walnut-shell blasting service at 160k+ restores like-new valve cleanliness. Usually not needed on the 2018+ 2.7L — this is pure overkill.

!!! example "Overkill · upgraded intercooler and dual catch cans"
    A larger-core intercooler plus two quality catch cans (PCV and clean side) keeps charge air cool and oil out of the intake — popular among tow-heavy EcoBoost owners.

### Appearance & protection overkill

!!! example "Overkill · full detail + ceramic coating"
    Clay bar, multi-stage paint correction, then a professional multi-year ceramic coating on paint, wheels and glass. Add clear paint protection film on the hood, bumper and mirrors.

!!! example "Overkill · undercoat for coastal life"
    Annual oil-based or lanolin-based undercoating (e.g., Fluid Film-type products) on the frame, brake lines, hitch and fasteners. Lanolin products are often recommended for aluminum-bodied trucks because they're non-reactive — check the product's guidance before applying near brakes and exhaust.

!!! example "Overkill · gauges & data"
    An OBD-II gauge display (or a phone app with a Bluetooth adapter) showing boost, charge-air temperature, transmission temperature and fuel trims in real time. You'll be the only person at the cookout who knows his LTFT.

!!! example "Overkill · the keeper's kit"
    A dedicated tote in the truck with: tire plug kit, 12 V compressor, digital tire gauge, jump pack, torque wrench and 21 mm deep socket (verify lug size), gloves, flashlight, fuses, zip ties, a quart of the correct oil, a gallon of prediluted Motorcraft coolant and the capless fuel funnel.


## Part V · Resources

*Part numbers, local stores, the diagram library, your maintenance log, the standards behind the advice, and every source used.*

## 27 Parts, Tools & Local Stores {: #parts }

Motorcraft numbers below come from Ford's 2018 F-150 owner's manual (2.7L EcoBoost section) unless noted. Every major parts store can cross-reference a Motorcraft number to its own brands — bring this page, the VIN and the door-label photo.

### Service parts & fluids

| Item | Motorcraft / Ford part | Spec / quantity | Notes |
| --- | --- | --- | --- |
| Engine oil | XO-5W30-QSP (5W-30 synthetic blend) | WSS-M2C946-B1 · 6.0 qt | Any 5W-30 that lists the Ford spec |
| Oil filter | **FL-2062** | 1 | 2.7L-specific; not FL-500S |
| Engine air filter | FA-1883 | 1 | Every 30k mi or sooner in dust |
| Cabin air filter | FP-79 | 1 | Behind glovebox |
| Spark plugs | SP-542 (may be superseded) | 6 | Ask the counter for the current superseding number **VERIFY** |
| Battery | BAGM-48H6-760 or BAGM-94RH7-800 (per manual listing) | 1 | Match the size/group installed **VERIFY** |
| Wiper blades | WW-2247 (listed) | pair | Confirm lengths by VIN **VERIFY** |
| Transmission fluid | XT-12-QULV MERCON ULV | WSS-M2C949-A · ≈13.1 qt dry fill | Shop job recommended |
| Transmission filter | FT-188 (listed) | 1 | **VERIFY** |
| Rear axle lube | XY-75W85-QL | WSS-M2C942-A · ≈2–2.8 qt | By axle code **VERIFY** |
| Coolant | VC-3DIL-B Orange prediluted | WSS-M97B44-D2 | Don't mix types |
| Brake fluid | PM-20 DOT 4 LV | WSS-M6C65-A2 | Flush every few years (judgment) |
| Multi-purpose grease spray | XL-5-A | ESB-M1C93-B | Hinges, latches |
| Long-life grease | XG-1-E1 | ESA-M1C75-B | Linkages, pivots |
| Lock lubricant | XL-1 | — | Lock cylinders |
| Washer fluid | ZC-32-B2 concentrate | WSS-M14P19-A | — |
| O2 sensors, converters, grille-shutter actuator, ACM | Order by VIN | — | Bank-specific / trim-specific; dealer parts 803-877-6993 |

### Tools for this truck

#### Basic kit

- Metric socket set (3/8" and 1/2" drive) with extensions
- Click-type torque wrench covering 150 lb-ft, plus a smaller one for 10–60 lb-ft
- 21 mm lug socket (typical for F-150 M14 nuts) **VERIFY**
- Oil filter cap wrench sized for FL-2062
- Drain pan (10+ qt), funnel, nitrile gloves, shop towels
- 3-ton floor jack and a pair of rated jack stands; wheel chocks
- Digital multimeter
- Your Innova OBD-II scan tool

#### Diagnostic & specialty

- 22 mm (7/8") slotted O2 sensor socket
- Infrared thermometer
- Battery/charging tester (or free store testing)
- Back-probe pins for connector testing
- Spark-plug socket (thin-wall) with swivel and extension
- UV leak dye kit and flashlight
- Smoke machine (overkill, or have a shop do it)
- Trim-panel tool set for interior/radio work

Loaner tool programs: AutoZone (Loan-A-Tool), O'Reilly and Advance Auto Parts offer refundable-deposit tool loans for specialty tools — call the store for availability.

### Local stores — Sumter, South Carolina

Addresses and phone numbers were checked against each company's own store locator (or, where noted, a directory listing) on November 30, 2026. Hours change; call before you go.

| Store | Address | Phone | Notes |
| --- | --- | --- | --- |
| **Crossroads Ford of Sumter** Ford dealer | 950 North Main Street, Sumter, SC 29150 | Service 803-866-4932 Parts 803-877-6993 Sales 803-887-3836 | Motorcraft parts, recalls, software updates, FDRS diagnosis |
| **AutoZone #245** | 462 Broad St, Sumter, SC 29150 | (803) 773-0545 | autozone.com locator |
| **AutoZone #5365** | 2810 Broad St, Sumter, SC 29150 | (803) 869-6066 | autozone.com locator |
| **AutoZone** | 1255 Pocalla Rd, Sumter, SC | **VERIFY** | Listed in AutoZone's Sumter directory |
| **O'Reilly Auto Parts #5020** | 1150 Peach Orchard Rd, Sumter, SC | (803) 720-2944 | O'Reilly locator |
| **O'Reilly Auto Parts #6570** | 1345 Pocalla Rd, Sumter, SC | (803) 938-4650 | O'Reilly locator |
| **O'Reilly Auto Parts #1970** | 600 Broad Street, Sumter, SC 29150 | (803) 436-3186 | Shown as "coming soon" in O'Reilly's directory — call first |
| **Advance Auto Parts #5363** | 510 Broad St, Sumter, SC 29150 | (803) 773-4344 | Advance locator |
| **Advance Auto Parts #5459** | 1775 Hwy 15 S, Sumter, SC 29150 | (803) 506-4420 | Advance locator |
| **Advance Auto Parts #5930** | 5710 Broad St, Sumter, SC 29154 | (803) 494-6381 | Peach Orchard Plaza |
| **NAPA Auto Parts** (Auto Supply & Equipment) | 530 Broad St, Sumter, SC 29150 | (803) 775-9353 | napaonline.com store 22008 |
| **Walmart Supercenter #511** | 1283 Broad St, Sumter, SC 29150 | Store (803) 905-5500 Auto Care (803) 905-5515 | Oil, filters, batteries, tires; Auto Care number from directory listings **VERIFY** |

!!! tip "Tip — get the best price"
    Check each store's website price before driving over; most offer online ordering for in-store pickup and periodic oil-change bundles (oil + filter). Motorcraft parts are also available from the Ford parts counter, which can look up anything by VIN.

![](fig/qr_dealer.svg)

## 28 Schematics & Diagrams {: #schematics }

Every diagram in this guide was drawn from scratch by GoC as a clean, vector illustration. They are teaching aids — not Ford service-manual art — and are labeled illustrative. For exact connector pinouts, wire colors and component locations, use Ford service information (motorcraftservice.com) or a dealer.

### Diagram index

| Diagram | Page | Diagram | Page |
| --- | --- | --- | --- |
| VIN anatomy | [#f-vin](#f-vin) | Active grille shutter | [#f-shutter](#f-shutter) |
| Engine layout | [#f-engine](#f-engine) | Readiness drive cycle | [#f-cycle](#f-cycle) |
| Sensor & component map | [#f-sensor](#f-sensor) | Battery state of charge | [#f-batt](#f-batt) |
| Exhaust, cat & O2 layout | [#f-exhaust](#f-exhaust) | Flowchart — catalyst (P0420/P0430) | [#f-flowcat](#f-flowcat) |
| O2 waveforms | [#f-o2](#f-o2) | Flowchart — lean fuel trim | [#f-flowlean](#f-flowlean) |
| CAN network topology | [#f-can](#f-can) | Flowchart — grille shutter (P05B0) | [#f-flowshut](#f-flowshut) |
| EVAP system | [#f-evap](#f-evap) | Flowchart — network & battery | [#f-flownet](#f-flownet) |
| Cooling system | [#f-cool](#f-cool) | Flowchart — radio/SYNC/audio | [#f-flowaudio](#f-flowaudio) |
| Turbo oil & coolant circuits | [#f-turbo](#f-turbo) | Flowchart — low power / boost | [#f-flowboost](#f-flowboost) |
| Drivetrain layout | [#f-drive](#f-drive) | Live-data charts | [#f-live1](#f-live1) |
| Tire rotation | [#f-rot](#f-rot) | Service-life chart | [#f-life](#f-life) |
| Trailer connectors | [#f-trailer](#f-trailer) |  |  |

![Sensor and component functional map — air path, engine sensors, fuel/EVAP and exhaust path. Illustrative.](fig/sensor_map.svg){: #f-sensor }

*Sensor and component functional map — air path, engine sensors, fuel/EVAP and exhaust path. Illustrative.*


## 29 Maintenance Record Log {: #logs }

A written history is worth real money at resale and makes diagnosis faster. Fill these in by hand, or keep a photo of each receipt with the date and mileage. Starting point: **161,947 miles on Nov 28, 2026**. The [PDF](guide.pdf) has full-page printable worksheets; the tables below are a shorter web copy.

| Baseline | Value | Baseline | Value |
| --- | --- | --- | --- |
| Odometer at scan | 161,947 mi | Codes stored | P0420, P0430, P05B0, U3000, U0121, U0100 |
| LTFT B1 / B2 (avg) | +6.47% / +8.22% | Coolant range | 183–201°F |
| Oil / filter spec | 5W-30 WSS-M2C946-B1 · FL-2062 · 6.0 qt | Lug torque | 150 lb-ft |

### Oil & filter changes

| Date | Mileage | Oil brand / spec | Qty | Filter # | Shop / DIY | Notes (leaks, level) |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

### Tire rotations, pressure & alignment

| Date | Mileage | Pattern | Torque checked | Tread (LF/RF/LR/RR) | Pressure set | Notes |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

### Fluid services (trans, axle, coolant, brake)

| Date | Mileage | Fluid / system | Spec used | Qty | Shop | Notes |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

### Repairs & diagnostics

| Date | Mileage | Code / symptom | Work performed | Parts (part #) | Cost | Shop |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

### Recall & bulletin checks

| Date | Checked at | Recall / TSB # | Status | Notes |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

### Fuel & mileage tracker

| Date | Odometer | Miles since fill | Gallons | MPG | $ / gal | Notes (towing, highway, city) |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

### Scan history

| Date | Mileage | Tool | Codes found | Readiness | LTFT B1/B2 |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |


## 30 Standards & Best Practices {: #standards }

The advice in this guide rests on published industry standards and professional practice. Here is what those standards are and why they matter to an owner.

### Diagnostic standards

| Standard | What it covers | Where you see it |
| --- | --- | --- |
| **SAE J1979** / ISO 15031-5 | OBD-II diagnostic services: readiness, freeze frame, live data (PIDs), stored, pending and permanent codes | Every generic reading your Innova tool takes |
| **SAE J2012** / ISO 15031-6 | DTC format (P/B/C/U + four characters) and failure-type bytes such as "-42" | U3000-42, P05B0-00 |
| **SAE J1962** | The 16-pin diagnostic connector and its standard pins | DLC under the dash |
| **SAE J1930** | Standard names and acronyms for components (MAF, ECT, IAT, CKP…) | Sensor names in this guide |
| **ISO 15765-4** / **ISO 11898** / SAE J2284 | Diagnostics over CAN; CAN physical layer and termination | U-codes, 60 Ω bus check |
| **40 CFR Part 86 / CARB OBD-II** | Federal and California OBD requirements, including permanent codes and monitors | Why permanent codes can't be cleared |

### Fluids & materials standards

| Standard | What it covers |
| --- | --- |
| **SAE J300** | Engine-oil viscosity grades (5W-30) |
| **API** service categories (SN, SN Plus, SP) & "donut" | Gasoline-engine oil performance, including protection against low-speed pre-ignition in turbo direct-injection engines (SN Plus/SP) |
| **ILSAC GF-5 / GF-6A** "starburst" | Fuel-economy and emissions-system protection for passenger-car oils |
| **Ford WSS-M2C946-B1** | Ford's engine-oil specification for this engine — the one that matters most |
| **Ford WSS-M2C949-A** (MERCON ULV) | 10R80 transmission fluid |
| **Ford WSS-M2C942-A** | 75W-85 synthetic axle lubricant |
| **Ford WSS-M97B44-D2** | Orange engine coolant |
| **FMVSS 116** / Ford WSS-M6C65-A2 | Brake fluid (DOT 4 LV) |
| **SAE/USCAR-36** | Oil-filter performance standard Ford accepts when Motorcraft isn't available |
| **SAE J2863** | Trailer connector reference for light vehicles |

### Professional practice (ASE-style)

- **Verify the complaint, then test, then replace.** ASE-certified technicians are trained to confirm a fault with measurements before replacing parts — exactly the approach of the flowcharts in Part II.
- **Use the manufacturer's information.** Torque values, fluid specs and procedures come from Ford service information for this VIN; generic values are a fallback.
- **Check TSBs and recalls first.** The manufacturer may already have a fix.
- **Look for an ASE-certified technician** (the blue seal) and, for body work, aluminum-repair-trained shops.

### Torque best practices

- Use a calibrated click-type torque wrench; store it at its lowest setting.
- Clean threads; follow Ford guidance about lubricating threads (dry vs lubricated changes clamp load). Don't oil wheel studs unless Ford specifies it.
- Tighten in a star/cross pattern in stages (e.g., snug → 50% → 100%).
- Use new fasteners where Ford specifies torque-to-yield or one-time-use bolts.
- Re-check wheel torque after 100 miles.

### Shop safety

- Lift at Ford's jacking points; support on jack stands rated for the load (ASME PASE standard for portable automotive service equipment). Chock the wheels.
- Wear eye protection and nitrile gloves; used oil and gear oil are skin irritants.
- Let the exhaust and turbos cool — they stay dangerously hot long after shutdown.
- Disconnect the battery negative before electrical work (then reset the BMS).
- Never open a hot cooling system. Recycle all fluids and batteries.
- A/C uses R-1234yf; service requires certified technicians and equipment (EPA Section 609).

## 31 Glossary {: #glossary }

| Term | Meaning |
| --- | --- |
| ABS | Anti-lock Brake System module; also supplies wheel-speed and stability data |
| ACM | Audio Control Module — radio tuner/amplifier functions |
| APIM | Accessory Protocol Interface Module — the SYNC computer |
| Bank 1 / Bank 2 | Cylinder banks; Bank 1 contains cylinder 1 (passenger side on this engine) |
| BMS | Battery Monitoring/Management System — sensor on the negative battery cable |
| CAC / intercooler | Charge-air cooler that cools compressed air from the turbos |
| CAN | Controller Area Network — the data bus modules use to communicate |
| Catalytic converter | Exhaust device that converts HC, CO and NOx into less harmful gases |
| Closed loop | Engine computer adjusting fuel using O2 sensor feedback |
| DI / PFI | Direct injection (into cylinder) / port fuel injection (into intake port) |
| DLC | Data Link Connector — the OBD-II port |
| DTC | Diagnostic Trouble Code |
| EcoBoost | Ford's family of turbocharged, direct-injected gasoline engines |
| EO number | CARB Executive Order — certifies an aftermarket part as emissions-legal |
| EVAP | Evaporative emission system — captures fuel vapors |
| FDRS | Ford Diagnosis and Repair System — dealer diagnostic software |
| Fuel trim (STFT/LTFT) | Short- and long-term fuel corrections; + adds fuel (lean), − removes fuel (rich) |
| GCWR / GVWR | Gross Combined / Gross Vehicle Weight Rating |
| GWM | Gateway Module — links the vehicle's networks |
| IAT | Intake Air Temperature |
| KAM | Keep-Alive Memory — learned values in the engine computer |
| Lambda | Air-fuel ratio relative to ideal; 1.00 = stoichiometric |
| MAF / MAP | Mass Air Flow sensor / Manifold Absolute Pressure sensor |
| Monitor | Self-test the engine computer runs (CAT, EVAP, O2S…) |
| OASIS | Ford dealer system showing VIN-specific recalls and programs |
| PCM | Powertrain Control Module — the engine/transmission computer |
| PCV | Positive Crankcase Ventilation — routes crankcase vapors to the intake |
| Permanent DTC | Code that clears only after the system passes its test |
| PSCM | Power Steering Control Module (electric power steering) |
| S1 / S2 | Sensor 1 (upstream) / Sensor 2 (downstream) of the converter |
| TCU | Telematics Control Unit — the truck's cellular modem |
| TPMS | Tire Pressure Monitoring System |
| TSB | Technical Service Bulletin — Ford repair guidance for known issues |
| VCT | Variable Cam Timing — oil-operated cam phasers |
| Wastegate | Valve that bypasses exhaust around the turbine to control boost |
| Wideband sensor | Air-fuel sensor that measures exact mixture (reads mA/lambda) |

## 32 References & Sources {: #refs }

Sources consulted for this guide (accessed November 30, 2026 unless noted). Specs were taken from Ford material wherever possible.

### Vehicle data

1. Innova All-System Scan, Report #129, 2018 Ford F150, VIN 1FTEW1CP1JFC23293, Nov 28, 2026 (PDF supplied by owner), plus Innova app live-data screenshots recorded Nov 28, 2026, 5:15 PM.
2. NHTSA vPIC VIN decoder — https://vpic.nhtsa.dot.gov/api/vehicles/DecodeVinValuesExtended/1FTEW1CP1JFC23293?format=json

### Recalls, complaints & bulletins

1. NHTSA recalls API — https://api.nhtsa.gov/recalls/recallsByVehicle?make=ford&model=f-150&modelYear=2018
2. NHTSA recall lookup by VIN — https://www.nhtsa.gov/recalls
3. NHTSA complaints API — https://api.nhtsa.gov/complaints/complaintsByVehicle?make=ford&model=f-150&modelYear=2018
4. Ford recall lookup — https://www.ford.com/support/recalls/
5. Ford TSB 23-2049 (2.7L cold-start VCT noise, Edge/Nautilus) — https://static.nhtsa.gov/odi/tsbs/2023/MC-10233584-0001.pdf

### Ford specifications & service information

1. Ford Owner Manuals portal (2018 F-150 owner's manual, capacities & specifications) — https://www.ford.com/support/owner-manuals/ and https://www.fordservicecontent.com/
2. 2018 F-150 Owner's Manual, Capacities and Specifications (text mirror used for cross-check) — http://carclubsusa.com/ford/f-150/info/owners-manuals/2018/capacities-and-specifications/
3. BaySheet, 2018 F-150 engine oil and filter by engine (citing Ford owner's manual JL3J 19A321 AB) — https://baysheet.app/vehicles/ford/f-150/2018/engine-oil-and-filter
4. Ford Service Information (Motorcraft Service, professional) — https://www.motorcraftservice.com/
5. Ford SYNC software updates — https://www.ford.com/support/sync-maps-updates/
6. Ford Media Center, "New Ford F-150: Most Advanced F-150 Powertrain Lineup Ever," Aug 9, 2017 — https://media.ford.com/
7. Ford 2018 RV & Trailer Towing Guide, compiled at TowingIQ — https://towingiq.com/towing-capacity/ford/f-150/2018/2-7l-ecoboost-v6/
8. Lug-nut torque, 2018 F-150 owner's manual "Wheels and Tires – Technical Specifications" (150 lb-ft / 204 Nm) — fordservicecontent.com owner manual pages; cross-checked at SpecDove https://specdove.com/ford/f-150/2018/lug-nut-torque/
9. Edmunds, 2018 F-150 SuperCrew XL features & specs (245/70R17) — https://www.edmunds.com/ford/f-150/2018/
10. NOLN "Tech Spec: 2018 Ford F-150" (maintenance intervals) — https://www.noln.net/

### Engine background & reliability

1. Car and Driver, "Tested: 2018 Ford F-150 2.7L EcoBoost V-6 4x2 SuperCrew" — https://www.caranddriver.com/reviews/a19183397/
2. MotorTrend, "Ford Announces 2018 F-150, Expedition Power Figures" — https://www.motortrend.com/news/ford-announces-2018-f-150-expedition-power-figures
3. Kelley Blue Book, "2018 Ford F-150: Ford raises the stakes in the half-ton power game" — https://www.kbb.com/car-news/
4. Motor Reviewer, Ford 2.7L EcoBoost engine profile — https://www.motorreviewer.com/engine.php?engine_id=146
5. 8020 Automotive, Ford 2.7L EcoBoost oil pan leaks and common problems — https://8020automotive.com/

### Standards & regulations

1. SAE International standards (J1979, J2012, J1962, J1930, J300, J2863) — https://www.sae.org/standards
2. API Engine Oil Licensing and Certification System — https://www.api.org/products-and-services/engine-oil
3. ILSAC — https://www.ilsac.org/
4. ASE (National Institute for Automotive Service Excellence) — https://www.ase.com/
5. U.S. EPA, Vehicle and engine tampering / defeat devices — https://www.epa.gov/enforcement/air-enforcement
6. CARB aftermarket parts Executive Orders — https://ww2.arb.ca.gov/our-work/programs/aftermarket-performance-and-add-parts
7. SCDMV, Moving to SC (no emissions inspection listed) — https://www.dmv.sc.gov/vehicle-owners/moving-to-sc
8. U.S. EPA / DOE fuel economy data — https://www.fueleconomy.gov/

### Local businesses (store locators)

1. Crossroads Ford of Sumter — https://www.crossroadsfordsumter.com/contactus.aspx
2. AutoZone Sumter directory — https://www.autozone.com/locations/sc/sumter.html
3. O'Reilly Auto Parts Sumter — https://locations.oreillyauto.com/en-us/sc/sumter/
4. Advance Auto Parts Sumter — https://stores.advanceautoparts.com/sc/sumter
5. NAPA Auto Parts, 530 Broad St — https://www.napaonline.com/en/sc/sumter/store/22008
6. Walmart Supercenter #511 — https://www.walmart.com/store/511-sumter-sc

Product and brand names are trademarks of their respective owners and are used for identification only. Ford, F-150, EcoBoost, SYNC, Motorcraft and MERCON are trademarks of Ford Motor Company. Innova is a trademark of Innova Electronics Corp. This guide is independent and not endorsed by Ford or Innova.

## From the Team: GoC, PiD & Will Lipford {: #ads }

### Generals of Chaos

Generals of Chaos (GoC) is Will Lipford's technology, web and digital-strategy studio in Carolina Beach, NC — a proving ground for infrastructure, observability, automation and the ideas we refuse to leave on paper. This guide is a GoC field report: real data, clear diagrams, honest conclusions.

Need something built, documented, or made to make sense? Say hello at [cbgoc-cloud.top](https://cbgoc-cloud.top).

### Pleasure Island Design

Pleasure Island Design is a cabinet-refinishing studio serving Wilmington and the southeastern North Carolina coast, founded by Nicole Rayment. If your kitchen deserves the same care you give your truck, PiD offers consultations to talk through what's possible.

[pleasureislanddesign.com](https://pleasureislanddesign.com)

### Connect on LinkedIn

Will Lipford — solutions architecture, automation and observability, and the occasional deep dive into a family member's pickup truck. Connect with Will on LinkedIn to follow his work or start a conversation.

[linkedin.com/in/williamlipford](https://www.linkedin.com/in/williamlipford)

### A note from Will

Robert — this truck has clearly worked hard and been looked after. I hope this guide makes the next 100,000 miles easier, cheaper and a little more fun. If anything in here raises a question, call me — I'm always happy to help work through it.

— Will

Confirm recalls by VIN at [nhtsa.gov/recalls](https://www.nhtsa.gov/recalls) · VIN 1FTEW1CP1JFC23293.

*2018 Ford F-150 Owner's Guide & Vehicle Report. Prepared for Robert Rayment · Prepared by Will Lipford / GoC · November 30, 2026. Independent guide — not affiliated with or endorsed by Ford Motor Company or Innova.*
