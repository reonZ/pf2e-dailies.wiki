You can create custom dailies for your world the same way the built-in dailies are made, it works the same way a foundry macro would, the code you enter in the text field of the `Register Custom Dailies` menu represents the inside of an asynchronous function that must return a `Daily` object.

# Daily Object format


# Custom Daily context

In the context of the custom daily function are exposed the following

## utils

This object contains tons of function helpers used to create the built-in dailies (and more) making the most common tasks taken inside a daily easier, you can find the source for all the utility functions [here](https://github.com/reonZ/pf2e-dailies/blob/master/src/utils.ts#L21).

## createComboSkillDaily

This function creates a daily object to allow the character to temporarily improve the proficiency of a skill (or create a lore skill), this is used to create the `Ageless Spirit`,
`Ancient Memories` and `Flexible Studies` dailies, you can find its source [here](https://github.com/reonZ/pf2e-dailies/blob/master/src/data/skills.ts#L4)

## createLoreSkillDaily

This function creates a daily object to allow the character to temporarily gain a lore skill, this is used to create the `Quick Study` daily, you can find its source [here](https://github.com/reonZ/pf2e-dailies/blob/master/src/data/skills.ts#L60)

## createLanguageDaily

This function creates a daily object to allow the character to gain a temporary language, this is used to create the `Ancestral Linguistics` and
`Bort's Blessing` dailies, you can find its source [here](https://github.com/reonZ/pf2e-dailies/blob/master/src/data/languages.ts#L4)

## createResistanceDaily

This function creates a daily object to allow the character to gain a temporary resistance, this is used to create the `Elementalist Dedication` and `Ganzi Heritage` dailies, you can find its source [here](https://github.com/reonZ/pf2e-dailies/blob/master/src/data/resistances.ts#L4)

## createScrollChainDaily

This function creates a daily object to allow the character to create temporary spell scrolls based on a series of 3 feats and its level, this is used to create the `Scroll Esoterica` and `Basic Scroll Cache` dailies, you can find its source [here](https://github.com/reonZ/pf2e-dailies/blob/master/src/data/scrolls.ts#L8)
