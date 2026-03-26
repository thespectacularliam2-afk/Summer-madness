# Summer-madness
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Ultimate Pro Hockey Bracket 2026</title>
    <style>
        :root { --bg: #0b0e14; --line: #30363d; --accent: #e94560; --win: #238636; --text: #c9d1d9; }
        body { font-family: 'Segoe UI', sans-serif; background: var(--bg); color: var(--text); margin: 0; overflow-x: hidden; }
        
        /* Header & Stats */
        .header { sticky top: 0; background: #161b22; padding: 20px; text-align: center; border-bottom: 1px solid var(--line); z-index: 100; }
        .stats { display: flex; justify-content: center; gap: 20px; margin-top: 10px; font-weight: bold; color: var(--accent); }

        /* The Bracket Engine */
        .bracket-wrapper { display: flex; padding: 40px; gap: 40px; overflow-x: auto; min-height: 90vh; align-items: flex-start; }
        .round { display: flex; flex-direction: column; justify-content: space-around; min-width: 220px; }
        
        .matchup { position: relative; display: flex; flex-direction: column; background: #161b22; border: 1px solid var(--line); border-radius: 4px; margin: 10px 0; transition: 0.2s; cursor: pointer; }
        .matchup:hover { border-color: var(--accent); }
        .slot { padding: 8px 12px; display: flex; justify-content: space-between; font-size: 0.85em; }
        .slot:first-child { border-bottom: 1px solid var(--line); }
        .slot.winner { background: #23863633; color: #4ecca3; font-weight: bold; }
        
        .seed { color: #8b949e; width: 20px; display: inline-block; font-size: 0.8em; }
        .lg { font-size: 0.7em; background: #0d1117; padding: 2px 4px; border-radius: 3px; }

        /* Connectors */
        .matchup::after { content: ""; position: absolute; right: -40px; top: 50%; width: 40px; height: 1px; background: var(--line); }
        .round:last-child .matchup::after { display: none; }

        button { background: var(--accent); color: white; border: none; padding: 10px 20px; border-radius: 4px; cursor: pointer; font-weight: bold; margin: 5px; }
    </style>
