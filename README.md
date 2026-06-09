<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Name, Place, Animal, Thing - Game</title>
  <meta name="description" content="A premium, clean, and beautiful web implementation of the classic Name, Place, Animal, Thing game. Play with a timer, track stats, and test your vocabulary speed!">
  
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&family=Space+Grotesk:wght@400;700&display=swap" rel="stylesheet">
  
  <!-- Stylesheet -->
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Canvas for Confetti -->
  <canvas id="confetti-canvas"></canvas>
  <div class="game-container">
    <!-- Sound and Theme Settings Header -->
    <header class="app-header">
      <div class="logo">
        <span class="accent-glow">NPAT</span> Arcade
      </div>
      <div class="header-controls">
        <button id="sound-toggle" class="control-btn" title="Toggle Sound">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="sound-icon-on"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon><path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path><path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path></svg>
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="sound-icon-off hidden"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon><line x1="22" y1="9" x2="16" y2="15"></line><line x1="16" y1="9" x2="22" y2="15"></line></svg>
        </button>
      </div>
    </header>
    <!-- Start / Setup Screen -->
    <section id="screen-start" class="game-screen active">
      <div class="hero-section">
        <div class="game-badge">Classic Word Game</div>
        <h1 class="main-title">
          Name, Place,<br>
          <span class="gradient-text">Animal, Thing</span>
        </h1>
        <p class="subtitle">
          Test your vocabulary and speed! A random letter is chosen. Fill out all four categories starting with that letter before the timer runs out.
        </p>
      </div>
      <div class="settings-card glass-panel">
        <h2 class="card-title">Setup Game</h2>
        
        <div class="setting-group">
          <label class="setting-label">Time Limit Per Round</label>
          <div class="timer-options">
            <button class="time-opt-btn" data-time="15">15s</button>
            <button class="time-opt-btn active" data-time="30">30s</button>
            <button class="time-opt-btn" data-time="45">45s</button>
            <button class="time-opt-btn" data-time="60">60s</button>
          </div>
        </div>
        <button id="start-game-btn" class="primary-btn glow-btn">
          <span>Start Playing</span>
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
        </button>
      </div>
    </section>
    <!-- Gameplay Screen -->
    <section id="screen-game" class="game-screen">
      <!-- Letter Picker Animation Overlay/Display -->
      <div class="letter-reveal-container glass-panel">
        <div class="roll-wrapper">
          <div id="letter-spinner" class="letter-spinner">A</div>
        </div>
        <div class="reveal-message" id="reveal-text">Selecting Letter...</div>
      </div>
      <!-- Main Game Board (Visible after selection animation finishes) -->
      <div id="game-board" class="game-board hidden">
        <div class="board-header">
          <div class="letter-badge-card">
            <span class="badge-label">Active Letter</span>
            <span class="active-letter-char" id="active-letter-display">A</span>
          </div>
          <div class="timer-card">
            <svg class="timer-ring" width="80" height="80">
              <circle class="timer-ring-bg" stroke="rgba(255,255,255,0.08)" stroke-width="6" fill="transparent" r="34" cx="40" cy="40"/>
              <circle id="timer-ring-progress" class="timer-ring-progress" stroke="#06b6d4" stroke-width="6" fill="transparent" r="34" cx="40" cy="40" stroke-dasharray="213.6" stroke-dashoffset="0"/>
            </svg>
            <div id="timer-text" class="timer-text">30</div>
          </div>
        </div>
        <form id="game-form" class="game-form" autocomplete="off" novalidate>
          <!-- Name Input -->
          <div class="input-wrapper">
            <div class="input-header">
              <label for="input-name" class="input-label">Name</label>
              <span class="validation-indicator" id="ind-name">Must start with A</span>
            </div>
            <input type="text" id="input-name" class="form-input" placeholder="e.g. Alice" required>
            <span class="input-focus-line"></span>
          </div>
          <!-- Place Input -->
          <div class="input-wrapper">
            <div class="input-header">
              <label for="input-place" class="input-label">Place</label>
              <span class="validation-indicator" id="ind-place">Must start with A</span>
            </div>
            <input type="text" id="input-place" class="form-input" placeholder="e.g. Amsterdam" required>
            <span class="input-focus-line"></span>
          </div>
          <!-- Animal Input -->
          <div class="input-wrapper">
            <div class="input-header">
              <label for="input-animal" class="input-label">Animal</label>
              <span class="validation-indicator" id="ind-animal">Must start with A</span>
            </div>
            <input type="text" id="input-animal" class="form-input" placeholder="e.g. Albatross" required>
            <span class="input-focus-line"></span>
          </div>
          <!-- Thing Input -->
          <div class="input-wrapper">
            <div class="input-header">
              <label for="input-thing" class="input-label">Thing</label>
              <span class="validation-indicator" id="ind-thing">Must start with A</span>
            </div>
            <input type="text" id="input-thing" class="form-input" placeholder="e.g. Anchor" required>
            <span class="input-focus-line"></span>
          </div>
          <div class="form-actions">
            <button type="button" id="give-up-btn" class="secondary-btn">Give Up</button>
            <button type="submit" id="submit-btn" class="primary-btn glow-btn">
              <span>Submit Answers</span>
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path><polyline points="22 4 12 14.01 9 11.01"></polyline></svg>
            </button>
          </div>
        </form>
      </div>
    </section>
    <!-- Results Screen -->
    <section id="screen-results" class="game-screen">
      <div class="results-header glass-panel">
        <div class="result-badge-container">
          <div id="results-badge" class="results-badge perfect">Perfect!</div>
        </div>
        <h2 class="results-title">Round Results</h2>
        <div class="score-display-ring">
          <div class="score-number" id="results-score-text">4/4</div>
          <div class="score-label">Points</div>
        </div>
        <p class="results-time-taken" id="results-time-text">Time Taken: 18.24 seconds</p>
      </div>
      <div class="results-details glass-panel">
        <h3 class="section-subtitle">Answer Breakdown</h3>
        <ul class="breakdown-list" id="results-breakdown-list">
          <!-- Populated by JS -->
          <li class="breakdown-item">
            <span class="cat-name">Name</span>
            <span class="user-ans">Alice</span>
            <span class="status-icon success">✔</span>
          </li>
        </ul>
      </div>
      <div class="action-footer">
        <button id="play-again-btn" class="primary-btn glow-btn w-full">Play Next Round</button>
        <button id="reset-session-btn" class="secondary-btn w-full">Reset Game & History</button>
      </div>
      <!-- Session History Panel -->
      <div class="history-panel glass-panel" id="history-container">
        <h3 class="section-subtitle">Game History</h3>
        <div class="table-wrapper">
          <table class="history-table">
            <thead>
              <tr>
                <th>Round</th>
                <th>Letter</th>
                <th>Score</th>
                <th>Time</th>
              </tr>
            </thead>
            <tbody id="history-tbody">
              <!-- Populated by JS -->
              <tr class="empty-row">
                <td colspan="4">No games played yet.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>
  </div>
  <!-- Javascript File -->
  <script src="app.js"></script>
</body>
</html>
