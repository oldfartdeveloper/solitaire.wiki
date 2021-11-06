> IN PROGRESS

# Background

One of the objectives of this project is to automate playing this Solitaire game at a high skill level.  Ultimately, the game will not only learn to play towards the objective that all of the *tableau* cards are turned faceup, but it will also identify when it is not logically possible to do so.

In order to measure progress with the automated algorithms, both automated and human-played games will be recorded and stored for later use in analysis and machine learning.  I anticipate that there will be a lot of games played, and storage and analysis costs will become significent.  In particular, machine learning costs will rise exponentially as the number of played games to be analyzed increases.

## A Problem

A problem is that two deals containing the same card rank sequences but specified different suit order are possible to be essentially the same deal.  If so, then it is completely redundant to play these two deals twice.  Doing so needlessy obscures analysis, increases the storage required, and especially the analysis costs.

## A Solution

If we can somehow "normalize" each deal so that the cards are reordered to become the "reference" dealt hand, then we can completely avoid playing a redundant game by normalizing the candidate game, then checking to see if the card sequence is identical to a previously played game before playing it.  If it is identical, then the system identifies that this game has already been played.  If it's different, then the deal is played and recorded as usual.

# Overview of Approach

The approach is attempt to correlate the suit with the highest number of cards towards the beginning of the deal, then to arrange the remaining suits as needed to maintain the same game.

## Assumptions

Choose a standard that, where possible, line up the four suits in the order that they appear in a new card deck:

1. **♣️**
1. <span style="color:red">**♦️**</span>
1. <span style="color:red">**❤️**</span>
1. **♠️**

## Determining Actual Suit Distribution

1. Add up the positions of the cards for each suit.  This results in 4 sums, one for each suit.
1. The lowest count is the suit with the most cards towards the *front*.
1. The highest count is the suit with the most cards towards the *back*.

## Possible Suit Swaps

The game will be "preserved" with the following swaps.  Note that the number followed by the colon indicates the order of *ascending* suit occurrances count followed by what suit its cards are swapped with.

| **Comment**                                  | **♣️**                                   | <span style="color:red">**♦️**</span>    | <span style="color:red">**❤️**</span>    | **♠️**                                   |
|----------------------------------------------|-----------------------------------------|-----------------------------------------|-----------------------------------------|-----------------------------------------|
| **ideal**                                    | 1: as-is                                | 2: as-is                                | 3: as-is                                | 4: as-is                                |
| **reversed**                                 | 4: **♠️**                                | 3: <span style="color:red">**❤️**</span> | 2: <span style="color:red">**♦️**</span> | 1: **♣️**                                |
| **black rev.**                               | 4: **♠️**                                | 2: as-is                                | 3: as-is                                | 1: **♣️**                                |
| **<span style="color:red">Red</span> rev.**  | 1: as-is                                | 3: <span style="color:red">**❤️**</span> | 2: <span style="color:red">**♦️**</span> | 4: as-is                                |
| **<span style="color:red">Red</span> 2 blk** | 2: <span style="color:red">**♦️**</span> | 1: **♣️**                                | 3: **♠️**                                | 4: <span style="color:red">**❤️**</span> |
| **<span style="color:red">Red</span> 2 blk** | 3: <span style="color:red">**♦️**</span> | 1: **♣️**                                | 2: **♠️**                                | 4: <span style="color:red">**❤️**</span> |
| **<span style="color:red">Red</span> 2 blk** | 4: <span style="color:red">**❤️**</span> | 2: **♠️**                                | 1: **♣️**                                | 3: <span style="color:red">**♦️**</span> |

# Miscellaneous

Some ideas on extending **normalization** further.

## Tableau Columns of the Same Height

An important axiom for this variation of Solitaire is that, in the *tableau*, the positions of the columns are not relevant to the play of the game.  In other words, if I have columns 1 through 7, these columns can be in any position with respect to each other:

* 1 2 3 4 5 6 7
* 7 6 5 4 3 2 1
* 1 3 5 7 2 4 6
* 2 4 6 1 3 5 7
* ...

The above are all still exactly the same game.

### Epiphany

This becomes an interesting game-solving research experiment if columns are dealt with some (or all) of the columns having the same number of cards.  Could not potential game variations be further normalized for identically-sized columns?  If so, then it seems reasonable to introduce a class of Solitaire game variations to extensively play and test games with identically-sized columns.  These games could be extensively normalized to subtantially reduce the complete set of deal variations.