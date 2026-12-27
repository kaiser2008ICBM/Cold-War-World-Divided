# Cold War Realism, Insurgency & National Infrastructure (0.5.0)

## Difficulty
The new `Cold War Realism` difficulty is intended as the default recommended challenge. It uses Unciv's supported difficulty fields: human logistics are constrained, upkeep and development are somewhat more expensive, happiness is tighter, and barbarian pressure is more dangerous. AI advantages are deliberately modest. This is a gameplay abstraction, not a literal economic model of every country.

## Terrorism and insurgency abstraction
A normal extension mod cannot create a new autonomous faction with custom AI, spawn rules, clandestine actions or a bespoke terrorism interface. This release therefore uses the existing barbarian pressure as an abstract irregular-conflict layer and adds city buildings for internal security, civil defence and disruption of clandestine violent networks. No operational attack details or tactics are represented.

## National infrastructure
- Soviet Higher Education Network: represents the USSR's broad higher-education system. Statistical tables report 883 higher-education institutions in 1980/81; this is not 700 universities.
- Chernobyl Nuclear Power Plant: Soviet national wonder located in the Ukrainian SSR. It represents the plant's pre-1986 energy role; Unciv extension mods cannot create a bespoke historical accident event.
- Other national projects include Los Alamos, Strategic Air Command HQ, Baikonur, Kurchatov Institute, Tupolev Design Bureau, MITI, Royal Aircraft Establishment, CEA, ITA and TIFR.

## Naval industry
Nuclear shipyard, Strategic Naval Construction Complex and Submarine Reactor Engineering Center provide city-level production/science abstractions. They do not create a separate shipyard queue; ships remain produced through the normal city production interface.

## Technical boundaries
Unciv extension mods add ruleset data and use existing engine mechanics. They cannot independently add new UI actions, new autonomous factions, custom event scripts or custom AI logic. The new difficulty and building entries use existing data structures; all prerequisites and effects still need in-game validation against the user's installed Unciv version and base ruleset.

## Credits
- Mod implementation and generated project files: ChatGPT (OpenAI), AI development assistant.
- Project concept, creative direction and prompts: Renan.
