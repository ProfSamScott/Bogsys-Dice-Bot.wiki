## Multirolls (`/roll`)

A multiroll is a single [command](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#command) that causes multiple [rolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#roll).

### Repetition
You can repeat a [roll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#roll) multiple times by preceding it with `#x` like this:

> `3x d20-2`

> `10x 2d6 "great sword"`.

### Commas
You can use a comma-separated list of [rolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#roll) like this: 

> `attack, damage`

> `d20+str.adv, 2d6+5, d8-2`.

### Histograms
You can get a [histogram](https://en.wikipedia.org/wiki/Histogram) of your rolls by preceding it with `#h` like this: 

> `10h 2d6`

### Logic
You can add logic to a multiroll using `>=` or `<=`

> For example: in `attack >= 15, damage, save`, the `damage` and `save` [rolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#roll) will only happen if the `<=` or `>=` condition is met.

### Embedded Multirolls
You can use multiple [embeddings](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Embeddings) in one string. This has the same effect as a comma-separated multiroll.

> For example: ``The orc hits `attack >= 15` for `d12+2` damage.`` is equivalent to the multiroll `attack >= 15, d12+2`.

***

## Next Topic
[Shortcuts](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Shortcuts)

## All Topics 
[basics](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Basics), [terminology](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology), [tags](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tags), [modifiers](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Modifiers), [quickrolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls), [success](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Success), [multirolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Multirolls), [shortcuts](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Shortcuts), [tables](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tables), [embeddings](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Embeddings), [groups](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Groups), [buttons](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Buttons), [favorites](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Favorites), [weird](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Weird), [5e](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-5e), [fate](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Fate), [pbta](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-PBTA), [ars magica](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Ars-Magica), [blades in the dark](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Blades-In-The-Dark), [hack](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Hack), [bling](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Bling), [server](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Server), [other](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Other), [slash](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Slash), [contact](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Contact)