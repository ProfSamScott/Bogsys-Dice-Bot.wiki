## Shortcuts 
**WAIT!!! Read up on [quickrolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls) and [modifiers](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Modifiers) first.** Getting to know those two topics will help put the power and limitations of shortcuts in context

*** 

## Shortcut Basics (`/shortcut`, `/roll`)
`attack == d20+str >= 5, 2d6+5` creates a new shortcut [alias](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#alias) called `attack`. This [alias](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#alias) belongs to the user who created it.

The double equal sign `==` makes this a shortcut [command](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#command) instead of a [quickroll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls) or [modifier](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Modifiers).

### The Power of Shortcuts
A shortcut can store any [roll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#roll), including [multirolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Multirolls), rolls with [roll tags](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tags), [success rolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Success), and so on.

### The Limitations of Shortcuts
A shortcut can only be used on its own (for example, you can't say `attack + 3` or `attack.adv`).

### Note on Multiroll Shortcuts
Use the semicolon `;` instead of a comma `,` for creating [multiroll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Multirolls) shortcuts.

- For example, `multi==d6;d8+1;d10` defines `multi` as a shortcut to a [multiroll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Multirolls).
- On the other hand, `multi==d6,d8+1,d10` is a [multiroll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Multirolls)that defines a shortcut and then rolls `d8+1` and `d10`.

***

## Shortcuts with Placeholders (`/shortcut`, `/roll`)
`attack == d20+str >= %, 2d6+5` creates a shortcut with a placeholder `%` to be filled in Later. You can specify what goes in the '%' spot when you use the shortcut.

- For example, `attack %12` will run the `attack` shortcut with '12' filled in for the placeholder.

You can put any number of placeholders in a shortcut. 
- For example, `attack == d20+str+% >= %` contains two placeholders. Use it like this: `attack %d4 %15`

If you don't specify a value for a placeholder when using a shortcut, it will be filled with nothing.
- For example `attack == d20+str %` can be used as `attack`, `attack +5`, `attack -d4`, etc.

***

## Managing Shortcuts (`/list`, `/group`, `/delete`)
Use `list` to list shortcuts in the current [group](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Groups) and [server](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Server).

Use `list ___` to search the list for something.

Use `group ___` to switch to a new [group](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Groups).

Delete a shortcut by assigning nothing like this: `attack==`

Modify a shortcut by reassigning like this: `attack == d20+3.adv`

Note that a shortcut cannot have the same name as a [quickroll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls), [table](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tables), or [modifier](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Modifiers).

***

## Next Topic
[Tables](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tables)

## All Topics 
[basics](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Basics), [terminology](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology), [tags](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tags), [modifiers](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Modifiers), [quickrolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls), [success](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Success), [multirolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Multirolls), [shortcuts](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Shortcuts), [tables](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tables), [embeddings](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Embeddings), [groups](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Groups), [buttons](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Buttons), [favorites](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Favorites), [weird](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Weird), [5e](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-5e), [fate](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Fate), [pbta](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-PBTA), [ars magica](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Ars-Magica), [blades in the dark](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Blades-In-The-Dark), [hack](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Hack), [bling](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Bling), [server](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Server), [other](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Other), [slash](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Slash), [contact](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Contact)