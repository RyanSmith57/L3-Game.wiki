Welcome to the L3-Game wiki!

what is the game: 
A 2 player fighting game this later became devil may cry themed and you now play as the popular characters dante and vergil.

how do you win/lose: you lose if you get killed by your opponent both player 1 and player 2 can lose or win

what keys are used to play: wasd spacebar and arrow keys 

what vars , constants and functions are needed

*behaviour in the function

EnemyMove

//enemy moves left

// if enemy is out of left border go back to right side

// if touching player then set gamerun to false

drawEnemy

//forEach loop through enemies array and draw using colorRect function

colorRect

// draws rectangle gets x,y,w,h, color

colorText

// draws text gets x,y,w,h, color

keyPressed

// when key pressed player moves

keyReleased

// when key released player stops moves

makeEnemy

// get all enemy variables

// create enemy object that holds variables

// push enemy object into enemies array

Mainloop

// runs 60times per second basic runs game

//if gameRun == true then run all functions inside it

// if gameRun is false then display endgame score and username

PlayerMove

// if keypressed == true (eg left_key)

Then change playerXpos by playerXspeed

// same applies for vertrical movement by playerYpos and player Yspeed changes needed

List Vars / Consts Needed

width height

playerXpos playerYpos playerXspeed playerYspeed PLAYER_SIZE

eXpos eYpos eXspeed eYspeed ENEMY_SIZE enemies

RIGHT_KEY LEFT_KEY DOWN_KEY UP_KEY rightKeyPreased leftKeyPreased downKeyPreased upKeyPreased

starting playing score gameRun

enemies array (enemies hold multiple objects for array)

Evaluation:

Describe 2 relevant implications

Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity.

aesthetics = ensuring that the gameplay is visually appealing.

explaining 2 relevant implications

Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.

aesthetics = this is to ensure that the game can be easily understood by the player because of its appealing looks.

Addressing 2 relevant implications

Functionality = I provided written instructions so users know the keys and the goal of the game. I also tested every stage of the game to ensure all bugs were fixed by the time the game was completed.

discussing how the information from planning, testing and trialling of components assisted in the development of a high-quality outcome.

When building the program the initial planning helped set the larger targets / needs of the program. When using the projects area of GitHub where I created the tickets for the smaller parts steps of the program it was very helpful for the efficiency that the game was made. I was constantly evaluating what are the next small steps that help me stay on track and productive as it stopped me trying to take on a big problem all at once but do smaller steps and this helped me pick up problems and solve them while they were easier to manage.

FEEDBACK: tester said end screens were lackluster so I changed them to be more vibrant and visually appealing

Error Testing: image I used the JavaScript validator provided and my code was shown to have one error.
