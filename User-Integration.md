# User Integration with FrostJolt

Chances are, at some point while playing a Game Jolt Game you will have seen a prompt suggesting you to connect your game with Game Jolt to track scores, unlock trophies, etc. If you want to replicate this system with your own game, good for you! FrostJolt comes with a couple of functions to allow your players to connect to Game Jolt with their account.

* **gj_user_authorize** - Generally used to validate a Game Jolt User's Credentials. This should be called before any other user related GJ Functions are called to confirm that the user's credentials are valid and not fraudulent.
* **gj_user_fetch** - Fetches information about a Game Jolt User's Account.

Something to keep in mind: This Page will NOT teach you how to make a prompt to allow the user to input this information, you will have to make that yourself.

## gj_user_authorize

### Usage
With this function, you can confirm with the Game Jolt Servers that a given username and token are valid. This function is invaluable as it allows you to check if accounts exist, whether credentials are correct, etc. tl;dr: it's a super useful security measure.

### Parameters/Arguments
* username - The Game Jolt User's Username.
* user_token - The Game Jolt User's Game Token. **THIS IS NOT THEIR ACCOUNT PASSWORD!**

### Where to find the Parameters
If you have a prompt that lets the user input this information themselves, that's great! Otherwise, follow these instruction to find the values to pass in here:

#### Username:
On the Game Jolt Website, Click on your Profile Picture in the top right to find your Username. (The username prepended with @ is your ACTUAL username! The other one is your Display Name.)

![](https://i.imgur.com/8k6cnJW.png)

#### Game Token:
On the Game Jolt Website, Click your Profile Picture in the top right, then go to 'Game Token'. This is where you find your Game Token. You can change it, but it's recommended to change it ONLY if it gets leaked. (If someone gets a hold of your Game Token, they can impersonate you on Game Jolt Games that you have Data Saved on, and even reset your trophy progress! [More info on Game Jolt Game Tokens](https://gamejolt.com/help/tokens))

![](https://i.imgur.com/T2R2AxK.png)

![](https://i.imgur.com/j4kCgMH.png)

### Syntax
gj_user_authorize([username], [user_token])

## gj_user_fetch

### Usage
With this function, you can fetch general information about a user's profile, such as their Profile Picture, Account Age, etc.

### Parameters/Arguments
* username - The Game Jolt User's Username.

### Where to find the Parameters

#### Username:
On the Game Jolt Website, Click on your Profile Picture in the top right to find your Username. (The username prepended with @ is your ACTUAL username! The other one is your Display Name.)

![](https://i.imgur.com/8k6cnJW.png)

### Syntax
gj_user_authorize([username])


