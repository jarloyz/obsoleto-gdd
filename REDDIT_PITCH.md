# Reddit Pitch — OBSOLETO (時代遅れ)
> **Instrucciones:** Copia el contenido debajo de la línea y pégalo directamente en un nuevo post de Reddit (en modo Markdown).
> **Subreddits recomendados:** `r/gamedev` (mejor opción), `r/GameDesign`, `r/IndieGaming`.

---

# [Update / Pitch] A few weeks ago, I confessed I was a "dreamer" who only played games in his mind. You told me to write a proper GDD. Here is OBSOLETO.

Hey r/gamedev,

A few weeks ago, I posted here feeling a bit lost, confessing that I was a dreamer who kept "finishing" whole games in my head without ever sitting down to design them. Several of you gave me the best advice I could have asked for: stop daydreaming and write a proper Game Design Document (GDD).

I took that to heart. I spent the last few weeks structuring the mechanics, the systems, and the emotional core of my idea. Here is the result. I hope those of you who have the time to read it can appreciate it, and I would absolutely love to hear your honest, constructive critiques before I dive into engine prototyping.

---

### High Concept & Elevator Pitch
Set in **contemporary Japan**, you play as Kenji (47), an administrative salaryman laid off during a corporate restructuring after 25 years of loyal service — replaced by a fresh graduate who earns a third of his salary through automated office tools. Evicted from his metropolitan apartment and fiercely refusing to burden his adult children, he pawns his smartphone for emergency groceries and packs what remains into his austere **early-2000s Hokuto Workbox** — a fictional homage to the quintessential utilitarian Japanese company wagon, with rear seats that fold completely flat.

In the back, he carries:
- His late wife's ceramic urn and her framed portrait taped to the air vents.
- A crumpled notepad with his son's home phone number (no mobile data, no GPS).
- **The Vacations That Never Arrived (35mm camera):** Bought 15 years ago for a holiday road trip they endlessly postponed every summer (*«Next year we will go north, I promise»*), until cancer took her. Exactly 24 exposures left on the roll to finally complete that journey to Cape Sōya.
- A folded paper road map bought at a gas station.
- **Her mechanical typewriter:** she dreamed of being a published novelist, a promise he broke under 25 years of unpaid overtime.

Deemed "obsolete" by modern corporate society, Kenji resolves to fulfill those promises: drive north all the way to Cape Sōya. To fund fuel without digital payment apps, he opens his Workbox rear hatch each evening to sell customized instant noodles to night shift workers; from green NTT coin payphones, he faces the agonizing choice to tell his son the truth or pretend "everything is great"; and every midnight, he types out the raw, unembellished truth of his journey on her machine.

---

### Core Pillars
1. **The Dignity of Routine:** Victory isn't building a fast-food franchise empire. It’s earning enough coins for 15 liters of regular gasoline, engine coolant, and having 30 quiet midnight minutes to type.
2. **The Tripartite Loop:**
   - **Morning & The Road:** Meditative driving at 60–80 km/h, coolant temp vigilance, paper map navigation, and micro-dilemmas (picking up an elderly hitchhiker, buying wild mushrooms from lonely farm stalls, taking unmarked mountain exits).
   - **The Trunk Stall (Dusk):** Fast-paced, tactile micro-management boiling water, slicing scallions over the bumper, dropping raw eggs, collecting physical coins and listening to customer confessions.
   - **The Rear Cabin (Night):** Introspective coin payphone calls to his son, followed by typing raw daily memoirs on her mechanical typewriter (*clack-clack-ding*).
3. **Pure Diegesis:** No mini-maps or digital HUD clutter. Fuel is read on the analog needle; engine health in radiator steam; money in the cup holder coins; route navigation on the steering wheel's paper map.

---

### Systems Flowchart (The 24h Loop)
```
[08:00 - Morning Prep] ──► [11:00 - The Road] ──► [19:00 - Trunk Stall] ──► [23:30 - Midnight Typewriter]
• Inspect coolant & oil    • 60-80 km/h cruise    • Boil water & toppings   • Mechanical typing rhythm
• Buy 100¥ noodles & gas   • Roadside dilemmas    • Feed shift workers      • NTT payphone dilemma (son)
• Paper map navigation     • Radio/cassette lo-fi • Collect physical coins  • Sleep & save progress
```

---

### Technical Scope & Solo-Dev Feasibility
To keep production realistic without requiring an open-world budget:
- **Node-Graph & Modular Road Assembly:** Rather than modeling endless kilometers, a roguelike node map connects handcrafted highway slices (tunnels, mountain bends, coastal bridges).
- **Stylized Retro 32-bit Visuals (Low-Poly):** Minimalist geometry elevated by volumetric headlights, rain shaders, and amber lantern reflections.
- **Environmental Storytelling:** Diegetic foley audio (rain pelting thin sheet metal, bubbling broth, clacking keys) without costly voice acting rigs.

---

### A Personal Note on Why I'm Making This
By day, I work in Artificial Intelligence. Living in that space, you see how obsessed modern corporate culture has become with treating people as interchangeable lever-pullers, and how easily technology can be misused to flood the medium with hollow stories, soulless games, and flat characters devoid of human pain. 

I wanted to design something that addresses the real, silent battles so many people fight every single day: generational friction, broken dreams, and the quiet terror of time running out before the world declares you obsolete. The hardest battles aren't fought with assault rifles in trenches; they are fought in the driver's seat of an old car on a freezing roadside. And sometimes, in the middle of that storm, a simple bowl of hot broth is all a person needs to smile, catch their breath, and keep going for one more kilometer.

---

### Where I'd Love Your Feedback:
1. **The Core Loop balance:** Does alternating between slow meditative driving, tactile fast cooking, and midnight typing feel like a satisfying 24-hour cycle?
2. **Pacing risk:** Does writing without complex fictional plots (just raw memoirs of the day's encounters) work for you emotionally, or would you expect a more branching narrative?
3. **Engine choice:** I'm planning to build this in **Godot 4** (or lightweight Unity URP). Any specific caveats for modular road stitching and interior vehicle physics in Godot?

The full interactive Game Design Document (with dynamic Mermaid flowcharts) is published on my GitHub Pages repo here: https://jarloyz.github.io/obsoleto-gdd/en.html

Thanks for pushing me to get this out of my head and onto paper!
