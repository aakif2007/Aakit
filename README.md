Fazeen:
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fazee Science Quest - Sci-Fi Escape Room</title>
    <meta name="description" content="Solve physics and chemistry puzzles to escape a locked futuristic laboratory in this immersive educational escape room game.">
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
    <!-- PWA & Favicon support -->
    <link rel="manifest" href="manifest.json">
    <link rel="icon" type="image/svg+xml" href="icon.svg">
    <link rel="apple-touch-icon" href="icon.svg">
    <!-- Style link -->
    <link rel="stylesheet" href="style.css">
</head>
<body class="dark-theme">
    <!-- Background Canvas for Interactive Particles -->
    <canvas id="bg-canvas"></canvas>

    <!-- Main Game Container -->
    <div id="app-container">
        
        <!-- ================= HOME SCREEN ================= -->
        <section id="home-screen" class="screen active">
            <div class="logo-container">
                <div class="neon-scanner"></div>
                <h1 class="logo-title" id="main-title">FAZEE</h1>
                <h2 class="logo-subtitle">SCIENCE QUEST</h2>
                <p class="tagline">SECURITY CORRIDOR ACCESSED. SOLVE TO SURVIVE.</p>
            </div>

            <div class="main-menu">
                <button id="btn-play" class="menu-btn primary">
                    <span class="btn-glitch"></span>
                    <span class="btn-text">NEW INFILTRATION</span>
                </button>
                <button id="btn-continue" class="menu-btn secondary locked" disabled>
                    <span class="btn-text">CONTINUE QUEST</span>
                </button>
                <button id="btn-difficulty" class="menu-btn secondary">
                    <span class="btn-text">DIFFICULTY: <span id="current-diff-label">EASY</span></span>
                </button>
                <button id="btn-daily" class="menu-btn secondary">
                    <span class="btn-text">DAILY CHALLENGE</span>
                </button>
                <div class="menu-grid-row">
                    <button id="btn-leaderboard" class="menu-btn grid-btn" title="Leaderboard">
                        <svg class="btn-icon" viewBox="0 0 24 24"><path fill="currentColor" d="M12 16.5c.83 0 1.5-.67 1.5-1.5s-.67-1.5-1.5-1.5s-1.5.67-1.5 1.5s.67 1.5 1.5 1.5M10 20h4c0-.55-.45-1-1-1h-2c-.55 0-1 .45-1 1m9-13h-4V5c0-1.1-.9-2-2-2h-2c-1.1 0-2 .9-2 2v2H5c-1.1 0-2 .9-2 2v8c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V9c0-1.1-.9-2-2-2m-8-2h2v2h-2V5m8 12H5V9h14v8z"/></svg>
                        <span>RANKINGS</span>
                    </button>
                    <button id="btn-achievements" class="menu-btn grid-btn" title="Achievements">
                        <svg class="btn-icon" viewBox="0 0 24 24"><path fill="currentColor" d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10s10-4.48 10-10S17.52 2 12 2zm1 17h-2v-2h2v2zm2.07-7.75l-.9.92C13.45 12.9 13 13.5 13 15h-2v-.5c0-1.1.45-2.1 1.17-2.83l1.24-1.26c.37-.36.59-.86.59-1.41c0-1.1-.9-2-2-2s-2 .9-2 2H7c0-2.76 2.24-5 5-5s5 2.24 5 5c0 1.04-.42 1.99-1.07 2.75z"/></svg>
                        <span>BADGES</span>
                    </button>
                </div>
                <div class="menu-grid-row">
                    <button id="btn-settings" class="menu-btn grid-btn" title="Settings">

