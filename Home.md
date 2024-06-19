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

**AS A** new user,  
**I WANT** to register on the platform,  
**SO THAT** I can access and play Snake Battle Royale.

- **Acceptance Criteria:**
  - The user must be able to register with an email and password.

### Login

**AS A** player,  
**I WANT** to log into the platform,  
**SO THAT** I can access my account and play.

- **Acceptance Criteria:**
  - The user must be able to log in with their email and password.
  - The system must validate the credentials and allow access to the account.

### Create a Multiplayer Game

**AS A** player,  
**I WANT** to create a multiplayer game,  
**SO THAT** I can invite other players and compete in real-time.

- **Acceptance Criteria:**
  - The user must have the option to create a new multiplayer game from the main menu.
  - The user must be able to configure the game parameters (game name, maximum number of players, available powers, game duration).
  - Once the game is created, the user must be redirected to the game lobby where they can wait for other players to join.
  - The user who created the game must have the option to start the game once the minimum number of players is reached.

### Join Existing Multiplayer Games

**AS A** player,  
**I WANT** to join existing multiplayer games,  
**SO THAT** I can compete with other players in real-time.

- **Acceptance Criteria:**
  - The user must have the option to search for available multiplayer games from the main menu.
  - The system must display a list of available games with relevant information (game name, current number of players, game status).
  - The user must be able to select and join a game from the list of available games.
  - Once joined, the user must be redirected to the game lobby where they can see other players and the preparation status.
  - The game must start automatically when the minimum number of players is reached or when the game creator decides to start it.

### Special Powers

**AS A** player,  
**I WANT** to acquire and use special powers during the game,  
**SO THAT** I can gain advantages over other players.

- **Acceptance Criteria:**
  - Powers must appear randomly on the board.
  - Players must be able to collect the powers by moving over them.
  - Each power must have a unique and temporary effect (e.g., increased speed, temporary invulnerability, etc.).

### Leaderboard

**AS A** player,  
**I WANT** to see a leaderboard,  
**SO THAT** I can compare my performance with other players.

- **Acceptance Criteria:**
  - The leaderboard must display players with the highest scores.
  - Scores must update in real-time.

