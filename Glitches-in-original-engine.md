## Incorrect error message on game load
### Location
`G@>C1A1`
### Description
If the error code from the DSR is 5 (past end-of-file) or 7 (file error), message `>04` ("COMMAND SUMMARY" in the top line) is displayed, while message `>72` ("FILE NOT FOUND") was probably intended.
### Screenshot
![glitch1](https://user-images.githubusercontent.com/411296/229276736-9f0abc27-c18f-4da6-9b9e-8ab91de92f79.png)

## Travelling player name input field
### Location
`G@>6228`
### Description
Before displaying the input field for the player name, the code calls the function to place the cursor at the end of the line (`G@>A000`), with the intention that it should end up immediately after the `NAME?` prompt.  However, if the name you enter starts with a space, the code will go back and ask for the name again, _without first clearing any non-space characters you may have entered after the space_.  The cursor will then be placed after your last inputted non-space character, leaving the input field too far to the right.
### Screenshot
![glitch2](https://user-images.githubusercontent.com/411296/229277211-0fa2739c-89dc-48a4-8ae3-2997d6204b3c.png)

## Inappropriate enabling of PROC'D during character creation
### Location
`G@>623F`
### Description
When moving from the player name input field to the player class and color fields, the set of accepted keys is changed from `BACK`+`REDO`+alphanumeric to `PROC'D`+`REDO`+numeric.  The intention was probably just to change from alphanumeric input to numeric, and leave the function keys as they were.  The sudden ability to press `PROC'D` here usually just takes you back a little bit, however if you go all the way to the "point of no return", then press `REDO`, and in the new round of character creation press `PROC'D` after entering the first player's name, you go straight to dungeon digging leaving the party in a partly uninitialized state.
### Screenshot
![glitch3](https://user-images.githubusercontent.com/411296/229277597-21f9f5fa-5be1-4658-9e49-34d3c9738f2d.png)

## Incorrect player graphics when only one class available
### Location
`G@>623C`
### Description
If the database only contains one player class, as is the case in PENNIES, the class selection input is skipped and the class number automatically set to 1.  However, the code that sets the class to 1 only sets 8 bits, ignoring the fact that the number is used as a 16-bit number when fetching the class specific player graphics from the database.  If the numeric input field would have been used it would have cleared the high order byte yielding a 16-bit result.  But since this was skipped the high order byte contains whatever was there before.  In the case of the first character created, this happens to be the selected difficulty, minus 1.  So unless you select difficulty 1 ("EASIEST"), the byte will not be zero and you will get garbage graphics from the incorrect memory location.
### Screenshot
![glitch4](https://user-images.githubusercontent.com/411296/236682528-0c5dc2a2-d96d-44b0-ba39-e9b7e766466d.png)

## Ranged weapon graphic showed for melee weapon
### Location
`G@>AD69`
### Description
A comparison is mistakenly made using `CGE` instead of `CH`.  As the result the top tier melee weapon is rendered as a ranged weapon when it is on the floor.  When asked whom to give the weapon, it temporarily changes to the melee weapon graphic.
### Screenshot
https://github.com/zeldin/tunnels/assets/411296/9d95f808-bcc0-4e8b-abbd-893309feaf00

## Wrong item category for items left in room
### Location
`G@>C50A`
### Description
Up to thee items can be left in each (normal) room.  These are stored in an array of three bytes, each with 2 or 3 bits indicating the category of item (magical item, armour, weapon, floor map, quest object) and 6 or 5 bits indicating the item id within that category.  Because there can be up to 40 different magical items, 2 bits are used for the category code of those, leaving 6 bits for the id.  The other categories use 3-bit category codes and 5 bits for the item id.  Now, when picking up objects from the room, the code is rather particular about wanting to do this in a certain order; first magical items, then armour, then weapons, then floor maps, and finally quest objects.  Since the array of 3 bytes is not sorted in any way, it scans the array looking for an item of the category its currently trying to offer.  The way it matches the category is a bit weird though.  It ANDs the byte from the array with the category code it's looking for, and checks if the result matches the category code.  It presumably does this since ANDing with a fixed constant (`>E0` or `>C0`) will not work due to the differing number of bits in the category codes.  However, this way of matching will incorrectly match items which have _additional_ bits set in their category code.  In particular, when the code is looking for the first magical item (category code 0), it will match _any_ item, since anything AND 0 is 0.

Normally, you will not notice this since it happens to work as long as the items are sorted according to category in the three byte array, which they are initially after stocking the dungeon.  However, when you drop items they are put in the first free element in the array, without considering the need for sorting.  Thus, if you go to an empty room and use the trade function to drop first a dagger, and then an untested magical item, these two items will be stored in reverse order in the array according to category.  If you leave the room and then head back, the code will attempt to first present you with a magical item (because it knows one is present in the room), but mistakenly pick the array element containing the dagger instead.  Due to how the code is written, it will also fail to remove the "weapon" category bits, giving an item id of `>A1` (dagger is `>01`).  After applying ABS to this, you end up with magical item #95 which is way outside the valid range.
### Screenshot
![glitch6](https://github.com/zeldin/tunnels/assets/411296/0f18e67f-5640-4416-b092-e81c66419c55)

## No shield turns into top tier armour in trade
### Location
`G@>7015`
### Description
The trading code for armour and shields is partly shared, with the code for shields ORing 8 to the shield id and then joining the armour branch (armour ids are 1-8 and shield ids are 9-14).  However, it does this without checking if the id is 0.  So if you select shield trading for a character which has no shield, you will get 0 OR 8 = 8, which is the id for the top tier armour.  This would be a cool cheat, except for the fact that the QUEST database contains only 6 armour types, not 8, so you will just get an armour with a blank name and protection 0.
### Screenshot
![glitch7](https://github.com/zeldin/tunnels/assets/411296/c844183b-eba6-439b-8662-1455171a0639)

## Incorrect prompt when buying healing at the general store
### Location
`G@>6D65`
### Description
When buying healing at the general store and being asked for whom it should be bought, there is a prompt at the bottom to press `BACK` when finished (actually it asks you to "ppress" it, because the earlier, slightly longer, prompt is not erased first) even though the `BACK` key does not do anything here.  This is because the "BUY FOR?" prompt always included the "press `BACK`" prompt at the bottom, even though it is inappropriate in this particular case.
### Screenshot
![glitch8](https://github.com/zeldin/tunnels/assets/411296/90c6daf3-7636-47c9-9b2a-42826b46afcf)
