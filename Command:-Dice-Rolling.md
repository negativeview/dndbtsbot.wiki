There are multiple commands for rolling dice. Rolling dice is 90% of what this bot does in practice.

# !2/!2a/!2d

`!2 7 Attack the darkness` - This command rolls a twenty-sided die, adds 7 to the total, and labels the roll as "Attack the darkness."

`!2a 7 Attack the darkness` - This command is very much like the above command, but it rolls two twenty-sided dice and uses the highest of the two results. You may recognize this as the "advantage" mechanic from D&D Fifth Edition.

`!2d 7 Attack the darkness` - This command is very much like the above command, but it rolls two twenty-sided dice and uses the lowest of the two results. You may recognize this as the "disadvantage" mechanic from D&D Fifth Edition.

`!roll 4d6 + 5` - This does what you'd expect. The dice can be any arbitrary size and you can have any number of modifiers. The output shows all dice rolled individually, like so:

4d6 (4, 4, 4, 5) + 5 = `22`

[!r](Command:-!r) - A shorthand for !roll  
[!roll](Command:-!roll) - Rolls dice, handles a lot of different types of rolls  
[!rollstats](Command:-!rollstats) - Rolls four d6s and takes the highest three. Does this six times.  