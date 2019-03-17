# Page content

1. [Workflow of menus](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#workflow-of-menus)
   * [Start game & attract player mode](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#start-game--attract-player-mode)
   * [Character and enemy selection](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#character-and-enemy-selection)
   * [End of round](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#end-of-round)
   * [Losing a battle](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#losing-a-battle)
   * [In game screens from boss](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#in-game-screens-from-boss)
   * [Ending](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#ending)
2. [HUD Analysis](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#hud-analysis)
3. [Spritesheet of all the UI elements](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#spritesheet-of-all-the-ui-elements)
4. [References](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/UI#references)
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

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/attack2.PNG)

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
If the player wins his/her first round it will appear in the screen the puntuation of the round divided into four rows: the first one is the bonus of life (the more life you have when ending the round, the more points you get), the second one is the time (the less the time to win the round, the more points you get), the third one is the hitting percentage (a percentage that will be higher if the player lands more attacks than his opponent) and the final one the total (a sum of the bonus points). The end of the bonus rounds (if the player achieves to finish them) has a puntuation with only three rows: the first one the time, the second one (which doesn't have any text to explain what it is) the score for finishing the bonus round and the last one the total. If the player wins the fight, the bonus scores will show and the a screen with the player's character and a sentence will appear, then the screen will change into the enemy selection. If the player loses a round, it will begin the next round without any scores or sentence said by any character.

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/roundscore.PNG)

_The score of the round after winning it_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/finalpuntuation.PNG)

_The total is a sum of the points_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/bonus.PNG)

_The score of a bonus round_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/commentvictory.PNG)

_The characters says a sentence after winning_

## Losing a battle
If the player loses a battle, the character who won will say a sentence (similar as how the character's player says a sentence after every victory), then the screen will change into the player's character being down his/her knees while the referee is at the background, a message is shown with the combination of a combo and in the upper left section of the screen will be the possibility to save your score with three letters. After that, the three letters will disappear and it will appear a message asking wheter to continue or not and a countdown (starting with the number nine) below. If the player chooses to continue (however, he will be able to do that only three times), the screen will change into the character selection (from where the player will be able to change his/her character if he desires to battle the same enemy); however, if the player doesn't push any button, the screen will become black and a message of "Game Over" will appear while a single leaf from a cherry tree falls, then the screen will be the one with the logo of the game and the possibility to play another time.

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/lose.PNG)

_After losing, the character who defeated the player says a sentence_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/tutorial.PNG)

_A combo appears explained and in the upper left section there is the possibility to save the score with three letters_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/continue.PNG)

_After saving the score, a message appears asking whether to continue_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/gameover.PNG)

_The message "Game Over" and a falling leaf_

## In game screens from boss
While playing the game, there are some times in which a screen will come into view in order to let the player see who is the [boss](https://en.wikipedia.org/wiki/Boss_(video_gaming)). The first time this happens is after the third fight (before the first bonus round), in which a shadow of Amakusa is shown while saying that he has awaken after 100 years of sleep. When finishing the bonus round, Amakusa's sprite is shown with an energy ball (with blue and green colors) while he says a sentence. After the fourth fight, Amakusa appears for the first time in front of the player's character (even though Amakusa's form is more like a green fire) and they talk for a while before Amakusa disappears (after threatening the player's character). Before the second bonus round (after the sixth fight) Amakusa is looking at a castle (which ends up destroyed) while holding the energy ball and insulting the owner of the castle. Following the second bonus round, Amakusa appears in the same position as the first time his sprite was seen (however, the energy ball have red, orange and yellow colors) while saying that his ambition will be realized. After the twelfth fight (and before the third and last bonus round) Amakusa comes into sight while saying that the player's character is gonna die and when the player finishes the last round, Amakusa with the energy ball (the colors being another time green and blue) promises the character's player to kill him/her quickly. Finally, after winning the first round of the final battle (with Amakusa), the sprite begins to be covered in a green layer (while the energy ball becomes reddish) and then some columns of fire appear in the background, cracking the stone ball that was in the background and starting the second round of the boss battle.

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/boss1.PNG)

_Shadow of Amakusa_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/boss2.PNG)

_First appearance of Amakusa_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/boss3.PNG)

_Amakusa talking with the player's character_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/boss4.PNG)

_Amakusa destroying a castle_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/boss5.PNG)

_Amakusa sure of his victory_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/boss6.PNG)

