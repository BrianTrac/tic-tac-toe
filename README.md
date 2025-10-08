# 🕹️ React Tic-Tac-Toe Game

A simple yet feature-rich Tic-Tac-Toe game built with React.js (JSX).
Supports two-player offline mode and includes advanced gameplay features such as move history, move sorting, and win highlighting.

## 🚀 Live Demo

👉 https://BrianTrac.github.io/tic-tac-toe

(Replace with your actual GitHub Pages link)

## 📋 Features

✅ **Dynamic Board Rendering** – The board is generated using loops instead of hardcoding squares.  
✅ **Move History** – Each move is recorded, showing the move number and board position (row, col).  
✅ **Highlight Winner** – When a player wins, the 3 winning squares are highlighted.  
✅ **Draw Detection** – Displays "Draw!" when no one wins.  
✅ **Move Sorting** – Toggle move list order between ascending and descending.  
✅ **Current Move Label** – Instead of a button, the current move shows "You are at move #…".  
✅ **Offline Two-Player Mode** – Play locally on one screen (AI and online coming later).  
✅ **Responsive Design** – Optimized for both desktop and mobile devices.

## 🧠 Technologies Used

- **React.js** – UI rendering and component logic
- **JavaScript (ES6+)** – Game logic and state management
- **HTML5 / CSS3** – Layout and design with modern styling
- **GitHub Pages** – Hosting and deployment

## 🛠️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/BrianTrac/tic-tac-toe.git

cd tic-tac-toe
```

### 2️⃣ Install dependencies

```bash
npm install
```

### 3️⃣ Start the development server

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

## 🌍 Deployment to GitHub Pages

### 1️⃣ Build and deploy the app

```bash
npm run deploy
```

### 2️⃣ Visit your live site

https://BrianTrac.github.io/tic-tac-toe

## 🧩 Project Structure

```
tic-tac-toe/
│
├── public/
│   └── index.html              # Base HTML template
│
├── src/
│   ├── TicTacToe.jsx           # Main game logic
│   ├── index.jsx               # App entry point
│   └── index.css               # Styles
│
├── package.json                # Project config & deploy scripts
└── README.md                   # Documentation
```

## 🎮 How to Play

1. **Start the Game** – The game begins with Player X's turn
2. **Make a Move** – Click on any empty square to place your mark
3. **Win Condition** – Get 3 marks in a row (horizontal, vertical, or diagonal)
4. **View History** – See all previous moves in the right panel
5. **Time Travel** – Click on any move in the history to go back to that state
6. **Sort Moves** – Toggle between ascending and descending move order

## 🧮 Future Enhancements

🚧 Coming soon in later versions:

- **Single-player mode** with AI opponent
- **Online multiplayer** with lobby/rooms
- **Custom board size** (4x4, 5x5)
- **Player name input** and score tracking
- **Sound effects** and animations
- **Dark mode** theme toggle

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).
