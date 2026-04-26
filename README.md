## README.md

# Memory-Garden

**Memory-Garden** is a polished "Concentration" style card game designed for the browser. It challenges players to find matching pairs of garden-themed tiles within a grid, testing short-term memory and pattern recognition.

URL - https://memory-garden-eta.vercel.app/

## 🚀 Features
* **State-Driven Logic:** Manages complex card states (hidden, flipped, matched) to prevent illegal moves.
* **Dynamic Grid Generation:** Automatically shuffles and renders tiles upon game initialization.
* **Match Validation:** Implementation of a "turn" system that evaluates two flipped cards and handles timeouts for non-matches.
* **Win Condition:** Detects when all pairs are successfully uncovered and triggers a victory state.
* **Reset Functionality:** Quick-restart capability that re-shuffles the deck without a page reload.

## 🛠️ Technical Stack
* **JavaScript (ES6):** Array shuffling (Fisher-Yates), event delegation, and game logic.
* **HTML5:** Dynamic DOM element creation for the grid.
* **CSS3:** 3D card-flip animations using `backface-visibility` and `transform`.

## 🕹️ How to Play
1. **Clone the repository:**
   ```bash
   git clone https://github.com/HenitJain/Memory-Garden.git
   ```
2. **Launch:**
   * Open `index.html` in your browser.
3. **Gameplay:**
   * Click a tile to flip it.
   * Flip a second tile to find a match.
   * If they match, they stay face up. If not, they flip back after a brief delay.
   * Clear the entire board to win.

## 📂 Project Structure
* `index.html`: The game board container.
* `styles.css`: Visual design and the 3D flip animation logic.
* `app.js`: Shuffling algorithms, click handling, and match checking.
* `README.md`: Documentation.

## ⚙️ Key Algorithm: Fisher-Yates Shuffle
To ensure every game is unique, the cards are randomized using the Fisher-Yates shuffle algorithm. This ensures a $O(n)$ time complexity for an unbiased permutation:

1. Iterate through the array from the last element to the first.
2. Generate a random index $j$ such that $0 \le j \le i$.
3. Swap elements at indices $i$ and $j$.
