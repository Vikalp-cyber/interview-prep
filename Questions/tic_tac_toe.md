# Tic-Tac-Toe Game

## What is the problem ?

Design a Tic-Tac-Toe game where:
- Two players play.
- One uses X, the other O.
- Players play one after another.
- A player wins if they complete:
    - a row
    - a column
    - a diagonal
- If the board becomes full and nobody wins - Draw.

## First identify the objects

Whenever you're designing anything, first ask:

*What are the real-world objects?*

Here they are:

```
TicTacToe Game
        |
------------------------------------
|      |      |      |       |
Board Player Position Symbol GameState
```
**Board**
The board stores the grid.

```
 X | O | X
-----------
 O | X |
-----------
 O |   | X
```

It is responsible for 
- storing X and O
- checking whether a move is valid
- checking winner
- printing board

Think of it as the playground.

**Player**

Represent a player.

Stores
- Name
- Symbol (X or O)
- Strategy (How the player makes a move)

Example

```
Player

Name = Rahul

Symbol = X
```

**Position**

Represents one cell on the board.

Instead of writing

```
row = 1
column = 2
```

they create

```
Position(1,2)
```
which is much cleaner.

Imagine the board

```
0,0   0,1   0,2

1,0   1,1   1,2

2,0   2,1   2,2
```

If player chooses the center
```
Position(1,1)
```

**Symbol Enum**

Instead of writing

```
"X"
"O"
"Empty"
```
they yse

```
Symbol.X
Symbol.O
Symbol.EMPTY
```

Enums prevent mistakes.

## What are the design challenges ?
