# Cold War: World Divided — Development Build 0.5.0

An Unciv Extension Mod project covering the Cold War, 1949–1991.

## Current contents
- `jsons/Units.json`: initial military unit catalogue, including armor, APCs, IFVs, reconnaissance vehicles, fighters, bombers, helicopters and maritime patrol aircraft.
- `jsons/Nations.json`: 33 playable Cold War civilizations, each with a broad city-name pool for sequential city founding.
- `jsons/Buildings.json`: industrial, energy, computing, research, military, urban and public-service buildings, plus historically inspired national projects and wonders, including hardened missile silos and strategic command facilities.
- `jsons/TileResources.json`: Cold War strategic minerals, energy resources and historically relevant luxury commodities, with resource types, terrain placement, reveal technologies and yields.
- `jsons/Units.json`: added SSN attack submarines, SSBN ballistic-missile submarines, and representative ICBM/SLBM units.
- `development_catalog.json`: development reference with all civilization city lists and building-category notes.
- `CREDITS.txt`: project attribution.

## City-name coverage
The city lists are intentionally extensive and cover major cities, industrial centers, ports, regional capitals and strategic locations. They are not literally every municipality, village or settlement in the world. Several city names reflect the Cold War period (for example, Leningrad, Stalingrad, Bombay and Calcutta). Names and transliterations should receive a historical and localization review.

## Buildings
Buildings are designed around Unciv's existing yield system: production, science, gold, food, culture and happiness, with limited city defense/health effects. Historical projects such as Baikonur, Los Alamos, CERN and Itaipu are represented as wonders or national wonders. This is an initial content pass; costs, technology prerequisites and balance need testing in the exact Unciv version and base ruleset.

## Cold War Realism difficulty
- The custom difficulty aims for strategic scarcity rather than extreme AI cheating: tighter human unit supply, slightly higher research/unit/building costs, lower happiness, and more dangerous/frequent barbarian pressure.
- The AI receives modest growth, cost and maintenance advantages, not massive free armies or blanket production multipliers.
- Select **Cold War Realism** when starting a new game. Difficulty settings are fixed at game creation.

## Insurgency, security and national institutions
- The extension mod cannot replace the engine's Barbarian nation or add a new autonomous terrorist faction with custom spawning logic. The difficulty therefore models a harsher irregular-threat environment through the existing barbarian system.
- Internal Security Directorate, Civil Defence and Emergency Network, and Underground Network Disruption Office are city-building abstractions for resilience and counter-subversion. They do not simulate real-world attack methods.
- National projects include Chernobyl Nuclear Power Plant (located in the Ukrainian SSR), the Soviet Higher Education Network, Los Alamos, Kurchatov Institute, Baikonur, SAC HQ, MITI and other national research institutions. The Soviet higher-education project is based on 883 higher-education institutions in 1980/81, not 700 universities.
- Nuclear shipyard buildings represent specialized naval-industrial capacity. In an extension mod, they cannot add a separate city production queue or automatically restrict SSN/SSBN production to those buildings without supported engine mechanics.

## Important development notes
- This is an **early development build**, not the finished megamod.
- Unit and building stats are first-pass placeholders and require in-game playtesting.
- The mod is an Extension Mod and does not intentionally remove vanilla content.
- Some aircraft categories are temporarily represented using existing vanilla unit types to maximize compatibility.
- Prototype names are explicitly marked; prototypes are not assumed to have entered operational service.
- The two world maps, full custom technology tree, resources, advanced diplomacy systems, and translations are still under development.
- The city lists are curated gameplay pools, not exhaustive gazetteers of every settlement.

## Nuclear forces and resources
- Attack submarines (SSN) and ballistic missile submarines (SSBN) are separate unit entries. SSBNs have the existing Unciv carrier-style missile capacity unique.
- Representative silo-based ICBMs and submarine-launched ballistic missiles are separate missile units. The roster is illustrative, not an exhaustive inventory of every deployed missile variant.
- Resource entries distinguish strategic materials (uranium, rare earth elements, titanium, cobalt, tungsten, etc.) from luxury trade goods (coffee, cocoa, tea, tobacco, silk, diamonds, pearls, and others). Historical notes describe Cold War-era production centers; random map placement is not a literal historical deposit map.
- The new submarine and missile units currently reuse Unciv's built-in Submarine and Missile visual classes. No third-party sprite assets have been bundled yet; this avoids redistributing artwork without a confirmed compatible license.

