# Page content

1. [Workflow of menus](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#workflow-of-menus)
   * [Start game & attract player mode](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#start-game--attract-player-mode)
   * [Character and enemy selection](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#character-and-enemy-selection)
   * [End of round](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#end-of-round)
   * [Losing a battle](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#losing-a-battle)
   * Ending
2. HUD Analysis
3. Spritesheet of all the UI elements
***

# Workflow of menus
## Start game & attract player mode
When starting the game Samurai Shodown, a black screen with the logo Neo Geo and SNK appears. The next screen (starting with the [attract player mode](https://tvtropes.org/pmwiki/pmwiki.php/Main/AttractMode)) is a black one with the logo of SNK while some leaves of cherry trees fall, the logo then disappears (the leaves are still falling) and a text starts scrolling up and while a man (the character Haohmaru) sitting under a tree between two lanterns starts appearing. Next, there's a close-up of the man's eyes while appears a final sentence under it. After that, the man gets up and grabs his sword, the screen goes black and a two cuts are seen, and when the screen returns to have color, the character is with grabbing his sword with his right hand elevated and the superior part of the tree and the two lanterns start falling (showing a diagonal cut in all three objects). Finally, the screen changes with one that has two [Japanese symbols](https://en.wikipedia.org/wiki/Kanji) and the letters of Samurai Shodown start appearing, then a sword that crosses the word "Samurai", the SNK logo and a message that incites the player to push the button.
If the player doesn't push any button, the screen will change into a demo of a fight between Haohmaru and [Ukyo](https://snk.fandom.com/es/wiki/Ukyo_Tachibana) in which the outcome of the fight is never seen (the fight stops before finishing) but the level of life of both characters before the fight stops is random. Then the sceen changes into a leaderboard of the top 5 scores (the title is "Samurai Top 5") while cherry trees' leaves start falling. After that, the screen changes into the black screen with the logo of SNK and the leaves falling and the attract player mode is repeated again.

`The text in the intro is the following (the sentence after the colon is the one that appears with the close-up of the eyes): A samurai fears not death. Struggles to triumph over evil. And lives for one purpose: To destroy all enemies.`

[![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/screen1.PNG)](https://www.youtube.com/watch?v=E1LKtdwk7DU&list=PLTEEa2-9mZ7ZQCS1zQVlScdKfNfGQfUlc&index=6)

_Click the image to see the full video of the intro of Samurai Shodown (the part in which the player doesn't push any button)_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/screen2.PNG)

_SNK logo and leaves of cherry trees falling_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/screen3.PNG)

_The text and Haohmaru appears_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/closeup.PNG)

_Haohmaru's eyes and final sentence_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/cut.PNG)

_Cut with black screen_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/endcut.PNG)

_Tree and lanterns cut_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/intro.jpg)

_Main start game screen_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/duel.PNG)

_Haohmaru vs. Ukyo (attract player mode)_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/top5.PNG)

_Top 5 scores_

When the player pushes any button, a screen appears with four options of difficulty (the title is "Level select"): easy, medium, hard and MVS (the arcade difficulty). Then, appears a [tutorial](https://en.wikipedia.org/wiki/Tutorial) that explains the main controls to the player (in a "fight" between Haohmaru and Ukyo in which the four buttons appear below the characters). The light attack with weapon (using the button A) is the first move the tutorial shows, the second one is the medium attack with weapon (which is done by pushing the button B). The next move is a combination of the buttons A & B, the strong attack with weapon, and after that, Ukyo manages to send the sword of Haohmaru away. The tutorial proceeds with the button A (light punch without a weapon), next the button B (medium punch without a weapon) and then the button A & B (strong punch without a weapon). Finally, the tutorial shows how to do the last moves, the kicks: button A to do a light kick, button B to do a medium kick and the buttons A & B to do a strong kick.

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/levelselect.PNG)

_Level select_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack1.PNG)

_Light attack with weapon in the tutorial_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack1.PNG)

_Medium attack with weapon in the tutorial_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack3.PNG)

_Strong attack with weapon in the tutorial_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/tutorialfight.PNG)

_Ukyo trying to send away the sword of Haohmaru in the tutorial_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack4.PNG)

_Light attack without weapon in the tutorial_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack5.PNG)

_Medium attack without weapon in the tutorial_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack6.PNG)

_Strong attack without weapon in the tutorial_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack7.PNG)

_Light kick in the tutorial_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack8.PNG)

_Medium kick in the tutorial_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack9.PNG)

_Strong kick in the tutorial_

## Character and enemy selection
Aftter either the tutorial or pressing continue after a defeat, there will appear a screen with 12 different squares in the upper side, in which every square there is a portrait of a playable character. In the lower side there will appear the sprite, the name and the origin place of the character the player is selecting in the upper side. When the player chooses a character (or after winning a battle, in which all the squares with defeated characters will be colored with red), the CPU (or a 2nd player if there is one) will choose in the same screen a character (if the character chosen is the same as the one that the 1st player has chosen, the colors of the sprite will change) that will appear from the left side and attack the first character, who will block the attack.

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/characterselection.PNG)

_Character selection_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/enemychose.PNG)

_Enemy selection (yellow square)_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/enemysdefeated.PNG)

_Enemies defeated while enemy selection_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/enemyattack.PNG)

_Enemy attacks after being selected_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/samechar.PNG)

_When same character is chosen, the colors of the sprite changes_

Then, there will be a message said by the character controlled by the CPU (see) and the screen will change into a map. The location of the map is the location of the player's character, however it will change location into the rival's location and will appear a scroll with the name of the place (in both Japanese and English) while both characters attack and their names appear below their sprites. The characters will "jump" to the respective stage (the enemie's one) and the battle will begin.

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/maporigin.PNG)

_At first, the map shows the location of the character chosen by the player while enemy's talks_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/enemyorigin.PNG)

_Characters attacking and reveal of their names in enemy's location in map_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/preparefight.PNG)

_Characters "jump" to the enemy's stage_

## End of round
If the player wins his/her first round it will appear in the screen the puntuation of the round divided into four rows: the first one is the bonus of life (the more life you have when ending the round, the more points you get), the second one is the time (the less the time to win the round, the more points you get), the third one is the hitting percentage (a percentage that will be higher if the player lands more attacks) and the final one the total (a sum of the bonus points).
If the player wins the fight, the bonus scores will show and the a screen with the player's character and a sentence will appear, then the screen will change into the enemy selection. If the player loses a round, it will begin the next round without any scores or sentence said by any character.

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/roundscore.PNG)

_The score of the round after winning it_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/finalpuntuation.PNG)

_The total is a sum of the points_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/commentvictory.PNG)

_The characters says a sentence after winning_

## Losing a battle
