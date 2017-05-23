This is where miscellaneous thoughts during development go and stay, regardless of whether they're used or not.

- - -

- Maybe make it so that most creatures won't attack you for no reason? i.e. every creature has some sort of 'purpose' or preexisting 'life' of sorts, albeit just one made out of some very simple tasks, possibly being done in a routine that spans an arbitrary timespan. Reasons for attacking the player would then fall along the lines of things like hunger, territory, or in the case of machines directive (which would probably fall under territory in some cases?)

- Maybe use World Machine ( http://www.world-machine.com/ ) to help with terrain creation?

- Allow the player "Out of Bounds" in a way? i.e. usually paths will be constructed through series of rooms or confined sections, however players can also be provided a way of exiting the main path (i.e. flying as a pegasus) as a way of allowing the player exercise their spatial reasoning and be rewarded for it with shortcuts and other secrets?

- LEVELLING THOUGHTS
    - Thinking about a finite number of levels that gets capped by an end-value, more specifically something like going through the greek alphabet ( https://en.wikipedia.org/wiki/Greek_alphabet ) from start to finish, or maybe even splitting into tiers of an even smaller number of letters (i.e. something like α1-5, β1-5, γ1-5, δ1-5, etc, picking and choosing up to Ω1-5)? maybe with some rarer, "weird" middle-tiers to act as a kind of special between-tier?

- POTION SYSTEM THOUGHTS
    - What if I did some weird stuff with potion systems? i.e. consider that all potions have an upside and a downside, like a health potion needing a cooldown between uses as is in terraria, or an "Eversoar Potion" in this case that gives any flying character that ingests it unlimited flying for a period of time, but then has a cooldown period where they are straight up unable to fly for just as long or even longer. This would very much be a massive problem to the player and probably be taken into consideration when using the potion.
    - Now let's introduce a secondary type of "potion-ish" object I'll call an Elixir. The sole purpose of an elixir is to mitigate the effects of certain *types* of debuff, say in this case one which shortens specifically cooldowns that prevent an action from being used, and the percentage decrease to the debuff depends on the level (discussed earlier) of the potion.
    -Another layer that *could* be added on but is still up in the air as to whether it would work in the game or not is that, in the presence of a sort of "degradation" system for gear, I could allow certain elixirs or potions to have smaller-amount crafting recipes out of things that are harder to get *because* they come from a degraded form of an item. for example, say chain mail slowly degrades into rusty chain mail and loses a fair chunk of its power. Usually this would warrant throwing away the crappy armor once new armor was gotten, but the option to give it to a teammate that could create an elixir out of it could come into play and start to add interesting purposes to items that would otherwise be useless.

- "telescope" item of sorts that lets you zoom out and/or be able to look farther away?

- Spell "Lockdown" completely binds a target for as long as a player has mana left, as it drains at a rate relative to the target's stats or subset of stats? Can be interrupted by attacking the caster? Caster can't do anything else while the spell is sustained, or maybe they can but casting other spells could be a bit more risky for them as it adds extra drainage to their already-draining mana pool?

- HP in discrete chunks with overlaying things like armor, magical barriers and shields? Maybe use the way enemy health is divided up as a subtle way to add a 'mechanic' that allows players to see ahead of time where, say, a boss's phase changes, solely through how their health is partitioned? e.g.

![Health Concept Diagram](https://my.mixtape.moe/vocjda.png)

- Initial skills concept:

![Skill Concept Diagram](https://my.mixtape.moe/xqyivm.png)

- Maybe have some kind of 'outland' acting as a huge connective area that doesn't belong to any particular structure? (not a hub, more like a discrete area that is a large plain of sorts)? Originally was thinking about it being a large ground where 'anything goes' to stay as a permanent PvP-allowed zone while the rest of the much smaller areas were kept PvE-only but having a PvP system akin to terraria's along with areas where you simply aren't allowed to turn it on would probably just straight up fine?
    - There was also the idea that it could also be used as a neutral zone where players could build structures, but that seems kind of tacked-on when I think about it, i.e. having enemies drop some kinds of objects that could be used to construct things.
    - However still having an outland to be a sort of vast, connective stretch where assorted things just *can* take place is still something that sounds good in my book. As well as having the area be host to all sorts of creatures from weaker-end to boss-tier and above in all manner of shapes and sizes.

- COMBAT CONCEPTS
    - I was thinking of making combat in two different ways for MP Horso (the in-dev actual name of the project) for a while. These ways were:
        1. Turn-based drop-in-drop-out style, where players who weren't already in the fight can hop in and start being taking action once the last round had finished clearing up (they're immune to everything upon entering). Rounds go in order of: all players take their turn at once (within a time limit to make sure some asshole can't hold up the turn for an hour) and once everyone has taken their turns then the enemies all take their turns. Staying out of the range of a fight for long enough exits you from the fight. You can evade enemies by moving away from them, but you have to preempt their attack as if it goes off *while* you're trying to get away then it'll hit you based off of your position when the attack started.
        2. A more xenoblade-like combat system that's "turn-based" of sorts, but more reliant on cooldowns to keep the structure more than actual turns. Stay close enough to an enemy for your given weapon to automatically attack.
    - In the end I've decided to consider a weird, modified version of 2 that acts a bit more like a hybrid between terraria's system and xenoblade's system. Melee-types have the capability of auto-attacking by holding down the attack button (only clicking it allows you to manually control your attacks while still abiding by the cooldowns) while in range and hit harder than a respective ranged-type, but of course this leaves you vulnerable to getting hit and depending on weapon your attacking may be slow. Meanwhile, a ranged weapon lets you stay out of the range of melee-type attacks, leaving you only the much easier to dodge ranged attacks (which, unlike melee attacks, which check to see if your position at the start of the attack is in range, just fire a projectile that travels at a speed), but in this case you'll have to deal with things like running out of ammunition, as well as having to go harder through the levels of gear as the power curve for levels of ranged weapons doesn't climb as sharply as melee weaponry does.
