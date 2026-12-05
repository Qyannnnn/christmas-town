# Tess's Christmas Town

A walkable 3D Christmas town for family and friends, open from 4 to 25 December 2026 (Malaysia time). Everyone signs in, sees each other live, opens one Advent window a day, does a small daily task in town, and plays together.

It's a single file: `index.html` (Three.js from a CDN, no build step). Shared data lives in Supabase.

---

## Part 1: Go live (about 20 minutes)

### 1. Make the Supabase project (free)
1. Go to https://supabase.com, sign in, and click **New project**. Pick the Singapore region (closest to Malaysia).
2. When it's ready, open **SQL Editor > New query**.
3. Open `supabase.sql` from this folder (the admin emails are already filled in at the top).
4. Paste the whole file and click **Run**. It is safe to run again. It creates the tables, the security rules and the `advent` storage bucket.
5. Go to **Authentication > Sign In / Providers > Email**:
   - Leave **Email** on.
   - Turn **Confirm email** off if you want family to walk straight in without checking their inbox. Leave it on if you prefer.
6. Go to **Project Settings > API** and copy two things: the **Project URL** and the **anon public** key.

### 2. Put the keys in the site
Open `index.html`, search for `const CONFIG`, and fill in:

```js
spotifyPlaylist:'https://open.spotify.com/playlist/4r0ewYmXQnTN3TCoprXxzM',
supabaseUrl:'https://YOUR-PROJECT.supabase.co',
supabaseAnonKey:'eyJ...your anon key...',
adminEmail:'your-email@example.com',
```

The anon key is meant to be public. The security rules in `supabase.sql` protect the data.

### 3. Put it on GitHub Pages
1. On GitHub, create a new **public** repository, for example `christmas-town`.
2. Upload `index.html` and `README.md` (**Add file > Upload files**, then **Commit**).
3. Go to **Settings > Pages**. Under **Source** pick **Deploy from a branch**, set the branch to **main** and the folder to **/ (root)**, then click **Save**.
4. After a minute your site is at `https://YOUR-USERNAME.github.io/christmas-town/`.
5. Back in Supabase, open **Authentication > URL Configuration** and set **Site URL** to that address, so password-reset emails link back to the town.

### 4. Fill in the Advent House
1. Open the site and create your account with the **admin email**.
2. Walk into the Advent House and tap **Edit the Advent House** (top left). Only you see this button.
3. Pick a day and fill it in:
   - **Snow globe days** (4, 8, 12, 16, 20, 24): upload a photo and write a line.
   - **Scroll days** (5, 9, 13, 17, 21): write your note.
   - **Record days** (6, 10, 14, 18, 22): paste a Spotify track link, or upload an mp3 (under 15 MB).
   - **Present days** (7, 11, 15, 19, 23, 25): write the words and what's inside.
4. Click **Save**, then **Preview it**.

Family can't see a window before its day, even by peeking at the database. Any box you leave empty shows the default text.

### 5. Send the link
Everyone opens the link, taps **Create account**, and picks a name and a coat colour. Next time they're signed in automatically.

---

## Part 2: What's in the town

