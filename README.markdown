# Texas Hold'em Poker Game

## Overview

This project is a C++ implementation of the Texas Hold'em poker game, a popular card game where players aim to create the best five-card hand using two private (hole) cards and five community cards. The game supports 2-10 players, simulates the full game flow including betting rounds (Preflop, Flop, Turn, River), and determines the winner based on standard poker hand rankings.

## Features

- **Card and Deck Management**: Represents a standard 52-card deck with shuffling and dealing functionality.
- **Player Interaction**: Players can input their names, view their hands, and choose to fold, show their hand, or continue during betting rounds.
- **Game Logic**: Implements all standard Texas Hold'em phases (Preflop, Flop, Turn, River) and evaluates hands to determine the winner based on poker hand rankings (e.g., Royal Flush, Straight, etc.).
- **Console-Based Interface**: Displays an ASCII art introduction and provides a clear, interactive game flow with prompts for player actions.
- **Hand Evaluation**: Accurately evaluates hands for rankings such as Straight Flush, Four of a Kind, Full House, etc.

## File Structure

- `texas.h`: Header file defining the `Card`, `Deck`, `Player`, and `Game` classes, including enums for suits, ranks, and hand rankings.
- `implement.cpp`: Contains the implementation of the core game logic, including card dealing, hand evaluation, and winner determination.
- `main.cpp`: Entry point of the program, initializes the game, and starts the game loop.
- `Project Report.pdf`: A detailed report explaining the game rules, code structure, and how to run the program.

## Prerequisites

- A C++ compiler (e.g., `g++`) supporting C++11 or later.
- A terminal or command-line interface to compile and run the program.

## How to Run

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/your-username/texas-holdem.git
   cd texas-holdem
   ```

2. **Compile the Code**: Use the following command to compile the source files:

   ```bash
   g++ main.cpp implement.cpp -o texas_game
   ```

3. **Run the Executable**: Execute the compiled program:

   ```bash
   ./texas_game
   ```

4. **Game Flow**:

   - Enter the number of players (2-10).
   - Input each player's name.
   - Follow the prompts to view hands, fold, or continue during the betting rounds (Preflop, Flop, Turn, River).
   - At the end, the program displays the community cards, player hands (for those who haven't folded), and declares the winner based on hand rankings.

## Game Rules

Texas Hold'em is played as follows:

- Each player receives two private cards (hole cards).
- Five community cards are dealt in three stages: Flop (3 cards), Turn (1 card), and River (1 card).
- Players can choose to:
  - **Fold**: Forfeit their hand and exit the round.
  - **Show Hand**: Display their cards and view community cards (if not folded).
  - **Continue**: Proceed to the next betting round without folding or showing.
- The winner is determined by the best five-card hand, combining hole cards and community cards, based on standard poker hand rankings (e.g., Royal Flush, Straight, etc.).

## Code Structure

- **Card Class**: Represents a single card with a suit (Hearts, Diamonds, Clubs, Spades) and rank (2 through Ace). Includes methods for string representation and comparison.
- **Deck Class**: Manages a 52-card deck with functions for shuffling and dealing cards.
- **Player Class**: Stores player information, including their name, two-card hand, and fold status.
- **Game Class**: Orchestrates the game flow, including dealing cards, managing betting rounds, and determining the winner by evaluating hand rankings.

## Hand Rankings

The game evaluates hands based on the following rankings (from highest to lowest):

1. Straight Flush
2. Four of a Kind
3. Full House
4. Flush
5. Straight
6. Three of a Kind
7. Two Pair
8. One Pair
9. High Card

## Limitations

- The current implementation does not support betting with chips or complex betting strategies (e.g., call, raise, check).
- The hand evaluation logic assumes basic poker rules and does not handle edge cases like tiebreakers based on high card values within the same hand rank.
- The interface is console-based and lacks a graphical user interface (GUI).

## Future Improvements

- Add support for chip-based betting and advanced poker actions (call, raise, check).
- Implement tiebreaker logic for hands with the same rank (e.g., comparing high cards in a Straight).
- Develop a GUI for a more interactive and visually appealing experience.
- Add support for multiple rounds and a persistent game state (e.g., tracking player chips across rounds).

## References

- PokerNews: Texas Hold'em Rules and Strategy
- *C++ How to Program* by Harvey Deitel and Paul Deitel

## Contributors

- CS23B1047 - Pratik Dhage
- CS23B1055 - Yadynesh Sonale
- CS23B1069 - Pavan Sai Teja
- CS23B1103 - Shashank 

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.