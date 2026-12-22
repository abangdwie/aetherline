# AETHERLINE — Velocity Nine

A 90-second cinematic booth game. Pilot a metallic dart through a living
WebGL nebula, collect energy cores, skim crystal shards for near-miss
bonuses, and dash through them to shatter them. Build your combo to
trigger FEVER — double score, magnet pull, and a sky that turns to gold.

**Play:** https://abangdwie.github.io/aetherline/

## How to play

- **Move:** mouse, touch, or WASD / arrow keys
- **Dash:** Space or the on-screen button — dash *through* shards to shatter them
- **Pause:** P · **Mute:** M
- Collect cores to raise your combo (up to x12); x8 triggers FEVER for 8 s
- Skim shards closely for near-miss bonuses; a hull breach costs 200 and resets combo
- Five waves in 90 seconds: Crosswind, Shard Storm, Gold Rush, Tempest, Final Surge
- Finish with a rank (Cadet to Aether Ace), enter your callsign, and chase the local top-10 leaderboard
- Add `?demo` to the URL for booth attract mode (AI auto-plays)

## Tech

One self-contained `index.html`, zero external assets: WebGL fragment-shader
nebula backdrop, glassmorphism HUD, additive particles, synthesized SFX.

Original name, art, and sound. Built for the Cloud9 x JetBrains
"Sky's The Limit" hackathon, Category 3 (Event Mini Game).

![Menu](aether-menu.png)
![Gameplay](aether-play.png)