<svg class="btn-icon" viewBox="0 0 24 24"><path fill="currentColor" d="M19.14 12.94c.04-.3.06-.61.06-.94c0-.32-.02-.64-.07-.94l2.03-1.58c.18-.14.23-.41.12-.61l-1.92-3.32c-.12-.22-.37-.29-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54c-.04-.24-.24-.41-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96c-.22-.08-.47 0-.59.22L2.74 8.87c-.12.21-.08.47.12.61l2.03 1.58c-.05.3-.09.63-.09.94s.02.64.07.94l-2.03 1.58c-.18.14-.23.41-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61l-2.01-1.58zM12 15.6c-1.98 0-3.6-1.62-3.6-3.6s1.62-3.6 3.6-3.6s3.6 1.62 3.6 3.6s-1.62 3.6-3.6 3.6z"/></svg>
                        <span>CONFIG</span>
                    </button>
                    <button id="btn-about" class="menu-btn grid-btn" title="About">
                        <svg class="btn-icon" viewBox="0 0 24 24"><path fill="currentColor" d="M11 18h2v-6h-2v6zm1-8c.55 0 1-.45 1-1s-.45-1-1-1s-1 .45-1 1s.45 1 1 1zm0-8C6.48 2 2 6.48 2 12s4.48 10 10 10s10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8s8 3.59 8 8s-3.59 8-8 8z"/></svg>
                        <span>ABOUT</span>
                    </button>
                </div>
            </div>

            <!-- Footer Stats Quick view -->
            <div class="home-stats-footer">
                <div class="stat-bubble">
                    <span class="bubble-label">HIGH SCORE</span>
                    <span class="bubble-val" id="home-highscore">000000</span>
                </div>
                <div class="stat-bubble">
                    <span class="bubble-label">TOTAL XP</span>
                    <span class="bubble-val" id="home-xp">0 XP</span>
                </div>
                <div class="stat-bubble">
                    <span class="bubble-label">COINS</span>
                    <span class="bubble-val" id="home-coins">0</span>
                </div>
            </div>
        </section>

<!-- ================= SECURITY LOBBY (MAP SCREEN) ================= -->
        <section id="lobby-screen" class="screen">
            <!-- Game HUD (Floating Panel) -->
            <header class="game-hud">
                <div class="hud-item user-info">
                    <span class="label">LEVEL</span>
                    <span class="value" id="hud-level-val">1</span>
                </div>
                <div class="hud-item score-info">
                    <span class="label">SCORE</span>
                    <span class="value" id="hud-score-val">0000</span>
                </div>
                <div class="hud-item combo-info">
                    <span class="label">COMBO</span>
                    <span class="value cyan-text" id="hud-combo-val">x1</span>
                </div>
                <div class="hud-item lives-info">
                    <span class="label">ENERGY</span>
                    <div class="hearts-container" id="hud-hearts">
                        <span class="heart active">&hearts;</span>
                        <span class="heart active">&hearts;</span>
                        <span class="heart active">&hearts;</span>
                    </div>
                </div>
                <div class="hud-item time-info">
                    <span class="label">TIME LIMIT</span>
                    <span class="value danger-text" id="hud-timer-val">00:00</span>
                </div>
                <div class="hud-item keys-info">
                    <span class="label">KEYS COLLECTED</span>
                    <div class="keys-inventory">
                        <div class="key-slot" id="inventory-phys-key" title="Physics Key">
                            <svg viewBox="0 0 24 24" class="key-svg"><path fill="currentColor" d="M12.65 10C11.83 7.67 9.61 6 7 6c-3.31 0-6 2.69-6 6s2.69 6 6 6c2.61 0 4.83-1.67 5.65-4H17v4h4v-4h2v-4H12.65zM7 14c-1.1 0-2-.9-2-2s.9-2 2-2s2 .9 2 2s-.9 2-2 2z"/></svg>
                        </div>
                        <div class="key-slot" id="inventory-chem-key" title="Chemistry Key">
                            <svg viewBox="0 0 24 24" class="key-svg"><path fill="currentColor" d="M12.65 10C11.83 7.67 9.61 6 7 6c-3.31 0-6 2.69-6 6s2.69 6 6 6c2.61 0 4.83-1.67 5.65-4H17v4h4v-4h2v-4H12.65zM7 14c-1.1 0-2-.9-2-2s.9-2 2-2s2 .9 2 2s-.9 2-2 2z"/></svg>
                        </div>
                    </div>
                </div>
            </header>

            <!-- Interactive Laboratory Lobby layout -->
            <div class="lobby-layout">
                <div class="lobby-title-panel">
                    <h2>SECURE LABORATORY WING</h2>
                    <p class="subtitle">Select a lab room to bypass security nodes</p>
                </div>

                <div class="doors-container">
                    <!-- Physics Lab Door -->
                    <div class="door-wrapper" id="door-physics">
                        <div class="door-label blue-glow">PHYSICS RESEARCH LAB</div>
                        <div class="lab-door physics-door">
                            <div class="door-panel left-panel"></div>
                            <div class="door-panel right-panel"></div>
                            <div class="door-scanner">
                                <div class="scanner-light"></div>
                                <span class="scanner-text">UNLOCKED: 0%</span>
                            </div>
                        </div>
                        <div class="door-lock-status">
                            <span class="badge physics-badge">PHYSICS KEY NEEDED</span>
                        </div>
                    </div>

