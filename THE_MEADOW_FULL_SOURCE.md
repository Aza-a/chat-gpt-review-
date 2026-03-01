# The Meadow Where Secrets Bloom — Full Project Source Code

> **Save this file.** Upload it to any AI assistant in the future and say "rebuild this project" or "make changes to this game" and it will have everything it needs.

---

## Project Structure

```
the-meadow-game/
├── index.html          ← Main HTML
├── styles.css          ← All styles (fairytale theme)
├── js/
│   ├── systems.js      ← GameState, BondSystem, AchievementSystem
│   ├── engine.js       ← Core loop, particles, interactions, transitions
│   ├── renderer.js     ← Parallax, lighting, bloom, water reflections
│   ├── entities.js     ← Rune (player), Aza (companion), AnimalNPC
│   ├── dialogue.js     ← Typewriter, choices, monologue, replay
│   ├── audio.js        ← Web Audio API procedural soundtrack
│   ├── scenes.js       ← Prologue, Act1 Burrow, Act2 Pond, Act3 Turtle
│   ├── scenes_ext.js   ← Act4 Bird, HillScene, MeadowScene
│   └── main.js         ← Bootstrap, game loop, UI, save/load
├── rune.png            ← Player sprite
├── aza.png             ← Companion sprite
├── bunny.png           ← Quest 1 animal
├── squirrel.png        ← Quest 2 animal
├── turtle.png          ← Quest 3 animal
└── bird.png            ← Quest 4 animal
```

**Note:** Sprite images (`.png` files) are not included in this text file. They must be generated or provided separately.

---

## How to Run

1. Place all files in the structure above.
2. Serve with any local web server (VS Code Live Server, `python -m http.server`, etc.)
3. Open `index.html` in browser.
4. Controls: **WASD** move, **SPACE** jump, **E** interact, **ESC** pause.

---

## Game Flow

**Prologue** → Walk right, find glowing bush, press E → meet Aza
**Act 1 (Burrow)** → Collect 5 branches + push 3 rocks → mud comedy + "Gentle Hands" achievement
**Act 2 (Pond)** → Wade through pond, collect 6 acorns → squirrel dialogue
**Act 3 (Shadow Forest)** → Stand still near frightened turtle → fear meter drops to 0 → "Heart That Rebuilds"
**Act 4 (Broken Nest)** → Collect 5 feathers, rebuild nest, choose dialogue → bird flies → "Wings of Courage"
**Hill** → Walk to peak → Aza's speech → transformation cutscene (slow-mo + pink flash)
**Meadow** → Birthday reveal, layered animal dialogue, bond-dependent romantic line at ≥75 bond, free roam → credits + replay unlock

---

## Systems Summary

| System | Details |
|--------|---------|
| **GameState** | Centralized: bond, stamina, achievements, flags. localStorage persistence. |
| **Bond** | 0–100, starts 10. +10/quest, +5/choice. Sparkle burst at 75. Romantic dialogue ≥75. |
| **Stamina** | 100 max, drains 2/sec lifting, regens 1/sec idle. Aza restores 15, 15s cooldown. |
| **Fear** | Act 3: 100→0. Decreases near turtle while still. Increases moving away. |
| **Achievements** | 3: Gentle Hands, Heart That Rebuilds, Wings of Courage. Popup + particles. |
| **Dialogue** | Typewriter, choices, internal monologue, portraits, replay variations. |
| **Audio** | Procedural: piano→harp→strings→swell. Wind, water, sparkle. 800ms crossfade. |
| **Particles** | 150 cap, object pooled. 3 layers: bg, char, event. |
| **Replay** | Unlocks after first completion. `replayText`/`replayOnly` dialogue fields. |

---

## FILE: index.html

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Meadow Where Secrets Bloom</title>
    <meta name="description"
        content="A gentle fairytale about kindness, connection, and the courage to believe you matter.">
    <link rel="stylesheet" href="styles.css">
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&display=swap"
        rel="stylesheet">
