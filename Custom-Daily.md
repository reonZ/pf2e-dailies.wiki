You can create custom dailies for your world the same way the built-in dailies are made, it works the same way a foundry macro would, the code you enter in the text field of the `Register Custom Dailies` menu represents the inside of an asynchronous function that must return a `Daily` object.

# Daily Object format

Some comments on the daily object

```js
return {
    /**
     * REQUIRED
     * The unique key for your custom daily, those are isolated from the 
     * built-in daily keys.
     */
    key: "my-custom-daily",
    /**
     * CONDITIONALLY REQUIRED
     * This will completely remove the daily from the actor if it returns false.
     * NOTE: required if no 'items' are provided.
     */
    condition: (actor) => true,
    /**
     * CONDITIONALLY REQUIRED
     * An array of slug + uuid to identify which embedded items need to be 
     * retrieved from the character, the 'required' flag makes an item mandatory
     * for the functionment of the daily.
     * An 'items' object parameter is forwarded in all the functions of the
     * daily - Record<slug, ItemPF2e | undefined>.
     * NOTE: required if no 'condition' is provided.
     */
    items: [
        {
            slug: "item",
            uuid: "Compendium.xxx.Item.xxx",
            required: true,
        },
    ],
    /**
     * OPTIONAL
     * Can be a string or async function that returns a string because 'item' 
     * has the required flag.
     * NOTE: because the item was 'required', we are sure that it exists on the
     * actor and can access it without doing extra check.
     */
    label: (actor, items) => items.item.name,
    /**
     * OPTIONAL
     * Called in the first stage of the daily and returns an object of arbitrary 
     * data that will be forwarded to the 'rows' and 'process' functions
     * as 'custom' argument.
     * This is useful if want to avoid recomputing the same data twice.
     */
    prepare: (actor, items) => {
        return {
            uselessVariable: "plop"
        }
    },
    /**
     * REQUIRED
     * This is where you define the different row that appears in the interface.
     * It returns an array of 'DailyRow' of the different available types.
     * A 'rows' object parameter is forwarded in the 'process' function, its
     * content depends on the row type.
     * NOTE: 'select' and 'random' rows with an empty 'options' array will be
     * removed.
     * NOTE: if only one row is provided, it will appear at the top of the daily
     * interface with the other single row dailies and its label will be the 
     * daily label instead of the row label.
     */
    rows: (actor, items, custom) => {
        const options = [
            {value: "no", label: ""},
            {value: "yes", label: items.item.name}
        ]

        return [
            {
                type: "select",
                slug: "selection",
                label: custom.uselessVariable,
                options: options,
            }
        ];
    },
    /**
     * REQUIRED
     * This is the part that actually modify the character, helper functions are 
     * provided to both avoid making dozens of updates on the character and
     * to let the module handle redundant and important mechanics of the daily,
     * these paired with the 'utils' functions should cover most of what a 
     * custom daily needs.
     */
    process: ({ actor, rows, messages, addItem }) => {

    },
    /**
     * OPTIONAL
     * Called during 'Rest for the Night' to cleanup things that the module 
     * can't handle itself.
     * This function shouldn't be useful in most cases if you use the provided
     * helpers in the 'process', since the module will automatically revert
     * anything it did when using those.
     * NOTE: to give some perspective, the only built-in daily that needs to use
     * this is the 'familiar' one because it needs to remove the abilities on
     * the familiar actor.
     */
    rest: ({actor, removeItem}) => {

    }
}
```
NOTE: all the functions in the daily can be asynchronous.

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

# Typings

If you want to use typescript to built your custom daily, the types can be found [here](https://github.com/reonZ/pf2e-dailies/blob/master/src/types.ts), paired with the function [createDaily](https://github.com/reonZ/pf2e-dailies/blob/master/src/daily.ts) here to infer everything.
