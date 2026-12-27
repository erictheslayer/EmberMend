# EmberMend
Ember Mend

A healing addon for Emberveil (1.12.1 client), with character stats built in.

Healing frames: a box for everyone in your party or raid. You choose what each click does.
Debuffs: see who has one, what type it is, and who should cure it.
Enemy casts: a warning when an enemy is casting at someone in your group.
Your stats: healing power, spell damage, melee, ranged, defence and resistances.
Works together: when others in your group have Ember Mend too, it picks the closest healer who can cure.

It never casts anything without a click.

Install
Download the newest EmberMend zip from Releases.
Close the game completely.
Unzip it into Interface\AddOns, so you get AddOns\EmberMend\EmberMend.toc.
Start the game and tick Ember Mend under AddOns on the character screen.

Updating? Delete the old EmberMend folder first, and restart the game fully. A reload isn't enough. Your settings are kept.

Quick start
Type /mend test to see a pretend group for 30 seconds.
Drag the healing frames where you want them, using the small bar on top.
Right-click the flame on your minimap to choose your spells.
Join a group and start healing.
Healing clicks

To begin with, left-click targets a player and right-click cures a debuff.

Right-click the minimap button, or type /mend heal, to change this. You can set left and right click, each also with Shift, Ctrl or Alt. Left-click a line for the next spell in the list, right-click for the one before.

For a spell or rank that isn't in the list:

/mend bind shift-left Flash Heal(Rank 2)
What the frames show
You see	It means
Coloured edge	The player has a debuff: blue is magic, purple is curse, brown is disease, green is poison, grey can't be cured
Flashing edge	It's your turn to cure
Number like -850	Health missing
Slightly faded box	More than about 28 yards away
Very faded box	Too far away to see
Commands
Command	What it does
/mend	Opens or closes the window
/mend heal	Choose what each click does
/mend bind <click> <spell>	Sets a click to any spell or rank
/mend test	Shows a pretend group for 30 seconds
/mend power	Lists where your healing power and spell damage come from
/mend who	Lists others in your group with Ember Mend
/mend reset	Puts everything back in its starting place
Good to know
It only works fully with the English version of the game, because it reads spell names and item texts.
Spell crit and hit only count what your gear gives.
To see the frames when you're alone, open /mend, press Settings and turn on Healing frames when alone.
If you use a minimap button bag, the flame may be inside it.
