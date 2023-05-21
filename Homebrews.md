# Arcane Evolution

```javascript
/** @typedef {['entry' | 'spell', {}, '']} ArcaneEvolutionGenerics */

/** 
 * @typedef {Object} SpellcastingEntry
 * @property {boolean} isSpontaneous
 * @property {string} id
 * @property {string} name
 */

/** @type {Daily<ArcaneEvolutionGenerics>} */
const daily = {
    "key": "arcane-evolution",
    "label": "Arcane Evolution",
    "item": {
        "uuid": "Compendium.pf2e.feats-srd.qxh4evekG28Gt1vj"
    },
    "rows": [
        {
            type: 'select',
            slug: 'entry',
            label: 'Spellcasting Entry',
            options: ({ actor }) => {
                /** @type {SpellcastingEntry[]} */
                const entries = actor.spellcasting
                return entries
                    .filter(entry => entry.isSpontaneous)
                    .map(entry => ({ label: entry.name, value: entry.id }))
            },
            condition: ({ actor }) =>
                actor.spellcasting.filter(entry => entry.isSpontaneous).length > 1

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
    "process": async ({ addItem, utils, fields, messages }) => {
        const uuid = fields.spell.uuid
        const source = await utils.createSpellSource(uuid)
        source.system.location.value = fields.entry.value
        addItem(source)
        messages.addGroup('arcane-evolution', undefined, 'Made the Arcane Evolution selection')
        messages.add('arcane-evolution', { uuid, label: source.name })
    }
};

return daily;
```
