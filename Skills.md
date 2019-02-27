Skills are separated into Active and Knowledge skills, with Active skills having multiple sub-categories like Combat, Social, etc.

### Skill Total Calculation
The sheet calculates skill totals slightly differently than the rulebooks or the [Character Creator](https://www.cd-net.net/ep-character-creator/Creator/version4/index.php), for example, do. However, you can achieve the same results on the sheet as with the rulebook approach, you just have to enter values slightly differently.

#### Rulebooks
In the rulebooks you start all skills at their associated aptitude without morph boni, unless the skill is no-defaulting in which case you start at 0 (or you just can't use it, depending on your interpretation...same same).
You then buy additional skill points from that aptitude starting point, eventually paying double from 60 and up. As soon as you purchase anything in a no-defaulting skill you actually start at the aptitude as well.
Once you acquire a morph, the morph's skill and and aptitude boni are added to all the skills. They should never be counted while purchasing, though.

#### Sheet
The sheet separates the skill total into the following subcomponents:

- `aptTotal` is the sum of base aptitude and morph bonus, or max apt, whichever is lower, potentially plus temporary apt modifiers. With no morph active it's just base aptitude or 20, whichever is lower.
- `ranks` are additional skill points you have purchased for your character
- `morphBonus` are direct skill boni from your active morph (such as `+10 Flight skill` from the Blackbird)

If the skill is no-defaulting then `skillTotal = if (ranks == 0) { 0 } else { aptTotal + ranks + morphBonus }`.
If the skill can be defaulted on, then `skillTotal = aptTotal + ranks + morphBonus`.

#### Implications
When entering a character you have created yourself, simply only enter purchased skill points into the rank field, and everything else will be calculated for you.
When entering an NPC from the book, for example, where you don't know how many skill points were purchased, you have to subtract the associated aptitude value from the skill total -- and potentially morph boni if they are not kept separate -- and then only enter that difference into the rank field on the sheet.

### Commands
The Commands box has a bunch of features to make your life easier when creating characters.

#### Skill Generation
It is recommended that you use the `Generate Default Skills` button instead of entering skills manually, since that will both work better with other sheet features (e.g., sorting) and save you a lot of time.

This will generate the full set of available EP skills with `???` as a placeholder for where skill field decisions must be taken.

**Note** that the `Generate Default Skills` skills button can be pressed again once it is finished executing, to generate more instances of all the skills with the `???` placeholder.

#### Sorting
You can choose to organise your skills by Name only (ascending), Aptitude and then Name (ascending), or Category and then Name (ascending) by making the appropriate selection in the Sort By dropdown. The Sort Now button will initiate sorting.

**Note**, though, that due the way Roll20 handles order for repeating sections, you will only see the effect of sorting after closing and reopening the sheet.

#### When Importing an Existing Character
The following workflow is my personal recommendation for importing Characters prepared externally (e.g., Example NPCs from the books or using the [Character Creator](https://www.cd-net.net/ep-character-creator/Creator/version4/index.php)):

1. Check what your largest number of repeated field skills is. For example, if you have Academics (Biology), Academics (Chemistry), Art (Dancing), and Profession (Drug Dealer), then that number would be 2 for the two Academics skills.
2. Push the `Generate Default Skills` as many times as the number determined in step 1, letting it finish each time before pushing again.
3. Select your preferred sorting order
4. Push the Sort Now button
5. Close the sheet and immediately reopen it again.
6. Fill in all your ranks, fields, and specialisations.
7. (Optional) Clean up skills you don't need or can't use, such as Field Skills that still have the `???` placeholder (unless you don't have any version of that field skill, then maybe you want to keep one instance), no-defaulting skills you have no ranks in (particularly Psi category skills if you are not an async), Exotic Weapon Skills, Networking skills your game isn't using (e.g., Gatecrashing), etc.

If you accidentally delete a skill you actually did need, you can always generate it again with the `Generate Default Skills` button. It won't override existing skills.

#### Importing Individual Skills
If you are using the companion script in at least [version 0.9.0](https://github.com/Bathtor/EPSheet/releases/tag/script-v0.9.0) together with the [compendium v4.0.0](https://github.com/Bathtor/EPCompendium/releases/tag/v4.0.0) or later, you can also import individual skill entries via search (e.g., `!epcompendium-data --search <the skill you are looking for> --name-only --rank`) or [macro](https://github.com/Bathtor/EPCompendium/releases/download/v4.0.0/ep-compendium-macros-v4.0.0.md). This can be more convenient if you are acquiring a new skill later in a game and you don't want to go through step 7 from above again after generating way more skills that you need.