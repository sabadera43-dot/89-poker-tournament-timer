// Get DOM elements
const tournamentTitle = document.getElementById('tournament-title');
const levelDisplay = document.getElementById('level-display');
const smallBlindDisplay = document.getElementById('small-blind-display');
const bigBlindDisplay = document.getElementById('big-blind-display');
const anteDisplay = document.getElementById('ante-display');
const timerDisplay = document.getElementById('timer-display');
const startPauseBtn = document.getElementById('start-pause-btn');
const nextLevelBtn = document.getElementById('next-level-btn');
const resetBtn = document.getElementById('reset-btn');
const statusMessage = document.getElementById('status-message');
const scheduleContainer = document.getElementById('schedule-container');
const addLevelBtn = document.getElementById('add-level-btn');
const notesBox = document.getElementById('notes-box');
const playersInput = document.getElementById('players-input');

// Next level display elements
const nextLevelHeading = document.getElementById('next-level-heading');
const nextLevelDisplay = document.getElementById('next-level-display');
const nextSmallBlindDisplay = document.getElementById('next-small-blind-display');
const nextBigBlindDisplay = document.getElementById('next-big-blind-display');
const nextAnteDisplay = document.getElementById('next-ante-display');

// New time adjustment buttons
const addMinuteBtn = document.getElementById('add-minute-btn');
const subtractMinuteBtn = document.getElementById('subtract-minute-btn');
const add30SecBtn = document.getElementById('add-30-sec-btn');
const subtract30SecBtn = document.getElementById('subtract-30-sec-btn');

// Function to generate the progressive blind levels
function generateBlindLevels() {
    const levels = [];
    let smallBlind = 100;
    let bigBlind = 200;
    let ante = 0;
    // Breaks after every 5 regular levels (e.g., after level 5, 10, 15, etc.)
    let breakLevels = [5, 10, 15, 20, 25, 30, 35, 40, 45, 50];
    
    for (let i = 1; i <= 50; i++) {
        if (breakLevels.includes(i - 1)) {
            levels.push({
                level: "Break",
                duration: 10 * 60,
                smallBlind: "Break",
                bigBlind: "Break",
                ante: "Break"
            });
        }
        
        if (i > 3) {
            if (i % 5 === 4) {
                ante += (ante === 0 ? 100 : ante);
            }
        }

        levels.push({
            level: i,
            duration: 10 * 60,
            smallBlind: smallBlind.toString(),
            bigBlind: bigBlind.toString(),
            ante: ante === 0 ? "N/A" : ante.toString()
        });

        // Increase blinds every few levels
        if (i % 3 === 0) {
            smallBlind *= 2;
            bigBlind *= 2;
        }
    }
    return levels;
}

// Initial default state
const defaultState = {
    isRunning: false,
    currentLevelIndex: 0,
    timeLeft: 10 * 60,
    players: 10,
    notes: "This interactive timer helps you manage your poker tournament. You can customize the blind levels and duration in the schedule below. When the time runs out, the timer will automatically advance to the next level.",
    title: "Poker Tournament Timer",
    blindLevels: generateBlindLevels()
};

let timerInterval = null;
let localState = { ...defaultState };

// Main timer countdown logic
function tick() {
    localState.timeLeft = Math.max(0, localState.timeLeft - 1);
    updateUI(localState);
    
    if (localState.timeLeft > 0 && localState.timeLeft <= 5) {
        playCountdownSound();
    }

    if (localState.timeLeft <= 0) {
        // Time's up, automatically advance to next level.
        nextLevel();
    }
}

// Function to format time from seconds to MM:SS
function formatTime(seconds) {
    const minutes = Math.floor(seconds / 60);
    const remainingSeconds = seconds % 60;
    return `${minutes.toString().padStart(2, '0')}:${remainingSeconds.toString().padStart(2, '0')}`;
}

// Function to play a bell ring sound using the Web Audio API
function playBellSound() {
    try {
        for (let i = 0; i < 3; i++) {
            setTimeout(() => {
                const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                const masterGain = audioCtx.createGain();
                masterGain.connect(audioCtx.destination);
                masterGain.gain.setValueAtTime(0.5, audioCtx.currentTime);
                const oscillator1 = audioCtx.createOscillator();
                oscillator1.type = 'sine';
                oscillator1.frequency.setValueAtTime(440, audioCtx.currentTime);
                const oscillator2 = audioCtx.createOscillator();
                oscillator2.type = 'sine';
                oscillator2.frequency.setValueAtTime(880, audioCtx.currentTime);
                oscillator1.connect(masterGain);
                oscillator2.connect(masterGain);
                oscillator1.start(audioCtx.currentTime);
                oscillator2.start(audioCtx.currentTime);
                const decayTime = 2.0;
                masterGain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + decayTime);
                oscillator1.stop(audioCtx.currentTime + decayTime + 0.1);
                oscillator2.stop(audioCtx.currentTime + decayTime + 0.1);
            }, i * 500);
        }
    } catch (e) {
        console.error("Web Audio API not supported or failed to play sound:", e);
    }
}

