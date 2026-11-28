Title: "Building Cab Run: London — A Route-Deduction Puzzle in Godot & C# with No Brakes"
Published: 11/28/2026
Lead: "Why I stepped away from board games for a bit to build a London Black Cab puzzle game in Godot 4 & C#—where your cab never stops moving and you have to think a junction ahead."
Tags:
- godot
- csharp
- dotnet
- gamedev
- android
- indie hacking
- mobile
- cab run london
---

<style>
  .cab-hero {
    width: 100%;
    border-radius: 12px;
    box-shadow: 0 8px 30px rgba(0, 0, 0, 0.4);
    margin: 1.5rem 0 2rem 0;
    display: block;
  }
  .cab-callout {
    background: rgba(245, 179, 53, 0.08);
    border-left: 4px solid #f5b335;
    padding: 14px 18px;
    margin: 1.5rem 0;
    border-radius: 0 8px 8px 0;
    font-size: 0.95rem;
    line-height: 1.6;
  }
  .cab-shot-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 16px;
    margin: 1.5rem 0 2rem 0;
  }
  .cab-shot-grid img {
    width: 100%;
    border-radius: 12px;
    box-shadow: 0 6px 22px rgba(0, 0, 0, 0.35);
    display: block;
  }
  .cta-banner {
    background: linear-gradient(135deg, #131c2e 0%, #102424 100%);
    border: 1px solid rgba(245, 179, 53, 0.45);
    border-radius: 12px;
    padding: 28px 24px;
    margin: 2.5rem 0;
    text-align: center;
  }
  .cta-button {
    display: inline-block;
    background: #f5b335;
    color: #0b111e !important;
    font-weight: 700;
    font-size: 1rem;
    padding: 12px 28px;
    border-radius: 30px;
    text-decoration: none !important;
    margin-top: 14px;
    box-shadow: 0 4px 16px rgba(245, 179, 53, 0.35);
    transition: transform 0.2s, background 0.2s;
  }
  .cta-button:hover {
    background: #ffc658;
    transform: translateY(-2px);
  }
</style>

# Intro

<img class="cab-hero" src="/posts/images/cab-run-london/feature-graphic.png" alt="Cab Run: London Feature Graphic">

After shipping **[Game Archive](/posts/2026/from-pun-to-archive-showcasing-60-historical-games)** with 60 classic board games in Flutter, I fancied building something completely original from scratch—still puzzle-focused, still playable offline in quick sessions, just not another turn-based board.

I wanted to build a puzzle game and liked having London as a backdrop—a place I often visit. Turning its streets, one-way systems, and landmarks (**The Knowledge**) into a fast route-deduction game in a black cab felt like a brilliant premise.

There was just one catch: **your cab has no brakes.**

---

## 🚕 How It Plays

Once a shift starts, your Hackney Carriage keeps rolling through Central London on its own. Before you hit each junction or roundabout, you have to read the streets ahead and pre-signal your next turn—Left, Straight, or Right—by swiping, tapping the outgoing road arrow, or toggling on-screen steering buttons.

<div class="cab-callout">
  Hesitate at a dead end, misread a one-way street, or get caught by a sudden roadblock and your shift is over.
</div>

You're juggling a tight shift clock, yellow speed cameras, passenger preferences (some want scenic landmark detours, others hate turbo boosting), and building tip streaks across multiple fares in a row.

<div class="cab-shot-grid">
  <img src="/posts/images/cab-run-london/01_main_menu.png" alt="Cab Run: London Main Menu">
  <img src="/posts/images/cab-run-london/02_no_brakes_junctions.png" alt="Pre-signalling turns around Piccadilly Circus">
</div>

---

## 🗺️ Building Central London (220+ Junctions)

I didn't want a tiny abstract grid—it needed to actually feel like weaving across London. The map spans **220+ connected junctions** across West End, Westminster, Soho, Mayfair, The City, Camden, South Bank, and Canary Wharf, linked by **14 River Thames crossings** and **13 illustrated London landmarks** (Big Ben, London Eye, Nelson's Column, St Paul's, Tower of London, and more).

To keep the map readable at speed, it uses a dark twilight blueprint style where A-road arterials, side streets, parks, one-way arrows, speed cameras, and roadworks stand out clearly at a glance.

<img class="cab-hero" src="/posts/images/cab-run-london/04_220_london_junctions.png" alt="Greater Central London 220+ Junction Map">

---

## 🧠 Puzzle Race & Rival Cabs

Alongside Standard, Rush Hour, Relaxed, and timer-free Explore modes, my favourite addition is **Puzzle Race**.

In Puzzle Race, Sat-Nav disappears, roadworks narrow the city down to clever routes, streets lock shut with roadblocks behind you, and an AI **Rival Cab** is racing to steal your fare. Every junction actually matters because you can't just loop back the way you came.

<div class="cab-shot-grid">
  <img src="/posts/images/cab-run-london/09_puzzle_race_rival.png" alt="Puzzle Race head-to-head against Rival Cab">
  <img src="/posts/images/cab-run-london/10_puzzle_race_roadblocks.png" alt="Dodging dynamic roadblocks in Puzzle Race">
</div>

---

## 🛠️ Why Godot 4 + C# (.NET 9)

Coming from a `.NET` background—and having already tried MAUI and Flutter on earlier projects—this time I picked **Godot 4.7 with C# (.NET 9)**.

Using C# let me keep the core map graph, routing, fare economy, and game loop cleanly isolated in pure domain code with fast xUnit tests (`dotnet test`), while Godot handles the 2D canvas rendering, animations, audio, and Android Gradle builds.

A few fun engineering lessons along the way:
- **60fps on Android TV (NVIDIA Shield):** Drawing 220+ roads, labels, parks, and river bends dynamically every frame was choking low-power TV GPUs. Baking the static city geometry into cached `SubViewport` tiles and throttling minimap/HUD redraws turned sluggish frames into a locked 60fps.
- **Designing beyond phones:** I hooked up full controller / D-pad support plus a virtual cursor hand for Android TV so you don't need a touchscreen to navigate menus or queue turns.

---

## 📲 Download Cab Run: London

**Cab Run: London** is live now on Google Play for Android and Android TV—free to download and playable offline!

<div class="cta-banner">
  <h3 style="margin: 0 0 8px 0; color: #fff;">Cab Run: London</h3>
  <p style="margin: 0; color: #cbd5e1; font-size: 0.95rem;">Android &amp; Android TV • Free • Built with Godot &amp; C# (.NET 9)</p>
  <a class="cta-button" href="https://play.google.com/store/apps/details?id=com.cabrun.london" target="_blank" rel="noopener">📥 Download Free on Google Play</a>
</div>

*If you try a few shifts or have a favourite London landmark you think deserves a stamp in the Knowledge Passport, feel free to let me know!*