<!-- Main Escape Exit Door (Center/Back) -->
                    <div class="door-wrapper escape-door-wrapper" id="door-escape">
                        <div class="door-label gold-glow">MAIN FACILITY EXIT</div>
                        <div class="lab-door exit-door">
                            <div class="door-panel left-panel"></div>
                            <div class="door-panel right-panel"></div>
                            <div class="door-scanner">
                                <div class="scanner-light"></div>
                                <span class="scanner-text">LOCKED</span>
                            </div>
                        </div>
                        <div class="door-lock-status">
                            <span class="badge exit-badge">2 KEYS REQUIRED</span>
                        </div>
                    </div>

                    <!-- Chemistry Lab Door -->
                    <div class="door-wrapper" id="door-chemistry">
                        <div class="door-label green-glow">CHEMISTRY RESEARCH LAB</div>
                        <div class="lab-door chemistry-door">
                            <div class="door-panel left-panel"></div>
                            <div class="door-panel right-panel"></div>
                            <div class="door-scanner">
                                <div class="scanner-light"></div>
                                <span class="scanner-text">UNLOCKED: 0%</span>
                            </div>
                        </div>
                        <div class="door-lock-status">
                            <span class="badge chemistry-badge">CHEMISTRY KEY NEEDED</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Terminal message ticker -->
            <footer class="lobby-terminal">
                <div class="ai-avatar">AI</div>
                <div class="terminal-text-box">
                    <span id="ai-ticker-text">Welcome, scientist. Select the Physics or Chemistry wing to start security override.</span>
                </div>
            </footer>
        </section>


        <!-- ================= LAB WORKSPACE / PUZZLES SCREEN ================= -->
        <section id="puzzle-screen" class="screen">
            <!-- Puzzle HUD -->
            <header class="puzzle-hud">
                <button id="btn-leave-room" class="hud-action-btn">
                    &larr; SECURE CORRIDOR
                </button>
                <div class="puzzle-hud-center">
                    <h2 id="puzzle-room-title">PHYSICS WING</h2>
                </div>
                <div class="puzzle-hud-stats">
                    <div class="phud-stat">SCORE: <span id="puzzle-hud-score">0000</span></div>
                    <div class="phud-stat">TIMER: <span id="puzzle-hud-timer" class="danger-text">00:00</span></div>
                    <div class="phud-stat">COMBO: <span id="puzzle-hud-combo">x1</span></div>
                </div>
            </header>

            <div class="puzzle-layout-container">
                <!-- Left panel: Laboratory Status Console -->
                <aside class="lab-console">
                    <div class="console-header">WING OVERRIDE NODES</div>
                    <div class="puzzle-progress-list" id="puzzle-nodes-list">
                        <!-- Filled in via JS -->
                    </div>
                    <div class="console-logs">
                        <div class="console-log-header">SYSTEM FEEDBACK</div>
                        <div class="console-log-output" id="console-logs-div">
                            <p class="system-log-line text-cyan">[SYSTEM]: Initiate bypass sequence...</p>
                        </div>
                    </div>
                </aside>