// Function to play a short, sharp beep for countdown
function playCountdownSound() {
    try {
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const oscillator = audioCtx.createOscillator();
        oscillator.type = 'sawtooth';
        oscillator.frequency.setValueAtTime(880, audioCtx.currentTime);
        const gainNode = audioCtx.createGain();
        gainNode.gain.setValueAtTime(0.5, audioCtx.currentTime);
        gainNode.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.2);
        oscillator.connect(gainNode);
        gainNode.connect(audioCtx.destination);
        oscillator.start(audioCtx.currentTime);
        oscillator.stop(audioCtx.currentTime + 0.2);
    } catch (e) {
        console.error("Web Audio API not supported or failed to play sound:", e);
    }
}

// Function to render the editable schedule
function renderSchedule(levels) {
    scheduleContainer.innerHTML = '';
    levels.forEach((level, index) => {
        const isBreakLevel = level.level === "Break";
        const levelColorClass = isBreakLevel ? 'text-red-400' : 'text-yellow-500';
        
        const levelDiv = document.createElement('div');
        levelDiv.className = 'flex items-center space-x-2';
        levelDiv.innerHTML = `
            <input type="text" value="${level.level}" class="flex-1 bg-zinc-800 ${levelColorClass} rounded-md p-2" data-index="${index}" data-field="level">
            <input type="number" value="${level.duration / 60}" class="w-20 bg-zinc-800 ${levelColorClass} rounded-md p-2 text-center" data-index="${index}" data-field="duration">
            <span class="text-white">min</span>
            <input type="text" value="${level.smallBlind}" class="flex-1 bg-zinc-800 ${levelColorClass} rounded-md p-2" data-index="${index}" data-field="smallBlind">
            <input type="text" value="${level.bigBlind}" class="flex-1 bg-zinc-800 ${levelColorClass} rounded-md p-2" data-index="${index}" data-field="bigBlind">
            <input type="text" value="${level.ante}" class="flex-1 bg-zinc-800 ${levelColorClass} rounded-md p-2" data-index="${index}" data-field="ante">
            <button class="remove-level-btn bg-red-600 hover:bg-yellow-500 text-white hover:text-black px-3 py-1 rounded-full text-sm font-bold" data-index="${index}">-</button>
        `;
        scheduleContainer.appendChild(levelDiv);
    });
    updateNextLevelUI(levels);
}

// Function to update the main UI with current state
function updateUI(state) {
    const currentLevel = state.blindLevels[state.currentLevelIndex];
    levelDisplay.textContent = currentLevel.level;
    smallBlindDisplay.textContent = currentLevel.smallBlind;
    bigBlindDisplay.textContent = currentLevel.bigBlind;
    anteDisplay.textContent = currentLevel.ante;
    timerDisplay.textContent = formatTime(state.timeLeft);
    
    if (currentLevel.level === "Break") {
        statusMessage.textContent = "Break time!";
        statusMessage.classList.add('is-break');
        timerDisplay.classList.add('is-break');
    } else {
        statusMessage.textContent = state.isRunning ? "Time is running..." : "Paused";
        statusMessage.classList.remove('is-break');
        timerDisplay.classList.remove('is-break');
    }
    if (!state.isRunning) {
        statusMessage.textContent = "Ready to start!";
    }
    if (state.isRunning && state.timeLeft <= 5 && currentLevel.level !== "Break") {
        timerDisplay.classList.add('flash-red');
    } else {
        timerDisplay.classList.remove('flash-red');
    }
    tournamentTitle.textContent = state.title;
    playersInput.value = state.players;
    notesBox.value = state.notes;
    updateNextLevelUI(state.blindLevels);
    renderSchedule(state.blindLevels);
}

// Function to update the "Next Level" UI
function updateNextLevelUI(levels) {
    const nextLevelIndex = (localState.currentLevelIndex + 1) % levels.length;
    const nextLevel = levels[nextLevelIndex];
    const isBreak = nextLevel.level === "Break";

    if (isBreak) {
        nextLevelHeading.classList.add('is-break');
        nextLevelDisplay.classList.add('is-break');
        nextSmallBlindDisplay.classList.add('is-break');
        nextBigBlindDisplay.classList.add('is-break');
        nextAnteDisplay.classList.add('is-break');
    } else {
        nextLevelHeading.classList.remove('is-break');
        nextLevelDisplay.classList.remove('is-break');
        nextSmallBlindDisplay.classList.remove('is-break');
        nextBigBlindDisplay.classList.remove('is-break');
        nextAnteDisplay.classList.remove('is-break');
    }

    nextLevelDisplay.textContent = nextLevel.level;
    nextSmallBlindDisplay.textContent = nextLevel.smallBlind;
    nextBigBlindDisplay.textContent = nextLevel.bigBlind;
    nextAnteDisplay.textContent = nextLevel.ante;
}

