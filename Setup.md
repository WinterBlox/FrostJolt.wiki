# Setting up FrostJolt

* **This Wiki Page is incomplete! It may be missing important information.**

* **This Wiki Page Covers content located in the MAIN Branch of FrostJolt.**

Setting up FrostJolt for your GameMaker Project is fairly simple. All we need to do is change some macros and add some objects, and you'll be ready
to start using FrostJolt to spice up your game with Game Jolt's Game API!

## Setting the Macros

To start, we need to tell FrostJolt what game it will be making calls for. To do this, go into the scr_setup script in the Setup Folder of the GJ GAME API Folder. This was automatically placed into your Scripts Folder when you imported the Local Package.

When you get inside that script, it should contain 2 Macros:
* **GJ_GAMEID** - Your Game ID on Game Jolt.
* **GJ_KEY** - Your Game's Private Key.

To get both of these, go to your Game Page > Manage Game > Game API > API Settings and both your Game ID and your Private Key will be sittin' pretty!

Before we move on, It's important to know that you should NEVER give your private key to anyone! Your game's key is used to validate that API requests are coming from your game. If any third parties get ahold of it, they can send in fake requests pretending to be your game.

Copy and paste your Game ID into the macro's value (replace the 0 with your Game ID), and do the same with your Private Key. (paste your key into the speech marks)

Once you've done that, you should have something that looks like this:

![](https://i.imgur.com/b9NLf5s.png)

## Finishing Touches

The last thing we need to do to finish setting up FrostJolt is to add the `obj_gjloader` Object into our starting room. If you do not know what room is
your starting room, it will be marked with a House Symbol.

![](https://i.imgur.com/WaOxz2I.png) 

(rm_level is the starting room in my case, but it will be different for you)

Go to the gjloader object and mark it as persistent. This way, when we switch rooms, it wont be destroyed.

Lastly, place the gjloader object into your starting room.

Congratulations! You have successfully set up FrostJolt with your GameMaker Project! From here, it's recommended to check out pages that go more in-depth on FrostJolt's other Functions. Before you do however, keep these few things in mind:

1. All responses are stored in a Global DS List as a Backlog. This variable is named "fj_response_backlog". If you need to access a previous response,
check this DS List.

2. Remember that DS Lists are Dynamic Resources, so they do NOT destroy themselves at the end of a room or game session. Luckily, FrostJolt comes with a function to
destroy all Data Structures that it uses. "fj_deinitialize". Run this in the Game End event.

3. Keep in mind that running fj_deinitialize will destroy the backlog, essentially erasing all of your saved responses! Make sure there's nothing you need for another
session in that backlog before running this function.

4. Be wary that the server may refuse to accept your request for different reasons, ranging from sending too many requests in a short time span, or missing parameters.

5. The response will be spat into the Output Console of GameMaker, and stored in different variables. If you have a custom in-game Developer Console, you can alter
the code to make it log the response in there too!

6. Lastly, do not spam the API with requests! The API may choose to kick you out of it temporarily or block you from sending requests entirely.