<!-- Right panel: Active Puzzle Area -->
                <main class="puzzle-workspace">
                    <!-- Glassmorphism Card containing the interactive puzzle -->
                    <div class="puzzle-card" id="active-puzzle-card">
                        
                        <div class="puzzle-card-header">
                            <div class="puzzle-indicator">
                                <span id="puzzle-index-indicator">NODE 1/8</span>
                                <span id="puzzle-difficulty-indicator" class="diff-tag easy">EASY</span>
                            </div>
                            <h3 id="puzzle-title">Quantum Velocity Calculations</h3>
                        </div>

                        <div class="puzzle-card-body">
                            <!-- Narrative Prompt -->
                            <p class="puzzle-prompt" id="puzzle-prompt-text">
                                A particle starts from rest and accelerates uniformly at 2 m/s² for 5 seconds. What is its final velocity?
                            </p>

                            <!-- Dynamic Puzzle Interactive Workspace (Filled by JavaScript based on puzzle type) -->
                            <div class="interactive-area" id="puzzle-interactive-area">
                                <!-- Placeholders for various types: -->
                                <!-- 1. Multiple Choice / Math Sliders / Drag & Drop slots -->
                            </div>
                        </div>

                        <!-- Card Footer actions -->
                        <div class="puzzle-card-footer">
                            <div id="combo-feedback" class="combo-anim-popup"></div>
                            <button id="btn-submit-puzzle" class="puzzle-btn primary-pulse">
                                SUBMIT FORMULA
                            </button>
                        </div>

                    </div>
                </main>
            </div>
        </section>


        <!-- ================= VICTORY SCREEN ================= -->
        <section id="victory-screen" class="screen">
            <canvas id="victory-canvas"></canvas>
            <div class="victory-container">
                <div class="victory-header">
                    <div class="success-ring"></div>
                    <h1 class="victory-title text-gold">LABORATORY ESCAPED</h1>
                    <p class="victory-subtitle">AI SECURITY GRID DEACTIVATED SUCCESSFULLY</p>
                </div>

<div class="victory-grid">
                    <!-- Left column: Player Final Stats -->
                    <div class="victory-stats-card">
                        <h3>MISSION REPORT</h3>
                        <div class="v-stats-list">
                            <div class="v-stat-row">
                                <span>Final Score:</span>
                                <span id="v-score" class="text-gold">0</span>
                            </div>
                            <div class="v-stat-row">
                                <span>Total Time:</span>
                                <span id="v-time">00:00</span>
                            </div>
                            <div class="v-stat-row">
                                <span>Combo High:</span>
                                <span id="v-combo" class="text-cyan">x1</span>
                            </div>
                            <div class="v-stat-row">
                                <span>Solve Accuracy:</span>
                                <span id="v-accuracy">0%</span>
                            </div>
                            <div class="v-stat-row">
                                <span>XP Earned:</span>
                                <span id="v-xp" class="text-cyan">+0 XP</span>
                            </div>
                            <div class="v-stat-row">
                                <span>Coins Collected:</span>
                                <span id="v-coins" class="text-yellow">+0</span>
                            </div>
                        </div>

                        <!-- Rating Stars -->
                        <div class="victory-rating">
                            <span class="rating-label">RATING</span>
                            <div class="stars-row" id="victory-stars">
                                <span class="star active">&starf;</span>
                                <span class="star active">&starf;</span>
                                <span class="star">&starf;</span>
                            </div>
                            <span class="rating-rank" id="victory-rank">SENIOR RESEARCHER</span>
                        </div>
                    </div>

                    <!-- Right column: Unlocked Badges & Leaderboard -->
                    <div class="victory-rewards-card">
                        <h3>BADGES UNLOCKED</h3>
                        <div class="unlocked-badges-container" id="victory-badges-container">
                            <!-- Populated dynamically -->
                        </div>

                        <div class="leaderboard-preview-container">
                            <h3>LEADERBOARD OVERRIDE</h3>
                            <table class="leaderboard-table small-table">
                                <thead>
                                    <tr>
                                        <th>RANK</th>
                                        <th>SCIENTIST</th>
                                        <th>SCORE</th>
                                    </tr>
                                </thead>
                                <tbody id="victory-leaderboard-tbody">
                                    <!-- Populated dynamically -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <div class="victory-actions">
                    <button id="btn-victory-home" class="menu-btn primary">
                        RETURN TO HQ
                    </button>
                </div>
            </div>
        </section>

    </div>


    <!-- ================= MODALS ================= -->