## Installation
1. Extract the `Cold-War-World-Divided` folder into Unciv's `mods` directory, or load the mod from a trusted repository/URL.
2. Enable the mod alongside the default ruleset when starting a new game.
3. Start a new game for testing. Existing saves may not safely acquire all new content.

## Compatibility and references
This is an Extension Mod (`isBaseRuleset: false`). Nation and building JSON fields follow the current Unciv modding documentation. Technology names, resource/improvement availability, and all unique effects still need validation against the exact base ruleset version.

- Unciv civilization and building JSON documentation: https://yairm210.github.io/Unciv/Modders/Mod-file-structure/2-Civilization-related-JSON-files/
- Unciv modding guide: https://github.com/yairm210/Unciv/blob/master/docs/Modders/Making-a-new-Civilization.md
- Unciv building JSON schema: https://raw.githubusercontent.com/yairm210/Unciv/master/docs/Modders/schemas/Buildings.schema.json

## Credits and attribution
- **Mod implementation and generated project files:** ChatGPT (OpenAI), acting as the AI development assistant.
- **Project concept, creative direction, and prompts:** Renan.
- **Historical references:** entries are intended to be historically grounded; individual dates, names, transliterations and technical details remain subject to review.

The project structure and generated content were produced with ChatGPT from Renan's prompts and creative direction.


## Atualização 0.4.0

Expansão naval da Guerra Fria, perfis estratégicos de IA, diálogos diplomáticos e projetos nacionais que representam exercícios militares históricos. Consulte `NAVAL_AND_AI.md` para o escopo, limitações e validação.











## Version 0.6.0 — Infantry and research
Adds 350 national infantry formations (10 for each of 35 playable countries), national research establishments and a native Cold War technology branch. See `INFANTRY_AND_RESEARCH.md`.


## National landmarks (0.7.0)

Version 0.7.0 adds 36 exclusive national landmarks, one for each playable country. Examples include Mount Rushmore, the Lenin Mausoleum, the Eiffel Tower, CN Tower, Berlin Fernsehturm, Brandenburg Gate, Great Wall, Aswan High Dam, Christ the Redeemer, and Sydney Opera House. Each is a national wonder with moderate culture, production, and happiness bonuses. See `NATIONAL_LANDMARKS.md` for the full catalogue and historical notes.


## 0.8.0 — Global Cold War Expansion

Adds air forces, strategic missile systems, national research institutions, intelligence and electronic-warfare infrastructure, space-race projects, military-industrial facilities, paramilitary and support formations, CBRN/civil-defence infrastructure, logistics, and international institutions. The expansion builds on the 35 national research landmarks already present in the project and adds international world wonders, 70 exclusive national aircraft entries (two for each playable country), shared aviation support units, strategic missile units, support formations, and additional strategic/luxury resources.

### International organizations and alliance economy
The UN, NATO, Warsaw Pact, COMECON, Non-Aligned Movement, European Communities, IAEA, World Bank/IMF and related bodies are represented as unique world-wonder institutions. Actual diplomatic agreements remain native Unciv diplomacy: defensive pacts, open borders, research agreements and gold-per-turn trade can be negotiated in the diplomacy screen. A recurring gold transfer can therefore be agreed manually between partners. The extension cannot automatically tax or distribute a percentage of every ally's income, nor create a custom alliance panel or treaty workflow.

### Technical scope
All effects are expressed through existing Unciv unit classes, technology prerequisites, building yields and resources. No custom Lua automation, new interface, autonomous international organization AI, scripted coups/crises, automatic alliance-income pool, or map placement of landmarks is included. Helicopter and some specialist roles are abstracted using existing air/land classes where Unciv has no dedicated class in the base ruleset.

### Historical scope
Aircraft and missile names are representative national operators and programmes. Prototype/development labels must not be interpreted as operational service. Some aircraft are modelled as tactical strike units through the Bomber class; strategic nuclear weapons are abstract gameplay units and do not represent real technical specifications.






