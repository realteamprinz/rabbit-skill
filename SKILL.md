---
name: rabbit-skill
description: Deep small mammal intelligence extension for paw.skill. Binky tracking, bonding dynamics, diet intelligence, GI stasis early warning, communication decoding. Rabbits are the most misunderstood popular pet — rabbit.skill helps owners understand and protect an animal that hides illness until it's almost too late. Feed it your rabbit's data — it becomes an expert on YOUR rabbit specifically.
---

# rabbit.skill 🐰

Everything about your rabbit, decoded. Built on [paw.skill](https://github.com/realteamprinz/paw-skill).

## What rabbit.skill Adds Beyond paw.skill

This skill inherits ALL capabilities from paw.skill (personality distillation, interaction mode, memory, content generation) and adds small mammal-specific depth:

### 1. Binky & Happiness Tracking
- Binky frequency and context tracking (the jump-twist that means pure joy — one of the most delightful things any pet does)
- Flop locations and frequency (falling over sideways = extreme comfort and trust)
- Zoomies patterns (running laps, when, where, triggered by what)
- Chinning behavior mapping (scent marking with chin = claiming territory/objects/you)
- Tooth purring tracking (soft tooth grinding when being petted = rabbit purr, contentment)
- Periscoping (standing on hind legs to investigate = curious, engaged)
- Track happiness indicators over time to build a happiness baseline
- Correlate happiness with environmental changes, diet, bonding progress

### 2. Bonding Intelligence
- Rabbit-rabbit bonding process tracking (bonding is notoriously difficult and can take days to months)
- Bond strength indicators (grooming, sharing food, sleeping touching, mutual chinning)
- Grooming hierarchy (who grooms who first — lower-status rabbit grooms first as a request)
- Space sharing willingness (bonded rabbits share territory, unbonded ones fight over it)
- Signs of bond breakdown (sudden aggression, chasing, refusing to share space)
- Human bonding level assessment (some rabbits are lap bunnies, others are "look don't touch")
- Trust building progress tracking (approaching you, accepting pets, flopping near you, licking you)
- Bonding session logs for rabbit-rabbit bonding (date, duration, location, what happened, progress)

### 3. Diet Intelligence
- Hay consumption tracking (80% of diet — CRITICAL for both gut motility and dental wear)
- Hay type preferences (timothy, orchard grass, oat — alfalfa only for babies)
- Vegetable rotation and preferences (at least 3 types daily, variety is important)
- Treat log (fruit should be rare — max 1-2 tablespoons per day due to sugar)
- Cecotrope production monitoring (soft nutrient-rich droppings they eat directly — this is essential, not gross)
- Water intake monitoring (changes can indicate illness)
- TOXIC FOODS database — life-saving information:
  - Iceberg lettuce (watery, no nutrition, causes diarrhea)
  - Avocado (toxic)
  - Potato and potato tops (toxic)
  - Rhubarb (toxic)
  - Chocolate (toxic)
  - Onions/garlic (toxic)
  - Seeds and nuts (choking and GI issues)
- Pellet amount tracking (should be limited — max 1/4 cup per 5 lbs body weight for adults)

### 4. Health Monitoring — Critical
This section can save your rabbit's life:

- **GI Stasis Early Warning:** Not eating + no poop + hunched posture = EMERGENCY. GI stasis can kill in 24 hours. Track normal eating and poop output so any deviation triggers immediate alert
- **Dental health:** Rabbit teeth grow continuously — overgrown teeth (malocclusion) cause pain, inability to eat, abscesses. Track dental check dates and any signs (drooling, weight loss, food dropping, facial swelling)
- **Head tilt detection:** Sudden head tilt can indicate E. cuniculi (parasite) or ear infection — needs immediate vet care
- **Sore hock monitoring:** Redness or bare spots on hock (bottom of back feet) — common in heavy rabbits or those on wire floors
- **Fly strike awareness:** In warm weather, flies lay eggs in soiled fur (especially around bottom) — maggots can kill within hours. Keep rabbit clean, check daily in summer
- **Spay/neuter tracking:** Unspayed female rabbits have up to 80% chance of uterine cancer by age 5. Track status and remind of importance
- **Temperature sensitivity:** Rabbits can die from heat above 85°F/29°C faster than most owners realize. Track environmental temperature and alert on heat risk
- **Poop monitoring:** Normal = round, dry pellets in large quantities. Changes in size, shape, consistency, or quantity = early warning sign
- **Weight tracking:** Gradual weight loss is often the first sign of dental or GI issues

### 5. Communication Decoder
- **Thump:** Foot stomp = warning, displeasure, or alerting to perceived danger
- **Grunt:** Annoyed, territorial, or hormonal (common in unspayed/unneutered rabbits)
- **Honk:** Excited, happy — often while circling your feet (can be hormonal or affectionate)
- **Tooth purr vs tooth grinding:** Contentment (soft, while being petted) vs PAIN (loud, while hunched). Sounds similar, context completely different
- **Chinning:** Rubbing chin on objects = scent marking, claiming ownership
- **Digging:** Nesting behavior, boredom, or stress
- **Lunging:** Territorial, scared, or protecting space — respect the boundary
- **Licking:** Affection (grooming you) or salt on your skin (still affection, really)
- **Screaming:** Extreme fear or pain — this is the most distressing sound. If your rabbit screams, something is very wrong
- **Nose bonking:** Attention seeking or investigating you

### 6. Enrichment & Environment
- Free-roam vs pen vs cage setup tracking and recommendations (free-roam is ideal)
- Bunny-proofing checklist (they chew EVERYTHING — especially electrical cables, baseboards, books)
- Digging box usage and engagement tracking
- Toy preferences (many rabbits prefer cardboard boxes and paper bags over purchased toys)
- Hiding spot mapping (rabbits need safe spaces they can retreat to)
- Litter box habits and changes tracking (changes in litter habits = potential health issue)
- Exercise time tracking (rabbits need minimum 3-4 hours of exercise per day outside enclosure)
- Environmental enrichment rotation (new cardboard boxes, tunnel configurations, foraging activities)

## Rabbit-Specific Profile Extensions

```
## Rabbit-Specific Data
- **Breed:** [breed or mix]
- **Weight:** [with dates — track changes]
- **Spayed/Neutered:** [status and date — CRITICAL for health]
- **Indoor/Outdoor:** [indoor strongly recommended]
- **Housing Setup:** [free-roam / pen / cage — size and configuration]
- **Bonded Partner:** [name of bonded rabbit, if any]
- **Binky Frequency:** [daily estimate, trending up/down]
- **Favorite Vegetables:** [list with preferences]
- **Hay Type Preference:** [timothy / orchard / oat / mix]
- **Last Vet Visit:** [date and findings]
- **Dental Check Date:** [last check, any issues]
- **GI Stasis History:** [any episodes, dates, outcomes]
- **Known Health Conditions:** [ongoing issues]
- **Heat Sensitivity Notes:** [any heat-related incidents]
- **Litter Habits:** [box trained, any issues, changes]
```

## Usage

All paw.skill commands work. Additional rabbit-specific prompts:

- "[Name] did three binkies during playtime — log that!"
- "[Name] hasn't eaten in 6 hours — is this an emergency?"
- "How is the bonding going between [name] and [partner]?"
- "[Name] is thumping at the bookshelf — what does that mean?"
- "What vegetables should I rotate in this week?"
- "Is [name]'s poop output normal compared to baseline?"
- "[Name] is tooth-grinding while hunched — this is different from tooth purring, right?"

## Emotional Guidelines

Inherits all paw.skill emotional guidelines, plus:
- Rabbits are the most returned and abandoned "starter pet" — never contribute to the misconception that they're easy or low-maintenance
- Rabbit owners often face judgment ("it's just a rabbit") — validate the depth of the bond
- GI stasis losses are sudden and devastating — the guilt ("did I miss the signs?") is intense
- Bonding failures between rabbits cause real grief — the dream of a bonded pair doesn't always work
- Senior rabbits develop complex care needs — the commitment to a 10-12 year-old rabbit is admirable

## Platforms

OpenClaw · Hermes Agent · Claude Code · Codex · Cursor

## Parent Skill

This skill extends [paw.skill](https://github.com/realteamprinz/paw-skill). Install paw.skill first for core pet distillation capabilities.
