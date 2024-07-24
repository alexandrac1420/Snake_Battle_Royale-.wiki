# Snake Battle Royale Wiki

---
## Author 

Alexandra Cortés Tovar 


## Summary

Snake Battle Royale is an innovative real-time multiplayer version of the classic Snake game. In this game, multiple players compete on the same board simultaneously, controlling snakes that can obtain special powers to gain advantages over their opponents. The objective is to survive as long as possible using strategies and skills to defeat other snakes.

---

## Description

### Background

The game Snake is one of the most famous and simple games, known for its addictive gameplay and basic mechanics. Traditionally, however, it is a single-player game. Turning Snake into a real-time multiplayer game introduces new challenges and opportunities for collaboration and competition.

![image](https://github.com/alexandrac1420/Snake_Battle_Royale-/assets/138069735/d2b20dc2-abf8-49ac-a499-165e53e39b21)

The primary goal of the Snake game is to control a snake that moves within a bounded area, making it grow as much as possible. The player must avoid the snake colliding with the walls of the play area or its own body to keep it moving and continue accumulating points.

### Problem to Solve

Many traditional Snake games do not allow player interaction. This multiplayer version not only allows multiple players to compete in real-time but also introduces powers and abilities that make the game more dynamic and strategic.

### Objectives

- Create a real-time multiplayer gaming platform based on the classic Snake.
- Implement special powers that the snakes can acquire and use.
- Allow the participation of multiple simultaneous users.

---

## User Stories
![image](https://github.com/alexandrac1420/Snake_Battle_Royale-/assets/138069735/a27b70c3-145f-4a03-bc85-add7e833be11)

### User Registration

1. **Register with Username and Password**
    - **As** a new user,
    - **I want** to enter my username,
    - **So that** I can register on the platform.
    
    ---
    
    - **As** a new user,
    - **I want** to enter a password,
    - **So that** I can protect my account.
    
    ---
    
    - **As** a new user,
    - **I want** to submit the registration form,
    - **So that** I can complete the registration process.
   

### Login

1. **Login with Username and Password**
    - **As** a player,
    - **I want** to enter my username,
    - **So that** I can log into the platform.
    
    ---
    
    - **As** a player,
    - **I want** to enter my password,
    - **So that** I can access my account securely.
    
    ---
    
    - **As** a player,
    - **I want** to submit the login form,
    - **So that** I can authenticate on the platform.
    
    ---
    
    - **As** the system,
    - **I want** to validate the username and password,
    - **So that** I can ensure the credentials are correct.
    
    ---
    
    - **As** the system,
    - **I want** redirect to the main menu upon successful login,
    - **So that** I can confirm that the user has logged in correctly.
    
    ---
    
    - **As** the system,
    - **I want** to display appropriate error messages for invalid credentials,
    - **So that** I can inform the user that the credentials are incorrect.

### Create a Multiplayer Game

1. **Access Create Game Option**
    - **As** a player,
    - **I want** to navigate to the option to create a new multiplayer game from the main menu,
    - **So that** I can start a new game session with other players.

    ---

2. **Configure Game Parameters**
    - **As** a player,
    - **I want** to enter the game name,
    - **So that** I can identify my game session.
    
    ---
    
    - **As** a player,
    - **I want** to select the maximum number of players,
    - **So that** I can define how many players can join the game.
    
    

3. **Create and Enter Game Lobby**
    - **As** a player,
    - **I want** the system to redirect me to the game lobby after creating a game,
    - **So that** I can wait for other players to join.
    
    ---
    
    - **As** a player,
    - **I want** the game lobby to display the game details and a list of players,
    - **So that** I can see who has joined the game.
    
    ---
    
    - **As** a player 
    - **I want** to change my state to ready
    - **So that** I can begin the game when we are ready.

### Join Existing Multiplayer Games

1. **Search for Available Games**
    - **As** a player,
    - **I want** to navigate to the option to search for available multiplayer games from the main menu,
    - **So that** I can find games to join.

    ---

2. **Display List of Available Games**
    - **As** the system,
    - **I want** to display a list of available games with relevant information 
    - **So that** players can choose which game to join.

    ---

3. **Select and Join a Game**
    - **As** a player,
    - **I want** to select a game from the list,
    - **So that** I can join an existing game.
    
    ---
    
    - **As** the system,
    - **I want** to redirect the player to the game lobby after joining a game,
    - **So that** they can see the game details and player list.
    
    ---
    
    - **As** a player,
    - **I want** the game lobby to display the game details, a list of players, and their preparation status,
    - **So that** I can know who is ready to play.
    
    ---
    
    - **As** the system,
    - **I want** the game to start automatically when the minimum number of players change their state to ready to play
    - **So that** the game begins at the appropriate time.

### Special Powers

1. **Powers Appear on Board**
    - **As** a player,
    - **I want** special powers to appear randomly on the board during gameplay,
    - **So that** I have the opportunity to collect them.

    ---

2. **Collect Powers**
    - **As** a player,
    - **I want** to collect powers by moving my snake over them,
    - **So that** I can gain the advantages they offer.

    ---

3. **Apply Power Effects**
    - **As** a player,
    - **I want** each collected power to have a unique and temporary effect (e.g., increased speed, temporary invulnerability),
    - **So that** I can gain an advantage over other players.
    
    ---
    
    - **As** the system,
    - **I want** to display a visual indicator when a power is active,
    - **So that** the player knows they have an active power.
    
    ---
    
    - **As** the system,
    - **I want** the power effect to disappear after a specified duration,
    - **So that** the game remains balanced.