</head>

<body>
    <div id="game-container">
        <canvas id="game-canvas"></canvas>

        <div id="ui-layer">
            <!-- Stamina Bar -->
            <div id="stamina-bar-container" style="display: none;">
                <div id="stamina-bar"></div>
                <div id="stamina-label">Stamina</div>
            </div>

            <!-- Bond Meter -->
            <div id="bond-meter-container">
                <div id="bond-meter"></div>
                <div id="bond-label">♥ Bond</div>
            </div>

            <!-- Fear Meter -->
            <div id="fear-meter-container" style="display: none;">
                <div id="fear-meter"></div>
            </div>

            <!-- Dialogue Box -->
            <div id="dialogue-box" style="display: none;">
                <div id="portrait-left" class="portrait"></div>
                <div id="dialogue-content">
                    <p id="speaker-name"></p>
                    <p id="dialogue-text"></p>
                </div>
                <div id="portrait-right" class="portrait"></div>
                <div id="continue-indicator">▼</div>
            </div>

            <!-- Dialogue Choices -->
            <div id="dialogue-choices" style="display: none;"></div>

            <!-- Tutorial Overlay -->
            <div id="tutorial-overlay" style="display: none;">
                <div class="tutorial-content">
                    <p><span class="key">WASD</span> Move</p>
                    <p><span class="key">SPACE</span> Jump</p>
                    <p><span class="key">E</span> Interact</p>
                </div>
            </div>

            <!-- Achievement Popup -->
            <div id="achievement-popup">
                <span class="achievement-icon">★</span>
                <span class="achievement-title"></span>
            </div>

            <!-- Main Menu -->
            <div id="main-menu">
                <h1>The Meadow Where Secrets Bloom</h1>
                <p class="subtitle">Even small hands can build something strong.</p>
                <button id="start-btn">Begin Journey</button>
                <p id="replay-hint"
                    style="display: none; margin-top: 1rem; color: #d8bfd8; font-style: italic; font-size: 0.9rem;">✦
                    Replay mode available</p>
            </div>

            <!-- Pause Menu -->
            <div id="pause-menu" style="display: none;">
                <h2>Paused</h2>
                <div id="achievement-list"></div>
                <button id="resume-btn">Resume</button>
                <button id="save-quit-btn">Save & Quit</button>
            </div>
        </div>
    </div>

    <!-- Scripts (order matters) -->
    <script src="js/systems.js"></script>
    <script src="js/engine.js"></script>
    <script src="js/renderer.js"></script>
    <script src="js/entities.js"></script>
    <script src="js/dialogue.js"></script>
    <script src="js/audio.js"></script>
    <script src="js/scenes.js"></script>
    <script src="js/scenes_ext.js"></script>
    <script src="js/main.js"></script>
</body>

</html>
```

---

## FILE: styles.css

```css
/* =============================================
   The Meadow Where Secrets Bloom — Styles
   Light Romantic Fairytale Theme
   ============================================= */

@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&display=swap');

:root {
    --pink-soft: #ffd1dc;
    --pink-accent: #f6a8d7;
    --pink-deep: #c87dab;
    --thistle: #d8bfd8;
    --gold: #ffd700;
    --dark-bg: #1a1a24;
    --panel-bg: rgba(20, 15, 25, 0.88);
    --text-light: #eaeaea;
    --font-main: 'Cormorant Garamond', Georgia, serif;
}

body, html {
    margin: 0; padding: 0;
    width: 100vw; height: 100vh;
    overflow: hidden;
    background-color: var(--dark-bg);
    font-family: var(--font-main);
    color: #fff;
}

#game-container {
    position: relative;
    width: 100vw; height: 100vh;
    display: flex;
    justify-content: center; align-items: center;
}

#game-canvas {
    background-color: #2b2b3a;
    box-shadow: 0 0 30px rgba(246, 168, 215, 0.15);
    z-index: 1;
}

#ui-layer {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 10;
}

