# Cricto-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cricket Live Score - Hindi Motion League</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <!-- Header -->
        <header class="header">
            <h1>🏏 Hindi Motion League</h1>
            <p class="tournament-info">Live Cricket Scorecard</p>
        </header>

        <!-- Live Match Section -->
        <section class="match-section">
            <div class="match-header">
                <h2>Live Match</h2>
                <span class="live-indicator">● LIVE</span>
            </div>

            <div class="match-container">
                <div class="teams-info">
                    <div class="team team-a">
                        <img src="https://via.placeholder.com/80?text=Team+A" alt="Team A" class="team-logo">
                        <h3>Team A</h3>
                        <p class="team-status">Batting</p>
                    </div>

                    <div class="match-details">
                        <div class="score-display">
                            <div class="score">
                                <span class="runs">245</span>
                                <span class="slash">/</span>
                                <span class="wickets">6</span>
                            </div>
                            <p class="overs">(35.2 Overs)</p>
                        </div>
                    </div>

                    <div class="team team-b">
                        <img src="https://via.placeholder.com/80?text=Team+B" alt="Team B" class="team-logo">
                        <h3>Team B</h3>
                        <p class="team-status">Fielding</p>
                    </div>
                </div>

                <!-- Current Status -->
                <div class="current-status">
                    <p><strong>Status:</strong> <span id="match-status">Team A batting, Inning 1</span></p>
                    <p><strong>Run Rate:</strong> <span id="run-rate">6.95</span> RPO</p>
                </div>
            </div>
        </section>

        <!-- Batsman Stats -->
        <section class="stats-section">
            <div class="section-header">
                <h2>🏏 Batsman Stats</h2>
            </div>
            <div class="stats-container">
                <div class="player-stat">
                    <div class="player-info">
                        <p class="player-name">Virat Kohli</p>
                        <span class="player-role">Striker</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">87</span>
                        <span class="stat-label">Runs</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">95</span>
                        <span class="stat-label">Balls</span>
                    </div>
                </div>

                <div class="player-stat">
                    <div class="player-info">
                        <p class="player-name">Rohit Sharma</p>
                        <span class="player-role">Non-Striker</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">62</span>
                        <span class="stat-label">Runs</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">58</span>
                        <span class="stat-label">Balls</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Bowler Stats -->
        <section class="stats-section">
            <div class="section-header">
                <h2>🎳 Bowler Stats</h2>
            </div>
            <div class="stats-container">
                <div class="player-stat bowler">
                    <div class="player-info">
                        <p class="player-name">Jasprit Bumrah</p>
                        <span class="player-role">Current Bowler</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">2</span>
                        <span class="stat-label">Wickets</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">28</span>
                        <span class="stat-label">Runs</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">7.2</span>
                        <span class="stat-label">Overs</span>
                    </div>
                </div>

                <div class="player-stat bowler">
                    <div class="player-info">
                        <p class="player-name">Mohammed Shami</p>
                        <span class="player-role">Previous Bowler</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">1</span>
                        <span class="stat-label">Wickets</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">35</span>
                        <span class="stat-label">Runs</span>
                    </div>
                    <div class="player-stats">
                        <span class="stat-value">8</span>
                        <span class="stat-label">Overs</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Highlights Section -->
        <section class="highlights-section">
            <div class="section-header">
                <h2>✨ Match Highlights</h2>
            </div>
            <div class="highlights-list">
                <div class="highlight-item sixer">
                    <span class="highlight-icon">6️⃣</span>
                    <div class="highlight-content">
                        <p class="highlight-text">Virat Kohli hits a massive <strong>SIX</strong>!</p>
                        <p class="highlight-time">2 mins ago</p>
                    </div>
                </div>

                <div class="highlight-item boundary">
                    <span class="highlight-icon">4️⃣</span>
                    <div class="highlight-content">
                        <p class="highlight-text">Rohit Sharma drives for a <strong>FOUR</strong>!</p>
                        <p class="highlight-time">5 mins ago</p>
                    </div>
                </div>

                <div class="highlight-item wicket">
                    <span class="highlight-icon">💀</span>
                    <div class="highlight-content">
                        <p class="highlight-text"><strong>WICKET!</strong> KL Rahul caught by slips</p>
                        <p class="highlight-time">10 mins ago</p>
                    </div>
                </div>

                <div class="highlight-item boundary">
                    <span class="highlight-icon">4️⃣</span>
                    <div class="highlight-content">
                        <p class="highlight-text">Virat Kohli plays a textbook <strong>FOUR</strong></p>
                        <p class="highlight-time">15 mins ago</p>
                    </div>
                </div>

                <div class="highlight-item sixer">
                    <span class="highlight-icon">6️⃣</span>
                    <div class="highlight-content">
                        <p class="highlight-text">Rohit Sharma smashes a <strong>SIX</strong> over mid-wicket</p>
                        <p class="highlight-time">20 mins ago</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer class="footer">
            <p>&copy; 2026 Hindi Motion League. All rights reserved.</p>
        </footer>
    </div>

    <script src="script.js"></script>
</body>
</html>
