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

