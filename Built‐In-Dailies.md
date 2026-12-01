The module comes bundled with built-in dailies, some dailies may slightly alter parts that were done by the system on occasion but the consensus is "if it is handled by the system, don't reinvent the wheel", so nothing is done related to crafting or spell preparation as those are fully integrated already in the sheet.

> [!WARNING]
> Some system `Rule Element` conflict with the automation of the module, whenever a daily is prepared, any such RE will be removed from the item and not put back. Because of that, if you end up not using the module (or the particular daily) anymore, you are gonna need to replace the item in the sheet. The affected dailies will be flagged with a ☢️.

# Character Dailies

### Languages

- [Ancestral Linguistics](https://2e.aonprd.com/Feats.aspx?ID=1407)
- [Bort's Blessing](https://2e.aonprd.com/Equipment.aspx?ID=476)

### Skills

- [Ancestral Longevity](https://2e.aonprd.com/Feats.aspx?ID=4405) ☢️
- [Ageless Spirit](https://2e.aonprd.com/Feats.aspx?ID=2393) ☢️
- [Ancient Memories](https://2e.aonprd.com/Feats.aspx?ID=3944) ☢️
- [Flexible Studies](https://2e.aonprd.com/Feats.aspx?ID=1446) ☢️
- [Quick Study](https://2e.aonprd.com/Feats.aspx?ID=2003)
- [Thaumaturgy Tome](https://2e.aonprd.com/Implements.aspx?ID=7) ☢️

### Resistances

- [Elementalist Dedication](https://2e.aonprd.com/Feats.aspx?ID=2986)
- [Ganzi Heritage](https://2e.aonprd.com/Heritages.aspx?ID=129)
- [Proteankin](https://2e.aonprd.com/Feats.aspx?ID=7198)

### Feats

- [Adaptive Talent](https://2e.aonsrd.com/classes/1-envoy)
  - [Endlessly Adaptive](https://2e.aonsrd.com/feats/481-endlessly-adaptive)
- [Combat Flexibility](https://2e.aonprd.com/Classes.aspx?ID=7)
  - [Improved Flexibility](https://2e.aonprd.com/Classes.aspx?ID=7)
- [Experimental Spellshaping](https://2e.aonprd.com/ArcaneThesis.aspx?ID=6)

### Spells

- [Trickster's Ace](https://2e.aonprd.com/Feats.aspx?ID=598)

### Scrolls / Gems

- [Basic Scroll Cache](https://2e.aonprd.com/Feats.aspx?ID=2054)
  - [Expert Scroll Cache](https://2e.aonprd.com/Feats.aspx?ID=2056)
  - [Master Scroll Cache](https://2e.aonprd.com/Feats.aspx?ID=2057)
- [Scroll Esoterica](https://2e.aonprd.com/Feats.aspx?ID=3713)
  - [Elaborate Scroll Esoterica](https://2e.aonprd.com/Feats.aspx?ID=3720)
  - [Grand Scroll Esoterica](https://2e.aonprd.com/Feats.aspx?ID=3730)
- [Scroll Adept](https://2e.aonprd.com/Feats.aspx?ID=5040)
- [Viper Firmware](https://2e.aonsrd.com/classes/8-technomancer/programming-languages/4-viper)

### Divine Ally

- [Blessed Armament](https://2e.aonprd.com/Classes.aspx?ID=4)
  - [The Tenets of Good](https://2e.aonprd.com/Tenets.aspx)
  - [The Tenets of Evil](https://2e.aonprd.com/Tenets.aspx)
  - [Radiant Blade Spirit](https://2e.aonprd.com/Feats.aspx?ID=240)
  - [Radiant Blade Master](https://2e.aonprd.com/Feats.aspx?ID=262)
  - The system's `Effect: Blessed Armament` isn't needed anymore

### Mind Smith Dedication

- [Mind Smith](https://2e.aonprd.com/Archetypes.aspx?ID=194)
  - [Malleable Mental Forge](https://2e.aonprd.com/Feats.aspx?ID=3868)
  - [Metallic Envisionment](https://2e.aonprd.com/Feats.aspx?ID=3871)
  - [Runic Mind Smithing](https://2e.aonprd.com/Feats.aspx?ID=3870)
  - [Advanced Runic Mind-Smithing](https://2e.aonprd.com/Feats.aspx?ID=3872)

### Warshard Warrior Dedication

- `Warshard Weapon`
- `Warshard Rune`
- `Transmute Weapon`

### Retraining

- [Wandering Feats](https://2e.aonprd.com/Traits.aspx?ID=843)

### Others

- [Boolded by the Dead](https://2e.aonprd.com/Backgrounds.aspx?ID=648)
- [Root Magic](https://2e.aonprd.com/Feats.aspx?ID=2147)
- [Ceremonial Knife](https://2e.aonprd.com/Feats.aspx?ID=5001)

### Starfinder

- [Core Memories](https://2e.aonsrd.com/classes/6-witchwarper/anchors/1-core-memories)

# Consume a Ration

You can choose to consume a ration or not during daily preparations, the module will tell you how many total charges remain on the character (though only one instance of the item will be checked from the character's inventory)

# Familiar Abilities

Characters with an associated familiar will be asked to select its abilities during daily preparations, the module add temporary abilities to the familiar and will remove them during `Rest for the Night` but will not touch any other ability on the familiar, allowing extra customization if necessary.

> [!NOTE]
> Familiar abilities are added one at a time in the order seen in the interface window, so you can select an ability such as `Flier` first and `Fast Movement (Fly)` second to trigger the later `ChoiseSet` rule element.

> [!TIP]
> You can change the number of familiar abilities that are expected to be selected if you want to customize your familiar with permanent abilities.

# Prepare a Staff / Prepare a Spell Server

Staff spellcasting entries can be found in the `Activations` tab of the character sheet.

The module handles staff preparation, if a character can cast spells and has at least one staff in their inventory, they will be able to prepare it during daily preparations, they will also be able to expend a `prepared` spell from another spellcasting entry if available (including specifics from [Staff Nexus](https://2e.aonprd.com/ArcaneThesis.aspx?ID=10) & [Runelord](https://2e.aonprd.com/Archetypes.aspx?ID=103)) which will add extra charges for the day.

![](./images/spontaneous.webp)

If no `prepared` spell is expended during preparation, they will then be offered the option to consume `spontaneous` slots when casting a staff spell from any `spontaneous` spellcasting entry available, they will be asked to select which slot rank they want to expend for it.

> [!IMPORTANT]
> A character needs to have a prepared or spontaneous spellcasting entry for the module to count it as a spellcaster.

> [!NOTE]
> The staff needs to be currently equipped to cast a spell from it, if not, an extra button will show up in the header of the spellcasting entry allowing you to `Draw`, `Retrieve` or `Pick Up` the staff, if in combat, a chat message will be created indicating that the related action was used.

> [!TIP]
> NPC actors have a way to generate spellcasting entries for staves using the `Generate Spellcasting Entry` button that can be found on staves & codas in their inventory.

# Apparition Attunement (Animist)

Select the apparition feats for the animist for the day (2~4 based on the character's level) ; It will automatically generate the focus and spontaneous spellcasting entries, populate them with their spells and setup the slots for each rank.

- The `Heal` & `Harm` spells are added if you have the `Embodiment of the Balance` class feat
- The `Avatar` spell is added if you have the `Supreme Incarnation` class feature
- The `Animal Form` spell is added if you have the `Walk the Wilds` class feat
- The `Aerial Form` spell is added if you have the `Wind Seeker` class feat
- The `Monstrous Form` spell is added if you have the `Monstrous Inclinations` class feat

> [!TIP]
> You can "retrain" your primary apparition vessel spells using the `Exchange Primary Vessel` button added by the module.

> [!TIP]
> The daily has extra configs allowing you to not automatically set all spells as `signature` or not display the long list in the summary daily message.

> [!NOTE]
> The module will also add the apparitions lores.

# Commander Tactics

Select which of your tactics to prepare for the day, the non-selected tactics will show as disabled in the character sheet.

> [!TIP]
> You can "retrain" your prepared tactics using the `Exchange Tactic` button added by the module.