#main-menu {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: linear-gradient(135deg, rgba(25, 15, 30, 0.97) 0%, rgba(40, 25, 45, 0.97) 100%);
    display: flex;
    flex-direction: column;
    justify-content: center; align-items: center;
    pointer-events: auto;
    z-index: 100;
    transition: opacity 1.5s ease;
}

#main-menu h1 {
    font-size: 3.5rem;
    color: var(--pink-soft);
    text-shadow: 0 0 20px rgba(246, 168, 215, 0.4), 0 0 60px rgba(246, 168, 215, 0.15);
    margin-bottom: 0.5rem;
    font-weight: 400;
    text-align: center;
    letter-spacing: 0.05em;
}

.subtitle {
    font-size: 1.15rem;
    color: var(--thistle);
    font-style: italic;
    margin-bottom: 3rem;
    opacity: 0.8;
}

#start-btn {
    padding: 14px 45px;
    font-size: 1.4rem;
    background: transparent;
    color: var(--pink-soft);
    border: 1.5px solid rgba(255, 209, 220, 0.5);
    border-radius: 30px;
    cursor: pointer;
    font-family: var(--font-main);
    transition: all 0.4s ease;
    outline: none;
    letter-spacing: 0.05em;
}

#start-btn:hover {
    background: rgba(246, 168, 215, 0.15);
    box-shadow: 0 0 25px rgba(246, 168, 215, 0.3);
    border-color: var(--pink-accent);
    transform: scale(1.05);
}

#dialogue-box {
    position: absolute;
    bottom: 5%; left: 50%;
    transform: translateX(-50%);
    width: 82%; max-width: 820px; min-height: 130px;
    background: var(--panel-bg);
    border: 1px solid rgba(246, 168, 215, 0.2);
    border-radius: 12px;
    display: flex; align-items: center;
    padding: 20px 24px;
    box-sizing: border-box;
    box-shadow: 0 8px 30px rgba(0, 0, 0, 0.5), inset 0 1px 0 rgba(255, 255, 255, 0.03);
    pointer-events: auto;
    transition: opacity 0.3s ease;
    backdrop-filter: blur(8px);
}

.portrait {
    width: 90px; height: 90px;
    border-radius: 50%;
    background-color: #333;
    flex-shrink: 0;
    display: none;
    background-size: cover;
    background-position: center top;
    border: 2px solid rgba(246, 168, 215, 0.3);
    box-shadow: 0 0 15px rgba(246, 168, 215, 0.15);
}

#portrait-left { margin-right: 20px; }
#portrait-right { margin-left: 20px; }

#dialogue-content {
    flex-grow: 1;
    display: flex; flex-direction: column;
    justify-content: flex-start;
}

#speaker-name {
    margin: 0 0 8px 0;
    font-size: 1.15rem;
    color: var(--pink-soft);
    font-weight: 600;
    letter-spacing: 0.03em;
}

#dialogue-text {
    margin: 0;
    font-size: 1.05rem;
    line-height: 1.6;
    color: var(--text-light);
}

#continue-indicator {
    position: absolute;
    bottom: 12px; right: 22px;
    font-size: 1rem;
    color: var(--pink-accent);
    animation: bounce 1.2s infinite ease-in-out;
    display: none;
    opacity: 0.7;
}

@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-4px); }
}

#dialogue-choices {
    position: absolute;
    bottom: 22%; left: 50%;
    transform: translateX(-50%);
    display: flex; flex-direction: column;
    gap: 10px;
    pointer-events: auto;
    z-index: 20;
    width: 70%; max-width: 600px;
}

.dialogue-choice-btn {
    padding: 12px 20px;
    font-size: 1rem;
    font-family: var(--font-main);
    background: rgba(30, 20, 35, 0.9);
    color: var(--pink-soft);
    border: 1px solid rgba(246, 168, 215, 0.25);
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s ease;
    text-align: left;
    backdrop-filter: blur(4px);
}

