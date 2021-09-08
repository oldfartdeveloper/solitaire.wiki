# Locked Game Example 2

<img src="https://github.com/oldfartdeveloper/solitaire/wiki/images/ExampleGames/BlockedGame2.png" alt="Example Blocked Case" width="60%" height="60%">

Here's an example of a *probably* unsolvable card deal:

1. I worry about the low value cards at the top row of the *tableau*:
    * The <span style="color:red">3</span> cards in cols **1** and **2**.
    * The <span style="color:red">2❤️</span> in col **4**.
    * These essentially block any *foundation* growth on the <span style="color:red">red</span> cards.
1. The black **queens** are inaccessible in the tableau:
    * The **Q♣️** in column **1** is blocked by the **6♠️**.
    * The **6♠️** cannot move because it is blocking the <span style="color:red">9❤️</span> above it from being able to be moved to the **10♠️** in column **4** where it could eventually provide the <span style="color:red">7❤️</span> to be moved to.
1. The **J♣️** cannot move because it needs the <span style="color:red">Q♦️</span> above it.

Nope, this is a playable game.  Here's the finish:

<img src="https://github.com/oldfartdeveloper/solitaire/wiki/images/ExampleGames/BlockedGame2W.png" alt="Simplest Blocked Case" width="60%" height="60%">

Here are the *undo* moves back:

* 7♣️ 3♦️
* 3♦️ 4♣️
* 3♣️ 4♦️
* 2❤️ 3♣️
* A❤️ empty 3rd tableau column
* 7♠️ 3♦️
* 4❤️ 7♠️
* 5♣️ waste
* 8♦️ empty 5th tableau column
* 9♣️ 6❤️
* Q♠️ 9♣️
* K♦️ K❤️
* J♦️ empty 7th tableau column
* 5♦️ Q♠️
* 6♣️ waste
* 7❤️ waste
* 10♦️ waste
* J♠️ waste
* Q♦️ 4❤️
* K♣️ waste
* 4♠️ waste
* *dammit, missed it! Guessing 3♣️ from foundation to 4♦️?*
* 4♦️ 2❤️
* 5♠️ waste
* 6♦️ waste
* 10❤️ 8♦️
* J♣️ Q♦️
* Q❤️ waste
* 7♣️ J♣️
* 8❤️ waste
* 9♠️ waste
* K♠️ waste
* 3❤️ empty 1st tableau column
* 3♠️ waste
* 3♣️ waste
* 8♠️ 3❤️
* Q♣️ 8♠️
* 10♠️ 4♦️
* J❤️ waste
* 9❤️ Q♣️
* 6♠️ 9❤️
* 7♦️ waste
* 5❤️ 10♠️
* 4♣️ 10❤️
* 8♣️ 6♠️
* 9♦️ waste
* 10♣️ waste
* 2♣️ 8♣️
* 2♦️ waste
* 2♠️ waste
* A♠️ waste
* A♦️ waste
* A♣️ waste

Which takes us back to the original deal:

<img src="https://github.com/oldfartdeveloper/solitaire/wiki/images/ExampleGames/BlockedGame2S.png" width="60%" alt="Interesting game start" height="60%">

And, here we start the game again:

1. A♣️
1. A♦️
1. A♠️
1. 2♠️
1. 2♦️
1. 2♣️
1. 10♣️
1. 9♦️
1. 8♣️
1. 4♣️ to 5♦️ (might be to 5❤️)
1. 5❤️
1. 7♦️
1. 6♠️
1. 9❤️
1. J❤️
1. 10♠️
1. Q♣️
1. 8♠️
1. 3♠️
1. 3❤️
1. K♠️
1. 9♠️
1. 7♣️
1. Q❤️
1. J♣️
1. 10❤️
1. 6♦️
1. 5♠️
1. 4♦️
1. 3♣️ (to 4♦️, not foundation)
1. 2❤️
1. K♣️
1. Q♦️
1. J♠️
1. 10♦️
1. 7❤️
1. 6♣️
1. 5♦️
1. J♦️
1. K♦️
1. Q♠️
1. 9♣️
1. 8♦️
1. 5♣️
1. 4❤️
1. 7♠️
1. 6❤️

Here's the final result:

<img src="https://github.com/oldfartdeveloper/solitaire/wiki/images/ExampleGames/BlockedGame2W2.png" width="60%" alt="Game success replay" height="60%">

It's interesting as this is not quite the same result as the previous success result screen.  There's more than one road to Rome. 😬
