# 🎯 2048 Game

This is an implementation of the classic **2048** puzzle game — built completely from scratch without using any third-party libraries.
The player moves tiles around a **4×4 grid** and merges tiles with the same value to reach the **2048** tile.

🎮 **[Live Demo](https://panasovskyi.github.io/2048-game/)**

---

## 🛠️ Technologies Used

* **HTML5** – game structure
* **SCSS** – styling
* **JavaScript (ES6+)** – game logic
* **ESLint** – code quality
* **Prettier** – code formatting

---

## 🚀 Getting Started

1. **Clone the repository**

   - git clone https://github.com/your-username/2048-game.git
   - cd 2048-game

2. **Install dependencies**

   npm install
   # or
   yarn install

3. **Run the project locally**

   npm start
   # or
   yarn start

---

## 🎮 Features

* Classic **2048** gameplay
* Game logic implemented using a **JavaScript class (`Game`)**
* **Keyboard controls** (arrow keys)
* **Swipe controls** for mobile devices
* **Scoring system** with live updates
* **Win** and **Lose** state detection
* **Restart** button to start a new game

---

## 🧠 How It Works

* The entire gameplay logic is encapsulated in a single **`Game` class**, which manages:

  * Board state
  * Tile movement and merging
  * Random tile generation
  * Score tracking
  * Win/Lose conditions

* The `main.js` contains **UI rendering** and event listeners.
