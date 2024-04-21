The module exposes some functions that can be useful to third parties.

```js
// retrieves the api object containing the different functions
game.modules.get("pf2e-dailies")?.api
```

```js
/*
 * returns true if the character can currently cast a spell of that rank
 * note that cantrips have heightened ranks and should be filtered before calling this function
 */
canCastRank(actor: CharacterPF2e, rank: ZeroToTen): boolean
```
```js
/*
 * will set the charges value of the character's staff if any
 * if no value is provided, it will reset the charges to their max value
 */
setStaffChargesValue(actor: CharacterPF2e, value?: number): void
```
```js
/*
 * Open the daily preparation window for the character if it can prep
 */
openDailiesInterface: (actor: CharacterPF2e) => Promise<void>;
```