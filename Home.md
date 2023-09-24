# Custom Dailies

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


## Root Magic 
### DEPRECATED - as of version 2.11.0, the feat is now supported directly in the module
```js
/** @typedef {['target', {}, '']} RootMagicGenerics */

const effectUUID = 'Compendium.pf2e.feat-effects.Item.jO7wMhnjT7yoAtQg'

/** @type {Daily<RootMagicGenerics>} */
const daily = {
    key: 'root-magic',
    label: 'Root Magic',
    item: {
        uuid: 'Compendium.pf2e.feats-srd.Item.22P7IFyhrF7Fbw8B',
    },
    rows: [
        {
            type: 'select',
            slug: 'target',
            options: ({ actor }) => {
                const actors = game.actors.filter(a => a !== actor && a.hasPlayerOwner && a.isOfType('creature'))
                return actors.map(a => ({ value: a.id, label: a.name }))
            },
        },
    ],
    process: ({ fields, messages }) => {
        const actorId = fields.target.value
        const actor = game.actors.get(actorId)
        if (!actor) return
        messages.addGroup('root-magic', undefined, 'Has prepared a small pouch with bits of herbs and gives it to an ally')
        messages.add('root-magic', { uuid: effectUUID, selected: actor.name })
    },
}

return daily
```