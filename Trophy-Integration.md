# Trophy Integration with FrostJolt

Trophies are what Game Jolt calls **Achievements**. When a trophy is obtained, the achiever receives Game Jolt EXP. Lucky for you, you can also make trophies! This page will go in-depth on how to set up trophies on Game Jolt and in your game.

## Creating Trophies on Game Jolt
Before we can mess around with trophies, we need to make some on Game Jolt. To do this, go to Your Game >>> Manage Game >>> Game API >>> Trophies, and you will see a screen that looks like this:

![](https://i.imgur.com/7KgsDDJ.png)

Trophies on Game Jolt have 4 different levels:
* Bronze - Gives 5 GJ EXP - Should be the easiest to unlock
* Silver - Gives 10 GJ EXP
* Gold - Gives 15 GJ EXP
* Platinum - Gives 20 GJ EXP - Should be the hardest to unlock

Click on any of the trophy categories and click 'New Trophy', and fill in the fields for every trophy you plan to make. It's a good idea to have 1 trophy for each level (Bronze > Platinum).

Once you have your trophies set up, go back into GameMaker. This is the fun part!

FrostJolt comes with a number of functions to help with integrating trophies:
* gj_trophies_fetch_all - Fetches the information for every single trophy for a specific game.
* gj_trophies_fetch_unachieved - Fetches trophies the user hasn't achieved yet.
* gj_trophies_fetch_achieved - Fetches trophies the user has already achieved.
* gj_trophies_fetch_specific - Fetches a specific trophy from the game's list of trophies.
* gj_trophies_unlock - Unlocks a given trophy.
* gj_trophies_lock - Re-locks an already unlocked trophy. Useful for resetting trophy data if necessary.

## gj_trophies_fetch_all

### Usage:
With this function, you can fetch a user's information for every single trophy for your game.

### Parameters/Arguments:

#### Username:
[Common Arguments >>> Game Jolt Username (username)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-username-username)

#### Game Token:
[Common Arguments >>> Game Jolt Game Token (user_token)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-game-token-user_token)

### Syntax:
gj_trophies_fetch_unachieved([username], [user_token])

## gj_trophies_fetch_unachieved

### Usage:
With this function, you can fetch a user's information for every single trophy that they haven't unlocked yet.

### Parameters/Arguments:

#### Username:
[Common Arguments >>> Game Jolt Username (username)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-username-username)

#### Game Token:
[Common Arguments >>> Game Jolt Game Token (user_token)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-game-token-user_token)

### Syntax:
gj_trophies_fetch_unachieved([username], [user_token])

## gj_trophies_fetch_achieved

### Usage:
With this function, you can fetch a user's information for every single trophy that they've unlocked.

### Parameters/Arguments:

#### Username:
[Common Arguments >>> Game Jolt Username (username)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-username-username)

#### Game Token:
[Common Arguments >>> Game Jolt Game Token (user_token)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-game-token-user_token)

### Syntax:
gj_trophies_fetch_achieved([username], [user_token])

## gj_trophies_fetch_specific

### Usage:
With this function, you can fetch a user's information for a specific trophy.

### Parameters/Arguments:

#### Username:
[Common Arguments >>> Game Jolt Username (username)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-username-username)

#### Game Token:
[Common Arguments >>> Game Jolt Game Token (user_token)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-game-token-user_token)

#### Trophy ID:
This can be obtained in two ways.

1. On your GameJolt Game's Dashboard, under Game API >>> Trophies
2. Returned by any of the other 'fetch' functions

### Syntax:
gj_trophies_fetch_specific([username], [user_token], [trophy_id])

## gj_trophies_unlock

### Usage:
With this function, you can unlock a trophy for a given user.

### Parameters/Arguments:

#### Username:
[Common Arguments >>> Game Jolt Username (username)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-username-username)

#### Game Token:
[Common Arguments >>> Game Jolt Game Token (user_token)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-game-token-user_token)

#### Trophy ID:
This can be obtained in two ways.

1. On your GameJolt Game's Dashboard, under Game API >>> Trophies
2. Returned by any of the other 'fetch' functions

### Syntax:
gj_trophies_unlock([username], [user_token], [trophy_id])

## gj_trophies_lock

### Usage:
With this function, you can lock an already unlocked trophy for a given user.

### Parameters/Arguments:

#### Username:
[Common Arguments >>> Game Jolt Username (username)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-username-username)

#### Game Token:
[Common Arguments >>> Game Jolt Game Token (user_token)](https://github.com/WinterBlox/FrostJolt/wiki/Common-Arguments#game-jolt-game-token-user_token)

#### Trophy ID:
This can be obtained in two ways.

1. On your GameJolt Game's Dashboard, under Game API >>> Trophies
2. Returned by any of the other 'fetch' functions

### Syntax:
gj_trophies_lock([username], [user_token], [trophy_id])