_Amakusa saying the player's character is gonna die_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/boss7.PNG)

_Amakusa ready for the final battle_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/boss8.PNG)

_Amakusa cracking the stone ball in the background_

## Ending
After defeating the boss, a screen of him with the ball of energy (colored green and blue) and a sentence from him below will appear, giving in that time the possibility to save your score with three letters (in the upper left section of the screen). Then, the screen will change the player's character ready to battle while the boss starts fading and disappears (while the energy that was in the center of the broken stone ball in the background also disappears) and afterward, the ending of the player's character is seen. When the ending finishes, a screen with five referees will be shown while appearing the message of "Game clear", the total score, the word continue and the rank (which will be given in kanjis). Then, the character's player will say a sentence (the same screen as if he/she has won a fight except for the background) and a message saying "The end" (both in english and in Japanese) will appear. The screen will become enitrely black (except the referee in the middle who will continue to be seen) and the message "Congraturation!!" will come into view (while some fireworks explode in the background) followed by the credits. Finally, a message saying "Many thanks for your playing" will become visible and the screen with the words "Game Over" (the same as when you lose) will appear, by then changing another time to the screen with the logo of Samurai Shodown (where the player will be able to play another time if he/she desires).

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/finalword.PNG)

_The last words of the boss_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/defeated.PNG)

_The boss and the energy in the background disappear_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/ending.PNG)

_Then, the ending of the player's character is shown_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/gameclear.PNG)

_The score and the rank (plus the message "Game clear")_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/victoryword.PNG)

_The last words of the player's character_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/end.PNG)

_The End_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/congrats.PNG)

_"Congraturation" appears_

[![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/credits.PNG)](https://www.youtube.com/watch?v=mHeTnz58Nao)

_The credits, click the image to see a video of the ending full ending with the character Haohmaru_

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/Workflow%20of%20menus/thanks.PNG)

_A message thanking the player_

***
# HUD Analysis
[HUD or Head-Up Display](https://en.wikipedia.org/wiki/Head-up_display_(video_gaming)) is the method in which information is given to the player while he/she is playing. In Samurai Shodown, we encounter some features that helps the player to understand what is happening. In the upper left section of the screen there is the score of the Player 1 (the total amount of points that has gained during the diferent rounds) and below the score we found the life of the player's character (will go down every time the character receives damage and when it completely disappears the player will lose the round, if the player loses a lot of life, the bar will blink). Below the bar, the name of the character who the player chose appears and below there is the number of rounds won by the player (for each round, a red icon with a yellow "v" appears, with a maximum of two). On the right side we found the same for the second player (if there is one playing) or for the rival (in which case, the score will change into a message saying "push start"). Between the two bars of lifes, there are the letter [KO](https://en.wikipedia.org/wiki/Knockout) (symbolizing that if one of the bars arrives there, the chracter will be knocked out). In the lower section of the screen we found the POW bars or rage gauge (in the left side the first player's rage gauge and in the right the second player's or enemy's rage gauge): if you take damage your rage gauge will increase with the letters POW, and if it fills, the attacks will deal more damage but you will receive more damage too; however, it will empty in a few seconds. Finally, below the rage gauge, the credits are shown (in the left are the credits of the first player and in the right the credits of the second player): the credits are the number of lives the player has before losing and having to start over again, both players start with 4 credits and every time a new game is started (or a continue is used), one credit will be substracted from the total of the player.

![](https://raw.githubusercontent.com/deiridh-studios/Samurai-Shodown--Project-1/master/Wiki%20files/UI/HUD%20Analysis/HUD.PNG)

_The different features of the HUD of Samurai Shodown_

***
# Spritesheet of all the UI elements
* [UI and tutorial sprites](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/tree/master/Art/UI%20SpriteSheet/Sprites%20UI%20and%20tutorial)
* [Main title Samurai Shodown sprites](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/tree/master/Art/Intros/Spritesheet%20SamuraiShodown%20title)
* [Intro Neo Geo SNK sprites](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/tree/master/Art/Intros/Intro%20Neo%20Geo%20Sprite%20Sheet)
* [Additional Sprites from different endings](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/tree/master/Art/Additional%20sprites%20(Endings))
***
# References
* [References of the text and links](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/References#ui)
* [Links of the images used](https://github.com/deiridh-studios/Samurai-Shodown--Project-1/wiki/References#images-3)