## 1.1.0 — Artilharia e forças de mísseis

A expansão acrescenta 69 unidades de peças rebocadas, obuseiros autopropulsados, artilharia pesada, lançadores múltiplos de foguetes e lançadores de mísseis táticos e estratégicos, com designações históricas. Foram adicionadas 3 tecnologias de progressão e ícones originais em pixel art para as unidades. Os sistemas são abstrações de jogo: alcance e força não reproduzem especificações reais.


## Version 1.1.0 — Generals and the Space Race

Adds historical Great Person name pools, 35 historically named elite formations across the playable nations (29 new entries plus six existing matching formations) (29 new entries plus six existing matching formations), national hero memorial/research wonders, and a competitive sequence of space-race world wonders from the V-2 legacy and Redstone through Mir and Energia-Buran. Space-race completions provide permanent science, production, gold and culture yields, with selected projects improving City-State diplomacy through supported native uniques. See `SPACE_RACE_AND_HISTORICAL_FIGURES_1.1.0.md`.


## 1.1.0 — National speeches, celebrations and public morale

- Added 35 nation-specific national-day, royal-birthday, republic-day and remembrance broadcast wonders, one for each playable nation.
- These projects provide permanent +2 global happiness, +2 culture, +1 gold and a +1 City-State influence resting-point bonus.
- Existing national memorials and monuments without a happiness yield now provide +1 happiness.
- Space-race milestones now provide at least +2 happiness and a +1 City-State influence resting-point bonus, in addition to their existing science, production, gold and cultural yields.
- The speech/celebration layer is represented through historical wonder names, quotations/descriptions and standard yields. It does not create a custom speech-choice interface or automatically recurring calendar events. Happiness and City-State effects are permanent ruleset effects while the wonder remains owned.

## Field Medical Services (1.2.0)

Adds four shared medical formations and 35 national field-medical service units, with historically grounded service names, battlefield roles, native adjacent-unit healing effects, and transparent period-uniform icon archetypes. See `FIELD_MEDICAL_SERVICES_1.2.0.md`.


## Version 1.4.0 — Engineering and Humanitarian Services

Adds 70 national engineering buildings, 35 national combat-engineer formations, civil engineering specialists, bridging engineers and the International Committee of the Red Cross (founded 1863). See `ENGINEERING_AND_HUMANITARIAN_SERVICES_1.3.0.md` for historical notes and engine limitations.


## Version 1.4.0 — Heavy Engineering Machinery

Adds 16 historically named heavy civil and military engineering vehicles with dedicated 128×128 icons. See `HEAVY_ENGINEERING_MACHINERY_1.4.0.md`.


## Version 1.5.0

Adds 35 national industrial complexes with unique factory portraits and local +50% production specializations, plus Great Engineer building acceleration. See `INDUSTRIAL_SKILLS_AND_FACTORY_SKINS_1.5.0.md`.


## Version 1.7.0 — Industrial doctrines and CBRN defence

National industrial complexes now distinguish market-oriented systems (private suppliers, contracts, flexible procurement: additional Gold and Production), state-planned systems (central allocation and mobilization: additional Production), and mixed systems. These are static national building bonuses, not a dynamic economic simulation or player-selected promotion tree.

Adds 35 national CBRN defence formations and three shared support units, plus civil-defence and radiological-recovery buildings. Nuclear detonations use the base game engine effects (blast damage, affected units/cities and fallout where supported by the underlying ruleset); the extension adds preparedness and recovery infrastructure, not custom timed radiation, contamination spread, cancer, genetic or population-event simulation. CBRN units support recovery of adjacent units when those units use the healing action; they do not automatically clear map fallout.


## Version 1.8.0 — Strategic Infrastructure & National Logistics

Adds national strategic infrastructure projects for all 35 playable countries, plus shared petroleum, rail, power, food, underground logistics, telecommunications, military logistics, industrial dispersal, port, water and repair facilities. Adds eight technologies. Effects use standard city yields and production uniques; they do not simulate tile-by-tile logistics, national stockpile depletion, automatic power outages or dynamic reconstruction events.


## Version 1.9.0 — Historical tank icons and events

Adds 16 dedicated tank icons and eight native decision events. See `CHANGELOG_1.9.0.md`.