<!-- Modal Backdrop -->
    <div class="modal-overlay" id="modal-container">
        
        <!-- DIFFICULTY SELECTION MODAL -->
        <div class="modal-card" id="modal-difficulty">
            <button class="modal-close">&times;</button>
            <h2 class="modal-title blue-text">DIFFICULTY PRESETS</h2>
            <p class="modal-desc">Select security system restriction levels. Higher values decrease terminal countdown speed.</p>
            <div class="difficulty-options">
                <button class="diff-option-btn active" data-diff="easy">
                    <div class="opt-header">EASY (LEVEL 1)</div>
                    <div class="opt-desc">Infinite lives. Generous timer. Basic science concepts. (1.0x Score)</div>
                </button>
                <button class="diff-option-btn" data-diff="medium">
                    <div class="opt-header">MEDIUM (LEVEL 2)</div>
                    <div class="opt-desc">3 lives. Moderate timer. High school equations. (1.5x Score)</div>
                </button>
                <button class="diff-option-btn" data-diff="hard">
                    <div class="opt-header">HARD (LEVEL 3)</div>
                    <div class="opt-desc">3 lives. Fast countdown. Advanced calculations. (2.0x Score)</div>
                </button>
                <button class="diff-option-btn" data-diff="expert">
                    <div class="opt-header">EXPERT (LEVEL 4)</div>
                    <div class="opt-desc">1 life. Ultra fast timer. Complex formulas & graphs. (3.0x Score)</div>
                </button>
            </div>
            <button id="btn-save-diff" class="menu-btn primary">APPLY PROTOCOL</button>
        </div>

        <!-- LEADERBOARD MODAL -->
        <div class="modal-card" id="modal-leaderboard">
            <button class="modal-close">&times;</button>
            <h2 class="modal-title blue-text">FACILITY LEADERBOARD</h2>
            <div class="leaderboard-tabs">
                <button class="tab-btn active" data-tab="alltime">ALL-TIME OVERRIDE</button>
                <button class="tab-btn" data-tab="difficulty">BY DIFFICULTY</button>
            </div>
            <div class="modal-scrollable">
                <table class="leaderboard-table">
                    <thead>
                        <tr>
                            <th>RANK</th>
                            <th>SCIENTIST</th>
                            <th>DIFFICULTY</th>
                            <th>XP EARNED</th>
                            <th>SCORE</th>
                        </tr>
                    </thead>
                    <tbody id="leaderboard-tbody">
                        <!-- Populated by JS -->
                    </tbody>
                </table>
            </div>
        </div>

        <!-- ACHIEVEMENTS MODAL -->
        <div class="modal-card" id="modal-achievements">
            <button class="modal-close">&times;</button>
            <h2 class="modal-title green-text">RESEARCH BADGES</h2>
            <div class="modal-scrollable">
                <div class="badges-grid" id="badges-grid-list">
                    <!-- Populated by JS -->
                </div>
            </div>
        </div>

        <!-- SETTINGS MODAL -->
        <div class="modal-card" id="modal-settings">
            <button class="modal-close">&times;</button>
            <h2 class="modal-title cyan-text">LAB CONFIGURATION</h2>
            
            <div class="settings-form">
                <div class="setting-item">
                    <div class="setting-text">
                        <label>STERILE LIGHT MODE</label>
                        <p class="setting-hint">Toggle between Neon Dark Corridor and Clean Light Room aesthetics.</p>
                    </div>
                    <label class="switch">
                        <input type="checkbox" id="setting-theme-toggle">
                        <span class="slider-round"></span>
                    </label>
                </div>

