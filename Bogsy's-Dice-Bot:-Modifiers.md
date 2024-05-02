## Modifiers (`/modifier`, `/roll`)
`str = -2` creates a new modifier [alias](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#user-alias) called `str`. This [alias](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#user-alias) belongs to the user who created it.

Use it in a [roll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#roll), like this: `d20+str+3`.

***

## Managing Modifiers (`/list`, `/group`, `/delete`)
Use `list` to list modifiers in the current [group](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Groups) and [server](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Server).

Use `list ___` to search the list for something.

Use `group ___` to switch to a new [group](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Groups).

Delete a modifier by assigning nothing like this: `str =`

Change a modifier by reassigning like this: `str = +3`

Add a more descriptive name in quotes like this: `str = +5 "Strength"`

***

## Auto-Update Modifiers (`/roll`)
You can also use modifiers like a simple calculator memory.

- For example `hp += 2d4+2` will roll `2d4+2` and add the result to the modifier named `hp`.

You can use `+=` to add and `-=` to subtract from a modifier.

***

## Unusual Modifier Use (`/roll`)
You can use `{}` to embed modifiers anywhere in a [roll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#roll).

- For example if `mod1` is `5` and `mod2` is `6`, `{mod1}d{mod2}` will roll `5d6`.

You can include `{}` in [quickrolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls) and [shortcuts](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Shortcuts).

***

## Next Topic
[Quickrolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls)

## All Topics 
[basics](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Basics), [terminology](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology), [tags](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tags), [modifiers](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Modifiers), [quickrolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls), [success](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Success), [multirolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Multirolls), [shortcuts](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Shortcuts), [tables](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tables), [embeddings](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Embeddings), [groups](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Groups), [buttons](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Buttons), [favorites](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Favorites), [weird](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Weird), [5e](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-5e), [fate](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Fate), [pbta](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-PBTA), [ars magica](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Ars-Magica), [blades in the dark](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Blades-In-The-Dark), [hack](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Hack), [bling](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Bling), [server](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Server), [other](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Other), [slash](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Slash), [contact](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Contact)