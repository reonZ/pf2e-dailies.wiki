# Arcane Evolution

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
        uuid: 'Compendium.pf2e.feats-srd.qxh4evekG28Gt1vj',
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
