# Liftgooner: notes for Claude

Joke browser game for a friend, Elevator Action style but the doors are lifts. Goal: shake a can of Nut Soda until it explodes, splat every splattable lift to clear the level. Idea and music by XC3N (the owner), implementation by Claude.

## Files and deploy
- `index.html` is the whole game (single self-contained file, canvas 960x620 logical, Press Start 2P font with monospace fallback). `song.mp3` and `song2.mp3` are the music (Web Audio playlist, alternating; both 120 BPM, whole bars, so the next track is scheduled sample-exactly at the end of the current one; song2 gain .676 to match loudness). `CNAME` + `.nojekyll` are for GitHub Pages.
- Pushing to `main` deploys via Pages (branch deploy, root) to https://liftgooner.xc3n.net. Don't add an Actions workflow.
- Bump `VERSION` and `<meta name="version">` in every change (semver-ish: patch for tweaks, minor for mechanics). Version shows on the title screen.

## Owner preferences
- Concise replies. Owner is "FYR" (handle xc3n), Montreal. Flag genuine word misuse. Reprint commands rather than "see above".
- Arcade feel: don't over-tutorialise, no explanatory toasts; players learn by playing.
- Measure pixels instead of eyeballing when asked about alignment/centering (screenshot + scan).

## Architecture
- State `S`: `title | hall | inside | popped | caught | clear | retired | over`.
- World: `FL=4` floors (`GY(f)=196+f*130`, f=0 is 4F), `NC=5` cars (`DX=[200,340,480,620,760]`). Stairs in bays at both edges; climbs are timed.
- Cars: `{i,f,pos,st,t,warn,target,from,dur,person,kind,cam,mot,ms,mt,my,splat,known,rider,rt,rdest,queue,qt,dirv,res,jin,...}`; `kind` is `npc | player | ride`.
- People enter from the sides, ride a lift to a random floor, leave by the nearest edge. `maxPeople()` is 4 / 7 / 9 by level.
- Fizz bar decays; can is lost on pop; Nut Soda machines refill it (4/3/2/1 machines for levels 1/2/3/4+, random slots; slot 270 on 4F is reserved for the STAFF door).
- HR: roamers = level (max 9). They only hunt once HR is "alerted" (an NPC who rode a splattered lift reached the edge, or an agent stood at an open splattered lift). Touching you is instant game over. HR FILE 0-100: a catch by a person has a 65% chance of a complaint (+15-25%); you are fired only when the file hits 100% (camera catch sets it to 100). Clearing a level takes 20% off.
- Cameras: `camsA(L)=floor((L-1)/2)` always-on, `camsM(L)` motion-activated (red on entry, dormant, flashes yellow on shaking, red again = caught). Camera lifts are not splattable; win = splat all non-camera lifts. After level 10 the game ends on the RETIRED screen.
- Janitors from level 3 (1; 2 from level 6): walk slowly, clean a splat in two stages (door outside 3.5 s, then inside the lift 3.5 s, lift locked meanwhile), then the trolley is dirty and they must ride a lift to the STAFF door on 4F (`JSF=0`, `JSX=270`) and wash for 6 s before cleaning again. They use `j.jp` (a pseudo-person) to ride like an NPC.

## Testing
- Test hook: `window.__lg` (tick(dt), setLevel, enemies(), janis(), cars(), cleanCars(), player, hr, etc.).
- Debug panel: Ctrl+Shift+D or `#debug` in the URL (god mode, +agent, reveal, fizz, HR 100%, retire, clear level, speed).
- Headless approach: Playwright Chromium on the file URL, step deterministically with `__lg.tick(dt)`, screenshot and look. Syntax-check the extracted `<script>` with `node --check`. Use a fresh page per scenario (`setLevel` does not reset `S`). Inner functions are inside an IIFE, so expose extra hooks via a temp copy, not the repo.
- Not tested on real devices: mobile layout, the level-10 ending by actual play.
