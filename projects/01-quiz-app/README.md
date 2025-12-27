# 🎮 Project 1: Interactive Quiz App

> Build a fully functional quiz application using vanilla JavaScript!

---

## 🎯 What You'll Build

An interactive quiz app that:
- Displays questions one at a time
- Shows multiple choice options
- Tracks score
- Displays results at the end
- Has a timer for each question

---

## 📚 Skills Practiced

- DOM manipulation
- Event handling
- Arrays and objects
- Control flow
- Functions
- Timer functions

---

## 📁 Project Structure

```
01-quiz-app/
├── index.html
├── styles.css
├── script.js
└── README.md
```

---

## 🚀 Getting Started

### Step 1: Create the HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quiz App</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div id="app">
        <!-- Start Screen -->
        <div id="start-screen" class="screen">
            <h1>🧠 Quiz Challenge</h1>
            <p>Test your JavaScript knowledge!</p>
            <button id="start-btn" class="btn">Start Quiz</button>
        </div>

        <!-- Quiz Screen -->
        <div id="quiz-screen" class="screen hidden">
            <div class="quiz-header">
                <span id="question-number">Question 1/10</span>
                <span id="timer">⏱️ 30s</span>
            </div>
            <div id="question-container">
                <h2 id="question-text"></h2>
                <div id="options-container"></div>
            </div>
            <button id="next-btn" class="btn hidden">Next Question</button>
        </div>

        <!-- Results Screen -->
        <div id="results-screen" class="screen hidden">
            <h1>🎉 Quiz Complete!</h1>
            <p id="score-text"></p>
            <p id="performance-message"></p>
            <button id="restart-btn" class="btn">Play Again</button>
        </div>
    </div>
    
    <script src="script.js"></script>
</body>
</html>
```

---

### Step 2: Style It (styles.css)

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

#app {
    background: white;
    border-radius: 20px;
    padding: 40px;
    max-width: 600px;
    width: 100%;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.screen {
    text-align: center;
}

.hidden {
    display: none !important;
}

h1 {
    color: #333;
    margin-bottom: 20px;
}

.btn {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    padding: 15px 40px;
    font-size: 18px;
    border-radius: 30px;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
    margin-top: 20px;
}

.btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
}

.quiz-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 30px;
    color: #666;
    font-size: 14px;
}

#question-text {
    color: #333;
    margin-bottom: 30px;
    line-height: 1.5;
}

#options-container {
    display: flex;
    flex-direction: column;
    gap: 15px;
}

.option-btn {
    background: #f5f5f5;
    border: 2px solid #ddd;
    padding: 15px 20px;
    border-radius: 10px;
    cursor: pointer;
    text-align: left;
    font-size: 16px;
    transition: all 0.2s;
}

.option-btn:hover {
    border-color: #667eea;
    background: #f0f0ff;
}

.option-btn.correct {
    background: #d4edda;
    border-color: #28a745;
    color: #155724;
}

.option-btn.incorrect {
    background: #f8d7da;
    border-color: #dc3545;
    color: #721c24;
}

#timer {
    font-weight: bold;
    color: #667eea;
}

#timer.warning {
    color: #dc3545;
    animation: pulse 0.5s infinite;
}

@keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
}

#score-text {
    font-size: 24px;
    color: #667eea;
    margin: 20px 0;
}

#performance-message {
    color: #666;
    margin-bottom: 20px;
}
```

---

### Step 3: Add the JavaScript Logic (script.js)

