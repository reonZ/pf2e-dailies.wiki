# Custom Dailies

## Arcane Evolution

```javascript
/** @typedef {['entry' | 'spell', {}, '']} ArcaneEvolutionGenerics */

/** 
 * @typedef {Object} SpellcastingEntry
 * @property {boolean} isSpontaneous
 * @property {string} id
 * @property {string} name
 */

/** @returns {SpellcastingEntry[]} */
function getEntries(actor) {
    return actor.spellcasting.filter(entry => entry.isSpontaneous)
}

/** @type {Daily<ArcaneEvolutionGenerics>} */
const daily = {
    key: 'arcane-evolution',
    label: 'Arcane Evolution',
    item: {
        uuid: 'Compendium.pf2e.feats-srd.Item.qxh4evekG28Gt1vj',
        condition: ({actor}) => getEntries(actor).length >= 1
    },
    rows: [
        {
            type: 'select',
            slug: 'entry',
            label: 'Spellcasting Entry',
            options: ({ actor }) => getEntries(actor).map(entry => ({ label: entry.name, value: entry.id })),
            condition: ({ actor }) => getEntries(actor).length > 1
        },
        {
            type: 'drop',
            slug: 'spell',
            label: 'Selected Spell',
            filter: {
                type: 'spell',
                search: {
                    category: ['spell'],
                    traditions: ['arcane'],
                    level: 'half'
                }
            }
        }
    ],
    process: async ({ addItem, utils, fields, messages, actor }) => {
        const uuid = fields.spell.uuid
        const source = await utils.createSpellSource(uuid)
        const entryId = fields.entry?.value ?? getEntries(actor)[0].id
        source.system.location.value = entryId
        addItem(source)
        messages.addGroup('arcane-evolution', undefined, 'Made the Arcane Evolution selection')
        messages.add('arcane-evolution', { uuid, label: source.name })
    }
};

return daily;
```


## Apothecary's Garden

The gift: https://raw.githubusercontent.com/reonZ/pf2e-dailies/master/homebrew/fvtt-Item-apothecary's-garden.json

The medicinal herbs: https://raw.githubusercontent.com/reonZ/pf2e-dailies/master/homebrew/fvtt-Item-medicinal-herbs.json

```javascript
// replace those with the UUIDs of your world's version of the items
const GIFT_SOURCE_UUID = 'Item.xts4Z1GcLDPW3jNZ' 
const HERBS_SOURCE_UUID = 'Item.UYtv2RMpDiifroFD'

/** @type {Daily} */
const daily = {
    "key": "apothecarys-garden",
    "label": "Apothecary's Garden",
    "item": {
        "uuid": GIFT_SOURCE_UUID
    },
    "rows": [
        {
            type: 'select',
            slug: 'fake',
            options: ({ actor }) => {
                const nb = getNb(actor)
                const nbStr = nb === 2 ? 'Two' : nb === 3 ? 'Three' : 'Four'
                return [{
                    value: 'fake',
                    label: `${nbStr} medicinal herbs`
                }]
            }
        }
    ],
    "process": async ({actor, addItem, messages}) => {
        const nb = getNb(actor)
        const nbDice = Math.max(Math.floor(actor.level / 2), 1)
        const formula = `${nbDice}d8`
        const source = (await fromUuid(HERBS_SOURCE_UUID))?.toObject()
        if (!source) return
        source.name += ` (${formula})`
        source.system.consume.value = formula
        source.system.quantity = nb
        source.system.temporary = true
        addItem(source)
        messages.addGroup('apothecarys-garden', null, 'Did some gardening')
        messages.add('apothecarys-garden', {uuid: HERBS_SOURCE_UUID, selected: `x ${nb}`})
    }
};

/**
* @param {CharacterPF2e} actor
*/
function getNb(actor) {
    const level = actor.level
    return level < 9 ? 2 : level < 17 ? 3 : 4
}

return daily;
```