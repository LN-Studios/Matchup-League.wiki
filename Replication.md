Since 1.1.1, [fighters](https://github.com/lognog2/Matchup-League/wiki/Fighter) are split into 2 types: unique and generic. A fighter is generic if there can be multiple copies of it. For example, the main character of a video game would be unique, and the common enemies they face would be generic. If there are not enough fighters to fill every team, new fighters will be replicated from existing generic fighters, with slightly different stats (+/-  2% base, +/- 30 strength/weakness, rounded to ten. Neither will drop below 10 and strength/weakness won’t go above 200). When deciding which fighters to replicate, the program uses a “raffle” system. A fighter’s rarity is essentially how many “tickets” it puts in the raffle for each selection. 

How the raffle selection works: All rarity values are added together, then a random number is picked from 0 to this number. The program goes through the list of generic fighters, adding their rarity to a temporary holding number. This repeats until the holding number is greater than the randomly picked number. Whichever fighter the program lands on, it will replicate. The new fighter’s rarity will be set to -1, but the original fighter’s rarity will not change.

Example: Say we had Fighters A with rarity 10, B with rarity 50, and C with rarity 1. The program picks a random number from 1 to 61, let’s say 30. The program will begin with a holding number starting at 0. On the first iteration, the holding number increases by A’s rarity, which is 10. This is still lower than 30, so the program repeats with B, whose rarity is 50. The holding number increases to 60, which is higher than 30, so B is chosen to be replicated.

### Rarity values
- 0: Unique fighter (will never replicate)
- 1+: Generic fighter (higher number means more common)
- -1: Replicated fighter