.dialogue-choice-btn:hover {
    background: rgba(246, 168, 215, 0.12);
    border-color: var(--pink-accent);
    box-shadow: 0 0 15px rgba(246, 168, 215, 0.2);
    transform: translateX(5px);
}

#stamina-bar-container {
    position: absolute;
    bottom: 20px; left: 20px;
    width: 180px; height: 10px;
    background: rgba(0, 0, 0, 0.4);
    border: 1px solid rgba(246, 168, 215, 0.15);
    border-radius: 10px;
    overflow: hidden;
    transition: opacity 0.6s ease;
    pointer-events: none;
}

#stamina-bar {
    width: 100%; height: 100%;
    background: linear-gradient(90deg, var(--pink-soft), var(--pink-accent));
    transition: width 0.2s ease;
    border-radius: 10px;
}

#stamina-label {
    position: absolute;
    top: -16px; left: 0;
    font-size: 0.65rem;
    color: var(--thistle);
    opacity: 0.6;
    text-transform: uppercase;
    letter-spacing: 0.1em;
}

#bond-meter-container {
    position: absolute;
    bottom: 20px; right: 20px;
    width: 140px; height: 8px;
    background: rgba(0, 0, 0, 0.4);
    border: 1px solid rgba(246, 168, 215, 0.15);
    border-radius: 10px;
    overflow: hidden;
    pointer-events: none;
}

#bond-meter {
    width: 10%; height: 100%;
    background: linear-gradient(90deg, var(--pink-accent), #ff69b4);
    transition: width 0.5s ease;
    border-radius: 10px;
    box-shadow: 0 0 8px rgba(246, 168, 215, 0.4);
}

#bond-label {
    position: absolute;
    top: -16px; right: 0;
    font-size: 0.65rem;
    color: var(--pink-accent);
    opacity: 0.7;
    letter-spacing: 0.08em;
}

#fear-meter-container {
    position: absolute;
    top: 20px; right: 20px;
    width: 180px; height: 10px;
    background: rgba(0, 0, 0, 0.4);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 10px;
    overflow: hidden;
    pointer-events: none;
}

#fear-meter {
    width: 50%; height: 100%;
    background: linear-gradient(90deg, #87CEFA, #4682B4);
    transition: width 0.3s ease;
    border-radius: 10px;
}

#tutorial-overlay {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    display: flex;
    justify-content: center; align-items: center;
    background: rgba(0, 0, 0, 0.3);
    transition: opacity 0.5s ease;
    pointer-events: none;
    z-index: 50;
}

.tutorial-content {
    text-align: center;
    padding: 30px 50px;
    background: var(--panel-bg);
    border-radius: 15px;
    border: 1px solid rgba(246, 168, 215, 0.2);
    backdrop-filter: blur(10px);
}

.tutorial-content p {
    font-size: 1.2rem;
    margin: 12px 0;
    color: var(--text-light);
}

.key {
    display: inline-block;
    padding: 4px 12px;
    margin-right: 10px;
    background: rgba(246, 168, 215, 0.15);
    border: 1px solid rgba(246, 168, 215, 0.3);
    border-radius: 6px;
    color: var(--pink-soft);
    font-size: 0.9rem;
    letter-spacing: 0.05em;
    min-width: 50px;
    text-align: center;
}

#achievement-popup {
    position: absolute;
    top: -60px; left: 50%;
    transform: translateX(-50%);
    display: flex; align-items: center;
    gap: 10px;
    padding: 12px 24px;
    background: var(--panel-bg);
    border: 1px solid var(--gold);
    border-radius: 25px;
    color: var(--gold);
    font-size: 1rem;
    transition: top 0.5s ease, opacity 0.5s ease;
    opacity: 0;
    pointer-events: none;
    z-index: 200;
    backdrop-filter: blur(8px);
    box-shadow: 0 0 20px rgba(255, 215, 0, 0.2);
}

#achievement-popup.show {
    top: 25px;
    opacity: 1;
}

