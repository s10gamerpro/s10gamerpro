# Throw Sugar for Ants — decisions log

Base: retheme of the *Throw Food for Dinosaurs* template (training, server-decided throw, cutscene stage, growing pen, weather, admin, saving).

- Lure = sugar (invented sugars allowed: lollipops, matrix sugar cube...). Better sugar = more luck. Same for biomes and ants.
- Creatures = ants. **Roaming pen** earns passive cash. Offline income: fraction of active, capped; all numbers in config.
- **Training = pull-up bar ring.** Stand in ring, auto pull-ups; AFK allowed. Tapping the x2 bubble gives a slight buff. Bar tiers raise XP.
- **No intro story.** Guided tutorial ([[07-Tutorial]]: arrows + highlights, max four-word sentences, key words highlighted), in the first minute: throw (tap at max power) → reveal → place ant in pen → shop (sugar) → pull-up bar.
- 10 biomes at launch, more per update. Ants: 5 each in biomes 1-5, 6 each in 6-10 (55). Distinct design per ant, one shared rig/animation set. Biome ideas: Sunny Lawn, Picnic Park, Mushroom Grove, Sandy Shore, Cookie Kitchen, Candy Kingdom, Frozen Freezer, Lava Forge, Neon Circuit City, Starlight Nebula.
- Rarities: Common, Uncommon, Rare, Epic, Legendary, Mythic, Secret (more later). Early biomes cap low; new top rarity every ~2 biomes.
- Sizes: Tiny x0.6, Normal x1, Big x2, Huge x4, Colossal x10. Mutations: Golden, Frosted, Rainbow, Glitch, Cosmic. Starting numbers only — to be balanced.
- Five weathers, one per mutation, boosting that mutation's chance; shared cutscene recoloured; HUD countdown.
- **Catch = swat.** After the throw, ants roam across a fixed screen view with rarity labels; tap one with the **swatter** (item tiers). Unlimited misses, no timer, rarer = spawns less. Server spawns and validates.
- Luck roll = [[05-Luck-Slot-Machine]]; throw = [[06-Throw-Slider]] (slider picks biome, tap meter adds timing bonus).
- Index like [[02-Reference-Animal-Index]] with a sugar-trail + bonus per completed biome. Pre-reveal tag for size/mutation, odds shown at reveal, upgrade signs, weather countdown.
- Monetisation: boosts, sugar packs, gold bar, offline x2/cap, pen space, auto-throw, starter pack, cash and power packs (4 tiers, sized in minutes of progress), whale items (name tag, gold trails, pen skin). Every price/number is config; balance by simulator (targets: 1st minute full tutorial, 2nd biome <= 5 min, ~15 min avg session).
- Open: paid random items may be a religious concern — consult a scholar (product-by-product).
- Art/tools: roblox-ai-skills (Blender etc.), no ForgeGUI. Generate one biome at a time.