| Place | What you do |
|---|---|
| Mailbox at the entrance | Tess's thank-you letter (first visit), then the road map |
| Advent House | 22 windows; one opens each day at midnight Malaysia time |
| Giant tree | Hang notes and painted baubles; read everyone else's |
| Ferris wheel | Glass pods with LED lights and a ribbon bow; three views; look around with the arrow keys |
| Ski hill | Ride the pink gondola up, then ski down collecting presents |
| Christmas market | 12 stalls with stallholders; buy food and drink you hold and eat |
| 11 walk-in shops | 3D rooms with a shopkeeper, each with an activity (see the table below) |
| Snow anywhere | **R** to roll a snowball, stack three, then decorate; **G** to throw snowballs |
| Train and reindeer | A pink train loops round the town; reindeer wander |
| Bag | Keep anything you make; give it to someone (it arrives even if they're offline) |
| Daily task card | One small task a day; it ticks itself off when you do it |

| Shop | Activity |
|---|---|
| Bakery | Choose a pastry, or decorate a gingerbread cookie and bake it |
| Hot Cocoa | Build a drink, watch it being made, then sit at a table to drink it |
| Florist | Drag real flower shapes onto paper, then wrap the bouquet |
| Sweets | Drag sweets from the jars into a bag |
| Ornaments | Paint a bauble and hang it on the giant tree |
| Toy Shop | Wrap a present with a gift tag |
| Books | Sit in the armchair; the book opens and you turn the pages |
| Cafe (glass building) | Kopi, teh tarik, matcha, kaya toast, fruit cake; tables to sit at |
| Gift Shop | Design a card; seal it, or pin it to the tree |
| Music | A playable piano with a Jingle Bells follow-along |
| Post Office | Write to Santa and drop the letter in the red box |

Controls: WASD or the arrow keys to walk (or tap the ground, or use the joystick on a phone). Drag to turn the camera, scroll to zoom. The eye button switches between Behind me, My eyes and Town view. F opens whatever you're standing next to.

---

## Part 3: Notes for whoever edits the code next (for example GPT)

**One file.** Everything is in `index.html`: the CSS, the HTML overlays, then one `<script type="module">`. Three.js 0.160 loads through an import map.

**Settings.** `CONFIG` is at the top of the script. With no Supabase keys, the site runs in **preview mode**: a name only, data saved in the browser (`localStorage`), and presence through the Claude artifact `room` capability.

**Main sections of the script, in order.** Search for the `/* ---- ... ---- */` headers:
1. `CONFIG`, then `store` (localStorage helper), then the cloud boot (`CLOUD`, `sb`, `sbReady`, `SYNC_KEYS`).
2. Dates: `myt()` gives Malaysia time; `openUntil()` returns the last day you can open. Add `#unlock-all` to the URL to test every window.
3. Renderer, lights, `snapShadow()` (stable shadows), post-processing.
4. World:
   - `building()` makes shops and houses in six styles: cottage, gothic, townhouse, gingerbread, cabin and bakeryfront, plus `glassBuilding()` for the cafe.
   - `SHOPS[]` lists every shop. `house()` builds Market Lane.
   - Also in this section: the market stalls, the Advent House, the ferris wheel (`pod()`, LEDs, bow), the ski hill and gondolas (`gondola()`), the train track (`TRACK`), and the park scenery.
   - Static meshes are merged per material by `bake()`.
5. `camBlock[]`: the boxes the camera can't pass through. `camClear()` does the ray test, and the third-person camera in `updateCamera()` uses it.
6. Movement:
   - `valid(x,z)` and the `obstacles[]` list decide where you can walk.
   - `walkTo()` finds a path with A* on a 1 m grid.
   - Sitting: `sitDown()` and `standUp()`.
7. Multiplayer:
   - `connect(adapter)` and `send()` handle presence. The presence fields are `n` name, `c` colour, `x`/`z`/`r` position, `m` moving, `e`/`t` emote, `a` activity, `h` held item, `w` worn item, `b` last snowball, `g` preview gift, `sm` last snowman.
   - On the live site, `cloudRoom(uid)` sends the same fields over Supabase Realtime presence.
8. The Advent House is a 2D scene:
   - `DAYS{}` holds each day's theme, default words, a hint for Tess, the present's contents and the daily task.
   - `KIND(n)` cycles globe, scroll, record and gift, and day 25 is always a gift.
   - `showItem(n)` opens a window. `advContent` holds Tess's saved edits from the `advent_days` table.
   - `openEditor()` is Tess's edit mode.
9. Daily tasks:
   - `markTask(event)` is called from the activity hooks.
   - Event names include `wave`, `note`, `wheel`, `wheelnight`, `make:<item>`, `give:<item>`, `cardpin`, `jingle`, `snowman`, `hit`, `story`, `cocoasit`, `ski10`, `santa`, `bauble`, `gondola` and `meet`.
10. Shops:
   - `SHOPS_IN{}` holds each shop's keeper and activities.
   - `buildRoom()` makes the 3D rooms. They are built lazily at `x=-200+i*40, z=210`.
   - `ACTS{}` holds the 2D activity screens that open at the glowing circles.
11. Items: `FOODS{}` defines everything you can hold (`make(opts)` builds the 3D model). There are also the bag functions (`saveBag`, `openBag`) and the gifts.
12. Snow: snowballs (`myThrow`, `updateBalls`), rolling (`rollToggle`, `letGo`, `decorate`), and saved snowmen (`smStore`).
13. The main loop is at the very bottom.

**Supabase tables** (all in `supabase.sql`):

| Table | What it stores | Who can read and write |
|---|---|---|
| `profiles` | Each person's name and colour | Signed-in people can read; you write your own |
| `user_state` | One JSON with opened windows, bag, tasks, ski best and so on | Only you |
| `tree_notes`, `tree_ornaments`, `snowmen` | Shared things around town | Signed-in people can read; you add your own |
| `gifts` | Presents waiting to be unwrapped | Only the sender and the receiver |
| `advent_days` | Tess's content for each day | Everyone can read once the day comes; only the admin email writes |
| Storage bucket `advent` | Photos and songs | Anyone can read; only the admin uploads |

**Safe ways to change things**
- To change a day's default words or task, edit `DAYS{}`. The task's second value is the event name that ticks it off.
- To add a shop:
  1. Add it to `SHOPS[]` with a `sign` and a `style`.
  2. Add an entry to `SHOPS_IN{}`.
  3. Add the room's props in the `P` object inside `buildRoom()`.
  4. Write its activity in `ACTS{}`.
- To change the colours, the pastel palette is in `HC`, `COLS` and the `col:` values in `SHOPS[]`.

## Update: wardrobe, smoother walking, better ski hill

- **Wardrobe** (button in the bottom bar): eight hats (Santa, bobble beanie, elf, reindeer antlers, big bow, earmuffs, top hat, none), hat colour, coat, scarf and mitten colours, and an extra (round glasses, jingle bell, angel wings, rosy cheeks). Everyone sees your outfit. It's saved to your account (`xv-outfit` in `user_state`) and sent in presence as `o` ("hat|hatColour|scarf|mittens|extra").
- **Walking:** `stepMove()` slides around trees and buildings instead of stopping dead, and lets you walk out if you're stuck inside something. `pathWatch()` re-routes a tap-to-walk route once, then stops if it still can't get through. Keys and the joystick reset when the app is hidden, on Cmd/Ctrl, and when a finger leaves the joystick.
- **Who's in town:** only people who are online are shown. Hiding the app takes you out of town (presence untrack) until you come back.
- **Ski hill:**
  - A forest along the run and the gondola line, a mountain range behind the summit, and longer view distance in ski mode (`skiFog()`).
  - The gondola camera sits beside the cable instead of behind it.
- **Ski run** (`skiGo()`):
  - **Jumps:** 3 ramps. Hold Space or ↑, or tap **Spin trick**, in the air for a 360 (-1.0 s). Land cleanly for -0.5 s; land mid-spin and you tumble.
  - **Speed arches:** 4 candy-cane arches give a speed boost.
  - **Stars and presents:** 40 gold stars (-0.2 s each) and the presents (-0.5 s each).
  - **Your best run:** a ghost of your best run races with you.
  - **Finish:** a FINISH arch with snow confetti.
  - **Crashes:** trees make you tumble instead of ending the run, and the flag line bounces you back in.
- **Leaderboard:** run `ski-leaderboard.sql` once in the Supabase SQL Editor. It creates `ski_runs` plus the `town_ski_standings()` and `town_ski_record_win()` functions that the ski hut uses.

## Update: together-games (5 Dec)

1. Replace `index.html` in your GitHub repo with the new one.
2. In Supabase > SQL Editor, paste all of `games.sql` and press Run (safe to run again). If you never ran `ski-leaderboard.sql`, run that too.

New in town:
- Account button (person icon, top right): Wardrobe, Secret Santa, Sign out.
- Santa's sleigh at the old park: up to 4 people fly over the town together. Leaves every 80 seconds.
- Photo spot (pink ring south of the giant tree): start the countdown, everyone in the ring gets the photo. Download it or hang it on the photo wall.
- Carol corner beside the tree: one plays piano, one rings bells, everyone nearby hears it.
- Snowball fight: Snow > Teams and scores. Team Pink vs Team Mint, daily champion.
- Ski race: ride down together and see your place live, plus race results at the end. "Try again" button always there.
- Secret Santa: people join from the account menu, you press "Draw names" (only you see it), names revealed on 25 Dec.
