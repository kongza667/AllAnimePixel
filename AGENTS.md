# ALL ANIME PIXEL

Source of truth: src/. Build with `node tools/build.mjs`. The generated .rbxlx is a new menu RPG; the earlier Desktop place is a separate preserved prototype.

Follow the user's 2026-12-11 master prompt and UI override. No walking, avatar navigation or physical NPC interactions. Exactly six primary categories: Battle, Heroes, Summon, Items, Social, More. Hide features that do not exist. One feature panel at a time. Four active heroes. Server owns combat, currency, inventory, summons and rewards.

Read PROGRESS.md before continuing. Keep real test evidence in TEST_REPORT.md. Never call temporary pixel rendering production art. Never invent asset IDs. Keep paid products, trading and publishing disabled. Studio profile storage is explicitly memory-only until persistence can be tested on an authorized published test place. Do not overwrite the old game's data stores.

The latest hero/form overrides are authoritative: retain H001–H050 and exactly 15 eligible heroes / 24 additional permanent forms. The user explicitly approved rarity as supplied in data/heroes_v1.json: Common 4, Rare 8, Epic 10, Legendary 13, Mythical 8, Celestial 5, Transcendent 2. Do not silently change this to the conflicting prose distribution.

Continue from TASKS.md, beginning with focused skill parity and passive-interaction tests for H001/H038/H049. Keep live-cloud tests distinct from injected storage tests, and distinguish execution coverage from production balance. A passing 51-check suite does not mean the complete master prompt is done.

StudioFixture is opt-in QA only, restricted to IsStudio plus memory storage. The shipped build must have no AAP2StudioFixture enabling attribute. Use fresh module clones for verification to avoid require caching; clean only transient test objects created by the test itself. Rebuild from source for the deliverable instead of saving test clones into the final place.