// Function to move to the next level
function nextLevel() {
    if (localState.currentLevelIndex + 1 < localState.blindLevels.length) {
        const newLevelIndex = localState.currentLevelIndex + 1;
        const newTimeLeft = localState.blindLevels[newLevelIndex].duration;
        localState = {
            ...localState,
            currentLevelIndex: newLevelIndex,
            timeLeft: newTimeLeft,
        };
        updateUI(localState);
        playBellSound();
        timerDisplay.classList.add('animate-ring-pulse');
        setTimeout(() => {
            timerDisplay.classList.remove('animate-ring-pulse');
        }, 1000);
    } else {
        // Handle end of tournament schedule
        localState = {
            ...localState,
            isRunning: false,
            timeLeft: 0,
        };
        clearInterval(timerInterval);
        startPauseBtn.textContent = 'Start';
        statusMessage.textContent = "Tournament Finished!";
        updateUI(localState);
    }
}

// Control button functions
function startPauseTimer() {
    localState.isRunning = !localState.isRunning;
    if (localState.isRunning) {
        timerInterval = setInterval(tick, 1000);
        startPauseBtn.textContent = 'Pause';
    } else {
        clearInterval(timerInterval);
        startPauseBtn.textContent = 'Start';
    }
    updateUI(localState);
}

function resetTimer() {
    clearInterval(timerInterval);
    localState = { ...defaultState };
    startPauseBtn.textContent = 'Start';
    updateUI(localState);
}

// Time adjustment functions
function addTime(seconds) {
    localState.timeLeft = Math.max(0, localState.timeLeft + seconds);
    updateUI(localState);
}

// Event listeners
window.onload = () => {
    updateUI(localState);
};

// Event listener for the schedule container
scheduleContainer.addEventListener('input', (e) => {
    const index = e.target.getAttribute('data-index');
    const field = e.target.getAttribute('data-field');
    if (index !== null && field) {
        let value = e.target.value;
        if (field === 'duration') {
            value = parseInt(value, 10) * 60;
        }
        const updatedLevels = [...localState.blindLevels];
        updatedLevels[index][field] = value;
        localState = { ...localState, blindLevels: updatedLevels };
        updateUI(localState);
    }
});

// Event listener for removing a level
scheduleContainer.addEventListener('click', (e) => {
    if (e.target.classList.contains('remove-level-btn')) {
        const index = parseInt(e.target.getAttribute('data-index'), 10);
        const updatedLevels = localState.blindLevels.filter((_, i) => i !== index);
        localState = { ...localState, blindLevels: updatedLevels };
        updateUI(localState);
    }
});

// Event listeners for control buttons
startPauseBtn.addEventListener('click', startPauseTimer);
nextLevelBtn.addEventListener('click', nextLevel);
resetBtn.addEventListener('click', resetTimer);

// Event listeners for time adjustment buttons
addMinuteBtn.addEventListener('click', () => addTime(60));
subtractMinuteBtn.addEventListener('click', () => addTime(-60));
add30SecBtn.addEventListener('click', () => addTime(30));
subtract30SecBtn.addEventListener('click', () => addTime(-30));

// Event listener for adding a new level
addLevelBtn.addEventListener('click', () => {
    const updatedLevels = [...localState.blindLevels];
    const lastLevel = updatedLevels[updatedLevels.length - 1];
    let newLevelNumber = 1;
    if (typeof lastLevel.level === 'number') {
        newLevelNumber = lastLevel.level + 1;
    }
    const newLevel = {
        level: newLevelNumber,
        duration: 10 * 60,
        smallBlind: "N/A",
        bigBlind: "N/A",
        ante: "N/A"
    };
    updatedLevels.push(newLevel);
    localState = { ...localState, blindLevels: updatedLevels };
    updateUI(localState);
});

// Event listeners for other interactive elements
notesBox.addEventListener('input', (e) => {
    localState = { ...localState, notes: e.target.value };
});

playersInput.addEventListener('input', (e) => {
    localState = { ...localState, players: parseInt(e.target.value) };
});

tournamentTitle.addEventListener('input', (e) => {
    localState = { ...localState, title: e.target.textContent };
});