.achievement-icon {
    font-size: 1.4rem;
    animation: starPulse 1s ease infinite;
}

@keyframes starPulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.2); }
}

#pause-menu {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: rgba(15, 10, 20, 0.92);
    display: flex; flex-direction: column;
    justify-content: center; align-items: center;
    pointer-events: auto;
    z-index: 150;
    backdrop-filter: blur(6px);
}

#pause-menu h2 {
    font-size: 2.2rem;
    color: var(--pink-soft);
    font-weight: 400;
    margin-bottom: 2rem;
    letter-spacing: 0.08em;
}

#achievement-list {
    display: flex; flex-direction: column;
    gap: 12px;
    margin-bottom: 2rem;
    width: 300px;
}

.achievement-item {
    display: flex; align-items: center;
    gap: 10px;
    padding: 10px 16px;
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 8px;
    color: #666;
    font-size: 0.95rem;
    transition: all 0.3s ease;
}

.achievement-item.unlocked {
    color: var(--gold);
    border-color: rgba(255, 215, 0, 0.2);
    background: rgba(255, 215, 0, 0.05);
}

.ach-icon { font-size: 1.2rem; }

.ach-desc {
    font-size: 0.75rem;
    color: var(--thistle);
    opacity: 0.6;
    margin-left: auto;
}

#resume-btn, #save-quit-btn {
    padding: 10px 35px;
    font-size: 1.1rem;
    background: transparent;
    color: var(--pink-soft);
    border: 1px solid rgba(255, 209, 220, 0.3);
    border-radius: 25px;
    cursor: pointer;
    font-family: var(--font-main);
    transition: all 0.3s ease;
    margin: 6px 0;
}

#resume-btn:hover, #save-quit-btn:hover {
    background: rgba(246, 168, 215, 0.1);
    border-color: var(--pink-accent);
    box-shadow: 0 0 15px rgba(246, 168, 215, 0.2);
}

@media (max-width: 768px) {
    #main-menu h1 { font-size: 2rem; }
    .subtitle { font-size: 0.9rem; }
    #start-btn { font-size: 1.1rem; padding: 12px 30px; }
    #dialogue-box { width: 92%; padding: 15px; min-height: 100px; }
    .portrait { width: 60px; height: 60px; }
    #speaker-name { font-size: 1rem; }
    #dialogue-text { font-size: 0.95rem; }
    .tutorial-content { padding: 20px 30px; }
    .tutorial-content p { font-size: 1rem; }
    #dialogue-choices { width: 88%; }
}
```

---

## FILE: js/systems.js

```javascript
/**
 * Game Systems
 * GameState, Bond, Achievement, Save/Load, and Replay systems.
 */

const GameState = {
    currentScene: 'Prologue',
    bond: 10,
    stamina: 100,
    achievements: {
        gentleHands: false,
        heartThatRebuilds: false,
        wingsOfCourage: false
    },
    completedQuests: [],
    firstCompletion: false,
    dialogueFlags: {},
    replayMode: false,
    totalPlayTime: 0,

    save() {
        const data = {
            currentScene: this.currentScene,
            bond: this.bond,
            stamina: this.stamina,
            achievements: { ...this.achievements },
            completedQuests: [...this.completedQuests],
            firstCompletion: this.firstCompletion,
            dialogueFlags: { ...this.dialogueFlags },
            replayMode: this.replayMode,
            totalPlayTime: this.totalPlayTime
        };
        try {
            localStorage.setItem('meadow_save', JSON.stringify(data));
        } catch (e) {
            console.warn('[Save] Failed:', e);
        }
    },

    load() {
        try {
            const raw = localStorage.getItem('meadow_save');
            if (!raw) return false;
            const data = JSON.parse(raw);
            this.currentScene = data.currentScene || 'Prologue';
            this.bond = data.bond ?? 10;
            this.stamina = data.stamina ?? 100;
            this.achievements = data.achievements || { gentleHands: false, heartThatRebuilds: false, wingsOfCourage: false };
            this.completedQuests = data.completedQuests || [];
            this.firstCompletion = data.firstCompletion || false;
            this.dialogueFlags = data.dialogueFlags || {};
            this.replayMode = data.replayMode || false;
            this.totalPlayTime = data.totalPlayTime || 0;
            return true;
        } catch (e) {
            console.warn('[Load] Failed:', e);
            return false;
        }
    },

    reset() {
        this.currentScene = 'Prologue';
        this.bond = 10;
        this.stamina = 100;
        this.achievements = { gentleHands: false, heartThatRebuilds: false, wingsOfCourage: false };
        this.completedQuests = [];
        this.dialogueFlags = {};
    },

    clearAll() {
        localStorage.removeItem('meadow_save');
        this.reset();
        this.firstCompletion = false;
        this.replayMode = false;
    }
};