```javascript
// Quiz Questions Data
const questions = [
    {
        question: "What keyword is used to declare a variable that cannot be reassigned?",
        options: ["var", "let", "const", "static"],
        correct: 2
    },
    {
        question: "Which method adds an element to the end of an array?",
        options: ["push()", "pop()", "shift()", "unshift()"],
        correct: 0
    },
    {
        question: "What will `typeof null` return?",
        options: ["null", "undefined", "object", "number"],
        correct: 2
    },
    {
        question: "Which operator is used for strict equality?",
        options: ["=", "==", "===", "!="],
        correct: 2
    },
    {
        question: "What does the `map()` method return?",
        options: ["undefined", "The original array", "A new array", "A boolean"],
        correct: 2
    }
];

// State
let currentQuestionIndex = 0;
let score = 0;
let timeLeft = 30;
let timerId = null;

// DOM Elements
const startScreen = document.getElementById('start-screen');
const quizScreen = document.getElementById('quiz-screen');
const resultsScreen = document.getElementById('results-screen');
const startBtn = document.getElementById('start-btn');
const nextBtn = document.getElementById('next-btn');
const restartBtn = document.getElementById('restart-btn');
const questionNumber = document.getElementById('question-number');
const timerDisplay = document.getElementById('timer');
const questionText = document.getElementById('question-text');
const optionsContainer = document.getElementById('options-container');
const scoreText = document.getElementById('score-text');
const performanceMessage = document.getElementById('performance-message');

// Event Listeners
startBtn.addEventListener('click', startQuiz);
nextBtn.addEventListener('click', nextQuestion);
restartBtn.addEventListener('click', restartQuiz);

// Functions
function startQuiz() {
    currentQuestionIndex = 0;
    score = 0;
    startScreen.classList.add('hidden');
    quizScreen.classList.remove('hidden');
    loadQuestion();
}

function loadQuestion() {
    const question = questions[currentQuestionIndex];
    
    // Update question number
    questionNumber.textContent = `Question ${currentQuestionIndex + 1}/${questions.length}`;
    
    // Update question text
    questionText.textContent = question.question;
    
    // Clear and create options
    optionsContainer.innerHTML = '';
    question.options.forEach((option, index) => {
        const button = document.createElement('button');
        button.className = 'option-btn';
        button.textContent = option;
        button.addEventListener('click', () => selectOption(index));
        optionsContainer.appendChild(button);
    });
    
    // Hide next button
    nextBtn.classList.add('hidden');
    
    // Start timer
    startTimer();
}

function selectOption(selectedIndex) {
    // Stop timer
    clearInterval(timerId);
    
    const question = questions[currentQuestionIndex];
    const options = optionsContainer.querySelectorAll('.option-btn');
    
    // Disable all options
    options.forEach(option => {
        option.style.pointerEvents = 'none';
    });
    
    // Mark correct and incorrect
    if (selectedIndex === question.correct) {
        options[selectedIndex].classList.add('correct');
        score++;
    } else {
        options[selectedIndex].classList.add('incorrect');
        options[question.correct].classList.add('correct');
    }
    
    // Show next button
    nextBtn.classList.remove('hidden');
}

function nextQuestion() {
    currentQuestionIndex++;
    
    if (currentQuestionIndex < questions.length) {
        loadQuestion();
    } else {
        showResults();
    }
}

function showResults() {
    quizScreen.classList.add('hidden');
    resultsScreen.classList.remove('hidden');
    
    const percentage = Math.round((score / questions.length) * 100);
    scoreText.textContent = `You scored ${score} out of ${questions.length} (${percentage}%)`;
    
    if (percentage >= 80) {
        performanceMessage.textContent = "🌟 Excellent! You're a JavaScript pro!";
    } else if (percentage >= 60) {
        performanceMessage.textContent = "👍 Good job! Keep learning!";
    } else if (percentage >= 40) {
        performanceMessage.textContent = "📚 Not bad, but there's room to improve!";
    } else {
        performanceMessage.textContent = "💪 Keep practicing, you'll get there!";
    }
}

function restartQuiz() {
    resultsScreen.classList.add('hidden');
    startScreen.classList.remove('hidden');
}

function startTimer() {
    timeLeft = 30;
    timerDisplay.textContent = `⏱️ ${timeLeft}s`;
    timerDisplay.classList.remove('warning');
    
    timerId = setInterval(() => {
        timeLeft--;
        timerDisplay.textContent = `⏱️ ${timeLeft}s`;
        
        if (timeLeft <= 10) {
            timerDisplay.classList.add('warning');
        }
        
        if (timeLeft <= 0) {
            clearInterval(timerId);
            // Auto-select wrong answer (time ran out)
            const question = questions[currentQuestionIndex];
            const options = optionsContainer.querySelectorAll('.option-btn');
            options.forEach(option => option.style.pointerEvents = 'none');
            options[question.correct].classList.add('correct');
            nextBtn.classList.remove('hidden');
        }
    }, 1000);
}
```

---

## ✨ Challenges (Extend the Project!)

1. **Add more questions** - Create a larger question bank
2. **Shuffle questions** - Randomize question order
3. **Shuffle options** - Randomize answer options
4. **Add difficulty levels** - Easy, Medium, Hard
5. **Save high scores** - Use localStorage
6. **Add categories** - JavaScript, TypeScript, HTML, CSS
7. **Add sound effects** - Correct/incorrect sounds
8. **Add animations** - Transition between questions

---

## 🏆 Success Criteria

- [ ] Quiz starts when Start button is clicked
- [ ] Questions display one at a time
- [ ] Options are clickable and show correct/incorrect
- [ ] Score updates correctly
- [ ] Timer counts down
- [ ] Results show at the end
- [ ] Quiz can be restarted

---

Good luck! 🚀