<div class="setting-item">
                    <div class="setting-text">
                        <label>SYNTH MUSIC & AUDIO</label>
                        <p class="setting-hint">Enable custom Web Audio synthesizer soundtrack and sound triggers.</p>
                    </div>
                    <label class="switch">
                        <input type="checkbox" id="setting-audio-toggle" checked>
                        <span class="slider-round"></span>
                    </label>
                </div>

                <div class="setting-item reset-danger-zone">
                    <div class="setting-text">
                        <label class="danger-text">RESET SECURITY PROGRESS</label>
                        <p class="setting-hint">Erase locally saved coins, score, unlocks and badges. Permanent action.</p>
                    </div>
                    <button id="btn-reset-data" class="action-btn-danger">RESET SYSTEM</button>
                </div>
            </div>
        </div>

        <!-- ABOUT MODAL -->
        <div class="modal-card" id="modal-about">
            <button class="modal-close">&times;</button>
            <h2 class="modal-title blue-text">ABOUT FAZEE SCIENCE QUEST</h2>
            <div class="about-content">
                <p><strong>Fazee Science Quest</strong> is an educational science escape room simulation built on top-tier HTML5 visual styles. Players bypass emergency lockdowns inside a secret facility by applying core principles of physics and chemistry.</p>
                
                <h4>OPERATIONAL ROOM DETAILS:</h4>
                <ul>
                    <li><strong>Physics Room:</strong> Formula Identification, SI unit conversions, kinematics equations, Newton's Laws, circuit assembly, wave properties, and graph slope/displacement interpretation.</li>
                    <li><strong>Chemistry Room:</strong> Reaction equation balancing, chemical naming/symbols matching, periodic table trends, pH ranges, lab gear identifiers, molar mass calculations, and molecular layout construction.</li>
                </ul>

                <h4>SYSTEM SPECIFICATIONS:</h4>
                <p>Built with Pure Vanilla HTML5 Canvas, Web Audio API DSP synthesis, CSS Glassmorphism effects, and local storage variables persistence.</p>
                
                <p class="about-footer">&copy; 2026 Advanced Security Division. Unauthorized entry is strictly audited.</p>
            </div>
        </div>

        <!-- DAILY CHALLENGE MODAL -->
        <div class="modal-card" id="modal-daily">
            <button class="modal-close">&times;</button>
            <h2 class="modal-title text-gold">DAILY PROTOCOL</h2>
            <p class="modal-desc" id="daily-status-desc">A special security bypass node is generated every 24 hours. Solve it for triple points and a bonus of 500 Lab Coins!</p>
            
            <div class="daily-box-content" id="daily-puzzle-box">
                <!-- Loaded dynamically by JS -->
            </div>
            
            <div class="daily-actions">
                <button id="btn-play-daily" class="menu-btn primary">
                    INFILTRATE NODE
                </button>
            </div>
        </div>

    </div>

    <!-- UI Audio Context unlock prompt (Needed for browser security policies) -->
    <div id="audio-click-consent" class="consent-floating-prompt hidden">
        <span>Click anywhere to activate AI synthesizer audio.</span>
    </div>

    <!-- Script Entry -->
    <script src="script.js"></script>
</body>
</html>