const BondSystem = {
    pendingGlow: 0,
    passiveTimer: 0,
    passiveCooldown: 3,
    crossedThreshold: false,

    addBond(amount, reason) {
        const old = GameState.bond;
        GameState.bond = Math.min(100, GameState.bond + amount);
        this.pendingGlow = 1.0;
        console.log(`[Bond] +${amount} (${reason}) → ${GameState.bond}`);

        if (old < 75 && GameState.bond >= 75 && !this.crossedThreshold) {
            this.crossedThreshold = true;
            this.triggerThresholdEffect();
        }

        GameState.save();
    },

    updatePassive(dt, runeX, runeY, azaX, azaY, isCalmScene) {
        if (!isCalmScene) return;
        const dist = Math.hypot(runeX - azaX, runeY - azaY);
        if (dist < 80) {
            this.passiveTimer += dt;
            if (this.passiveTimer >= this.passiveCooldown) {
                this.passiveTimer = 0;
                if (GameState.bond < 100) {
                    this.addBond(1, 'proximity to Aza');
                }
            }
        } else {
            this.passiveTimer = 0;
        }
    },

    triggerThresholdEffect() {
        if (window.Engine && window.Engine.particles) {
            window.Engine.particles.burst(
                window.Main.aza.x, window.Main.aza.y,
                20, '#f6a8d7', 'event'
            );
        }
    },

    updateGlow(dt) {
        if (this.pendingGlow > 0) {
            this.pendingGlow = Math.max(0, this.pendingGlow - dt * 0.5);
        }
    }
};

const AchievementSystem = {
    popupQueue: [],
    currentPopup: null,
    popupTimer: 0,
    popupDuration: 3.5,

    unlock(key, title) {
        if (GameState.achievements[key]) return;
        GameState.achievements[key] = true;
        this.popupQueue.push({ key, title });
        console.log(`[Achievement] Unlocked: ${title}`);

        if (window.Engine && window.Engine.particles) {
            window.Engine.particles.burst(
                window.Engine.canvas.width / 2,
                80, 15, '#FFD700', 'event'
            );
        }

        GameState.save();
    },

    update(dt) {
        if (this.currentPopup) {
            this.popupTimer += dt;
            if (this.popupTimer >= this.popupDuration) {
                this.hidePopup();
            }
        } else if (this.popupQueue.length > 0) {
            this.showPopup(this.popupQueue.shift());
        }
    },

    showPopup(achievement) {
        this.currentPopup = achievement;
        this.popupTimer = 0;
        const el = document.getElementById('achievement-popup');
        if (el) {
            el.querySelector('.achievement-title').textContent = achievement.title;
            el.classList.add('show');
        }
    },

    hidePopup() {
        this.currentPopup = null;
        const el = document.getElementById('achievement-popup');
        if (el) {
            el.classList.remove('show');
        }
    },

    getAll() {
        return [
            { key: 'gentleHands', title: 'Gentle Hands', desc: 'Rebuilt the bunny\'s burrow.', unlocked: GameState.achievements.gentleHands },
            { key: 'heartThatRebuilds', title: 'Heart That Rebuilds', desc: 'Calmed the turtle\'s fear.', unlocked: GameState.achievements.heartThatRebuilds },
            { key: 'wingsOfCourage', title: 'Wings of Courage', desc: 'Helped the bird fly again.', unlocked: GameState.achievements.wingsOfCourage }
        ];
    }
};

