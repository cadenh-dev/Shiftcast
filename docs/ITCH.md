# SHIFTCAST: itch.io and Game Off 2026 submission kit

**Deadline: December 1, 2026, 13:37 PST** (14:37 Arizona, 21:37 UTC).
Jam page: <https://itch.io/jam/game-off-2026>

Pushing to GitHub does not enter the game. It must be **submitted on the jam
page** before the deadline.

## 1. Create the itch.io project

<https://itch.io/game/new>

| Setting | Value |
|---|---|
| Title | `SHIFTCAST` |
| Short description | `Type your spells in 1v1 wizard duels where every round shifts the arena and your build.` |
| Classification | Games |
| Kind of project | **HTML** |
| Pricing | No payments (or $0 or donate) |
| Upload | `dist/shiftcast-web.zip`, then tick **This file will be played in the browser** |
| Embed options | Embed in page, **1280 × 720** |
| Fullscreen button | **On** |
| Mobile friendly | **Off** (needs a keyboard and mouse, or a controller) |
| SharedArrayBuffer support | **Off** (the build is single-threaded) |
| Genre | Action |
| Tags | `wizards`, `typing`, `magic`, `fantasy`, `1v1`, `multiplayer`, `pvp`, `godot`, `arena`, `controller` |
| AI generation disclosure | **Yes.** See section 3 |
| Visibility | **Public** (a draft page cannot be played by voters) |

Images, all in `docs/media/`:

- Cover: `cover.png` (630 × 500)
- Screenshots: `screenshot-1.png` (the six ward materials), `screenshot-2.png`
  (typing an incantation), `screenshot-3.png` (boon draft)
- Optional GIF for the description: `preview.gif`

## 2. Page description (paste this)

> **Type the spell. Aim it. Shift the duel.**
>
> SHIFTCAST is a fast 2.5D wizard duel where your keyboard is your spellbook.
> Type a short incantation to load a spell, then move, aim and release it at
> just the right moment. Win three rounds to take the match. After each round
> you both draft a boon, and the loser picks first.
>
> **How it uses the theme, SHIFT**
>
> - **The arena shifts.** Its element changes between rounds and strengthens
>   matching spells by 15%.
> - **Your build shifts.** Boons change your wand, runes and stats for the rest
>   of the match.
> - **Your spellbook shifts.** Press SHIFT to swap between two pages of spells.
>
> **Features**
>
> - 36 spells: 6 elements × 6 forms, plus modifiers. Elements behave like
>   materials: fire burns through, ice shatters, stone blocks, mirrors reflect
>   and the void swallows spells.
> - Duel an AI rival that chants by the same rules, or play **online 1v1** from
>   the public lobby list or with a private room code.
> - No typing needed: hold F or right mouse to charge a spell instead. There is
>   also a Classic mode with instant casts.
> - Keyboard and mouse or controller.
>
> **Controls**
>
> - **WASD** move, **mouse** aim
> - **1–4** start a spell, then **type its words** (all left-hand letters)
> - **Left click** or **Space** release a loaded spell
> - **F** or **right mouse** (hold) charge a spell without typing, let go to cast
> - **Shift** swap spell page, **C** switch camera, **Esc** cancel or pause
> - **Controller:** left stick moves and right stick aims. Hold **LB**, pick a
>   spell with the right stick and let go, then press **A, B, X** for its words
>   in order. **RT** releases, **LT** (hold) charges without typing, **RB** swaps
>   page, **Back** cancels, **Start** pauses.
>
> Click the game once so it can read your keyboard and play sound. If you are
> stuck, open **How to Play** on the main menu.
>
> **Credits**
>
> - Engine: Godot 4.7.2
> - Online play: GD-Sync 1.0.2 (BSD license)
> - Fonts: Cinzel and Rajdhani (SIL Open Font License)
> - Visuals are made in code. Sound, music and voices are synthesized in code,
>   with no third-party samples.
> - Source: https://github.com/cadenh-dev/MageDuels
>
> **AI use:** see the next section, and paste the disclosure here too.

## 3. AI-use disclosure (required)

The jam requires AI use to be disclosed when submitting. It does not disqualify
an entry. **Check that this is accurate before you submit it:**

> AI coding assistants were used extensively to make SHIFTCAST: for the game
> code (including the code that draws the visuals and synthesizes the sound,
> music and voices), tests, design documents and written text. The team
> directed the work and made the design decisions. No AI image, music or
> voice generator was used.

On itch.io's own AI question, answer **Yes**. Select **Code** and **Text &
dialog**. The visuals and sound come from AI-written code, so also select
**Graphics** and **Sound** if you want the fullest disclosure.

## 4. Submit to the jam

1. Save the itch page as **Public** and play it once in a private window.
2. Open <https://itch.io/jam/game-off-2026> and choose **Submit your project**.
3. Pick SHIFTCAST and fill in the form:
   - **GitHub repository:** `https://github.com/cadenh-dev/MageDuels` (public)
   - **AI use:** the text from section 3
4. Check that SHIFTCAST appears in the jam's submissions.

If you miss the deadline, the host's late-entry post says to email him the itch
link with a reason, and he will send a submission link. This is up to him, so do
not rely on it.

After voting starts, only publish critical bug fixes, and note them on the page.
Voting ends January 1, 2027, 13:37 PST. Optional hashtag: `#GitHubGameOff`.

## Building the upload

```powershell
tools/gdsync_keys.ps1   # only needed for online play; writes a git-ignored file
tools/export_web.ps1
Compress-Archive -Path build/web/* -DestinationPath dist/shiftcast-web.zip -Force
```

`index.html` must be at the top level of the zip. Without the GD-Sync keys the
game still builds, but online play cannot connect. The keys are included in the
web build, so players can extract them. Rely on GD-Sync's usage limits and key
rotation, not secrecy.

To upload with butler instead, run
`butler push build/web <itch-user>/<game-slug>:html5`, then mark the channel as
playable in the browser in the itch dashboard.
