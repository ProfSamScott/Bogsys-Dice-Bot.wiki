## Dice Tags (`/roll`)
Dice tags attach to a single [dice set](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#dice-set) using a `:` character.

Dice tags can be included in [quickrolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls).

### Here are some examples
- `8d6:dl2 + 5`
- `3d8:rr4:ex - 2d6:/2 + 6`

### The List of Dice Tags
- `:dl#` and `:dh#` drop the lowest or highest `#` dice in the [dice set](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#dice-set).
- `:kl#` and `:kh#` keep the lowest or highest `#` dice in the [dice set](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#dice-set) and drop the rest
(You can't combine drop and keep tags in the same [dice set](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#dice-set)).
- `:rr#` rerolls any die of `#` or less.
- `:rr#r` keeps rerolling any die of `#` or less.
- `:min#` changes any roll less than `#` to `#`.
- `:max#` changes any roll greater than `#` to `#`.
- `:c#` marks any roll of `#` or higher as [critical](https://en.wikipedia.org/wiki/Critical_hit) 🎈.
- `:cl#` marks any roll of `#` or lower as [critical](https://en.wikipedia.org/wiki/Critical_hit) 🎈.
- `:cf#` marks any roll of `#` or lower as a [critical fail](https://en.wikipedia.org/wiki/Critical_hit) 💥.
- `:cfh#` marks any roll of `#` or higher as a [critical fail](https://en.wikipedia.org/wiki/Critical_hit) 💥.
- `:nc` and `:ncf` turn off the default [critical and critical fail](https://en.wikipedia.org/wiki/Critical_hit) emojis for d20s.
- `:ex` makes the dice set explode (reroll on max roll).
- `:ex#` explodes (rerolls) the entire [dice set](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#dice-set) if the total is `#` or higher.
- `:exi` and `:ex#i` make individual dice within the [dice set](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#dice-set) explode.
- `:pe` and `:pe#` are for 'penetrating' dice that explode individually but with a -1 on every die.
- `:x#` multiplies the total by `#` for this [dice set](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#dice-set).
- `:/#` divides the total by `#`, rounding down (use `:/#u` to round up or `:/#r` to round normally).
- `:ct#` counts the dice that rolled `#` or more (instead of adding).
- `:big` and `:small` report the biggest or smallest (instead of adding).
- `:mode` reports the most frequently rolled number (instead of adding). Ties go to the highest number.

***

## Roll Tags (`/roll`)
Roll tags attach to the end of a roll using a `.` character.

Roll tags modify an entire [roll](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology#roll). They cannot be included in [quickrolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls).

### Here are some examples: 
- `d8+4+3d6.x2.to @MyDM`
- `d20+3.adv.hd`
- `sneak attack.x2.brief`

### The List of Roll Tags
- Add `.adv` or `.dis` to roll with advantage or disadvantage.
- Add `.x#` to multiply the total by `#`.
- Add `.x#d` to roll the dice `#` times.
- Add `./#` to divide the total by `#`, rounding down (use `./#u` to round up or `./#r` to round normally).
- Add `.hd` or `.secret` to hide the roll (you'll get it as a DM).
- Add `.brief` if you just want to see the final result.
- Add `.to @someone` or `.to #channel` to send your roll somewhere else.

***

## Next Topic
[Modifiers](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Modifiers)

## All Topics 
[basics](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Basics), [terminology](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Terminology), [tags](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tags), [modifiers](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Modifiers), [quickrolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Quickrolls), [success](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Success), [multirolls](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Multirolls), [shortcuts](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Shortcuts), [tables](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Tables), [embeddings](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Embeddings), [groups](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Groups), [buttons](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Buttons), [favorites](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Favorites), [weird](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Weird), [5e](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-5e), [fate](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Fate), [pbta](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-PBTA), [ars magica](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Ars-Magica), [blades in the dark](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Blades-In-The-Dark), [hack](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Hack), [bling](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Bling), [server](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Server), [other](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Other), [slash](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Slash), [contact](https://github.com/ProfSamScott/bogsy-s-dice-bot/wiki/Bogsy's-Dice-Bot:-Contact)