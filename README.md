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
</head>
<body>

<div class="header">
    <h1>🏆 Ultimate Pro Hockey 64-Team Challenge</h1>
    <div class="stats">
        <span>Score: <span id="pts">0</span></span> | 
        <span>Accuracy: <span id="acc">0%</span></span> | 
        <span>Status: <span id="status">Perfect</span></span>
    </div>
    <button onclick="simulateUpsets()">Simulate Upsets</button>
    <button onclick="save()">Save Bracket</button>
</div>

<div class="bracket-wrapper" id="bracket">
    </div>

<script>
// --- LEAGUE DATA ---
const nhl = ["Avalanche", "Stars", "Hurricanes", "Sabres", "Lightning", "Wild", "Canadiens", "Bruins", "Blue Jackets", "Penguins", "Islanders", "Senators", "Red Wings", "Utah HC", "Flyers", "Capitals", "Devils", "Predators", "Oilers", "Golden Knights", "Kings", "Kraken", "Blues", "Sharks", "Blackhawks", "Panthers", "Jets", "Maple Leafs", "Ducks", "Flames", "Canucks", "Rangers"];
const ahl = ["Providence", "Grand Rapids", "Wilkes-Barre", "Charlotte", "Ontario", "Laval", "Syracuse", "Cleveland", "Marlies", "Texas Stars", "Coachella", "Henderson", "Bakersfield", "Wolves", "Manitoba", "Milwaukee"];
const echl = ["K-City", "Toledo", "Wheeling", "South Carolina", "Atlanta", "Maine", "Adirondack", "Florida", "Idaho", "Allen", "Reading", "Tahoe"];
const sphl = ["Peoria", "Roanoke", "Evansville", "Pensacola"];

// Create the 64-team seed list
let r1Teams = [];
// Logic: 1-8 (NHL), 9-12 (AHL), 13-15 (ECHL), 16 (SPHL)
for(let i=0; i<32; i++) {
    // Pairing high seeds vs low seeds for Round 1
    const s1 = (i < 16) ? (i % 8) + 1 : (32 - i);
    const s2 = 17 - s1;
    r1Teams.push({ name: getTeamBySeed(s1, i), seed: s1 });
    r1Teams.push({ name: getTeamBySeed(s2, i), seed: s2 });
}

function getTeamBySeed(s, idx) {
    if (s <= 8) return nhl[idx % 32];
    if (s <= 12) return ahl[idx % 16];
    if (s <= 15) return echl[idx % 12];
    return sphl[idx % 4];
}

let picks = {};

function render() {
    const container = document.getElementById('bracket');
    container.innerHTML = "";
    
    let currentRoundTeams = [...r1Teams];
    for (let r = 1; r <= 6; r++) {
        const roundDiv = document.createElement('div');
        roundDiv.className = "round";
        roundDiv.innerHTML = `<h3>Round ${r}</h3>`;
        
        let nextRoundTeams = [];
        for (let i = 0; i < currentRoundTeams.length; i += 2) {
            const t1 = currentRoundTeams[i];
            const t2 = currentRoundTeams[i+1];
            const matchId = `r${r}m${i/2}`;
            const winnerName = picks[matchId];
            
            const matchEl = document.createElement('div');
            matchEl.className = "matchup";
            matchEl.innerHTML = `
                <div class="slot ${winnerName === t1.name ? 'winner' : ''}" onclick="makePick('${matchId}', '${t1.name}')">
                    <span class="seed">${t1.seed}</span> ${t1.name}
                </div>
                <div class="slot ${winnerName === t2.name ? 'winner' : ''}" onclick="makePick('${matchId}', '${t2.name}')">
                    <span class="seed">${t2.seed}</span> ${t2.name}
                </div>
            `;
            roundDiv.appendChild(matchEl);
            
            if (winnerName) {
                const winnerObj = (winnerName === t1.name) ? t1 : t2;
                nextRoundTeams.push(winnerObj);
            } else {
                nextRoundTeams.push({ name: "???", seed: "" });
            }
        }
        container.appendChild(roundDiv);
        currentRoundTeams = nextRoundTeams;
        if (currentRoundTeams.length < 2 && r < 6) break;
    }
}

function makePick(id, name) {
    picks[id] = name;
    render();
}

function simulateUpsets() {
    // 20% chance of a "major upset" (SPHL/ECHL beating NHL)
    // 40% chance of a "minor upset" (AHL beating NHL)
    // Runs through Round 1
    for(let i=0; i<32; i++) {
        const matchId = `r1m${i}`;
        const chance = Math.random();
        picks[matchId] = (chance > 0.7) ? r1Teams[i*2+1].name : r1Teams[i*2].name;
    }
    render();
}

function save() {
    localStorage.setItem('hockey_bracket_2026', JSON.stringify(picks));
    alert("Bracket progress saved!");
}

render();
</script>
</body>
</html>