window.GameState = GameState;
window.BondSystem = BondSystem;
window.AchievementSystem = AchievementSystem;
```

---

## FILE: js/engine.js

> **Note:** This file is very long (~313 lines). It contains the core game loop, input, camera, object-pooled particle system (150 max, 3 layers), interaction zones with proximity prompts, and scene fade transitions with audio crossfade. See the project files for the full source — it was included in the build at `js/engine.js`.

---

## FILE: js/renderer.js

> **Note:** This file is ~369 lines. It contains the full renderer with 3-layer parallax trees, falling leaves, 4-stage lighting progression (morning gold → pink → sunset → golden bloom), light motes, water reflections, interaction prompts, entity rendering, and Aza glow/spin/transformation/wings. See `js/renderer.js`.

---

## FILE: js/entities.js

> **Note:** This file is ~284 lines. It contains the Rune class (smooth acceleration, jump physics, stamina), Aza class (spring follow, heal cooldown, sparkle particles, spin micro-interaction, transformation), and AnimalNPC base class. See `js/entities.js`.

---

## FILE: js/dialogue.js

> **Note:** This file is ~278 lines. It contains the full dialogue system with typewriter effect, emotional punctuation pauses, choice branching with bond effects, internal monologue style, sprite portraits, dialogue flags, and replay variations. See `js/dialogue.js`.

---

## FILE: js/audio.js

> **Note:** This file is ~317 lines. It contains the Web Audio API procedural soundtrack: piano melody → harp arpeggios → string pads → bass, wind ambience (filtered noise), water ripples, sparkle chimes, orchestral birthday swell, and 800ms crossfade between scenes. See `js/audio.js`.

---

## FILE: js/scenes.js

> **Note:** This file is ~713 lines. It contains Prologue (tutorial, bird scatter, Aza intro, glowing bush), Act1 Burrow (5 branches, 3 rocks, mud comedy, rain), Act2 Pond (6 acorns, water mechanics, shimmer), Act3 Turtle (fear meter, shadow shader, peek micro-interaction), and shared rain helpers. See `js/scenes.js`.

---

## FILE: js/scenes_ext.js

> **Note:** This file is ~675 lines. It contains Act4 Bird (5 feathers, nest rebuild, 3 dialogue choices), HillScene (sunset, Aza speech, transformation cutscene with slow-mo and pink flash), and MeadowScene (birthday reveal, layered animal dialogue, bond-dependent romantic line, free roam, end screen with replay). See `js/scenes_ext.js`.

---

## FILE: js/main.js

> **Note:** This file is ~216 lines. It bootstraps the game, ties all systems together, handles scene transitions, pause menu (ESC), cutscene locking, bond passive gain, stamina UI with auto-hide, and save/load integration. See `js/main.js`.

---

## Design Notes for Future Changes

- **Custom Canvas Engine** — NOT Phaser.js. All rendering is done via HTML5 Canvas 2D context.
- **No external audio files** — all music is procedurally generated via Web Audio API oscillators.
- **Sprites** — 6 PNG sprites (rune, aza, bunny, squirrel, turtle, bird). Fallback colored shapes render if sprites are missing.
- **Save system** — uses `localStorage` key `meadow_save`. Call `GameState.clearAll()` to reset.
- **Dialogue format** — each line is `{ speaker, text, portraitSide, color, internal, bondEffect, flag, choices, pause, replayText, replayOnly }`.
- **Scene naming** — `Prologue`, `Act1_Burrow`, `Act2_Pond`, `Act3_Turtle`, `Act4_Bird`, `HillScene`, `MeadowScene`.
