# `public interface Opponent`

This Interface should be used as a template for every opponent that wants to challenge any other opponent in a game of paper soccer. It contains declaration of every method that GameEvaluation.java has to use in order to play the game.

## `FieldPoint makeMove(SoccerGame game)`

Method used for receiving of a move from an opponent.

 * **Parameters:** `game` — of current game.
 * **Returns:** destination point.

## `OpponentType getType()`

Getter for value of OpponentType.

 * **Returns:** type of OpponentType.

## `String getName()`

Getter for name of opponent.

 * **Returns:** String name of opponent.

## `GoalLocationType getGoalLocation()`

Getter for value of GoalLocation.

 * **Returns:** type of GoalLocationType.