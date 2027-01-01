Video link: https://youtu.be/GUUNqtdLAlM?is=igPpEual8bETEi9l

Project Summary：
Luo Rong and I made an online game for two people who are far apart. Stones we saw in Bath gave us the idea of stacking stones to make wishes for each other. One player moves a stone up and down, while the other moves it left and right. When both players put their palms together, the stone drops. We used ml5.js to track hand movements and Matter.js to make the stones fall and stack up. Next, I want to add a timer so players can try to beat their best time together.

What I Did

Luo Rong and I made May It Stay, an online game for two people who are far apart. Stones we saw in Bath inspired us to turn stacking stones into a way of making wishes for each other.
One player moves each stone up and down, while the other moves it left and right. When both players put their palms together, the stone drops. We hope the stones stay balanced, the wishes stay alive and the players stay close.
My Role
I designed the layout of every screen in the game. I chose where to put the pictures, text and buttons. I also drew the cover, the Stone Guide book and three of the four scenes.
I used JavaScript to make the buttons work. Players can click the title to enter the game, choose a place on the map and open the Stone Guide to read about each stone. I also added the buttons to turn the pages, go back, start the game and play again. I tested all four scenes and adjusted the ground level in each one so the stones landed where the ground appeared in the drawing.

How We Used AI

We used AI to help us write two parts of the game code. The first part used ml5.js HandPose to track each player’s index finger and check when they put their palms together. The second part used Matter.js to make the stones fall and control how they moved when they hit each other.
I also used ChatGPT to translate some words from Chinese into English. AI showed me how to use cloudflared to create a link so someone in another place could join my game.

How to Run the Game

Player 1: Start the game

1. Install Node.js and VS Code if you don’t already have them.
2. Open the project folder in VS Code. If you see stone.zip but no stone folder, unzip stone.zip first.
3. Open a terminal in VS Code. If you are in the main project folder, type cd stone to enter the stone folder.
4. The first time you run the game, type npm install and wait for it to finish.
5. Type npm start and keep this terminal open.
6. Open http://localhost:3000/game/ in Chrome and allow camera access.

Player 1: Share the game link

1. Install cloudflared if you don’t already have it. It gives you a temporary link to share with Player 2.
2. In VS Code, click Terminal > New Terminal.
3. In the second terminal, type the following command and press Enter.
cloudflared tunnel --url http://localhost:3000
4. Copy the link that ends in .trycloudflare.com. Add /game/ to the end and send the full link to Player 2.
5. Keep both terminals open while you play.

Player 2: Join the game

1. Open the link from Player 1 in Chrome on your computer.
2. Allow camera access.
3. Choose the same place on the map as Player 1. Both players click “Start Together”.

Tools and Dependencies

VS Code: I used it to write and run the code.

Node.js and npm: Node.js runs the game server. npm installs the packages the game needs.

Express: Sends the game pages and files to each player’s browser.

Socket.IO: Keeps the stone in the same position on both players’ screens.

p5.js: Draws the game scenes and stones on the screen.

ml5.js HandPose: Uses the camera to track each player’s hands.

Matter.js: Makes the stones fall, hit each other and stack up.

cloudflared: Creates a temporary link so two people in different places can play together.

Google Chrome and a webcam: Each player uses Chrome to open the game and a webcam to control the stones.

File Index

May_It_Stay.pptx: Our project slides.

stone.zip: The online game for two players. Unzip it to get the stone folder.

stone/server.js: Connects the two players and controls how the stones move.

stone/public/game/: The game pages, buttons and hand controls.

stone/public/assets/: Pictures of the cover, scenes and stones.

game/ and assets/: An early version of the game that uses the keyboard.
