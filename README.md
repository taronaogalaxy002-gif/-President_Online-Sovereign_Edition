# Daifugo / Napoleon Online

A single-file, fully customizable online card table with **Daifugo (President)**, **Napoleon (ナポレオン)**, **Blackjack**, **Poker (Texas Hold'em)** and **Sevens (七並べ)**. The version number is shown on the first screen (`VERSION` file). No backend, no build step to run it: open `index.html`, or host it on GitHub Pages.

Pick the game on the first screen, in Settings, or – as the host – in the lobby at any time, even after the room is open. Guests follow the host's choice; each game keeps its own rule settings while you switch back and forth.

- Daifugo: up to 10 seats. Sevens: **3 to 6 seats**. Blackjack: 1 to 7 seats against the dealer. Poker: **2 to 8 seats**. Napoleon: **3 to 8 seats** (5 is the standard game; the lowest bid follows the seat count; picture-card bidding, kitty, adjutant, Almighty / Joker / trump Jacks). Humans over WebRTC (PeerJS) plus CPU players (Normal / Advanced)
- Toggleable rules: Revolution, 8-Revolution, 8-Drop, 11-Back, 7-Pass, 10-Discard, 5-Skip, Joker vs Spade 3, Capital Fall, suit / number binds, 0-2 jokers
- **Local rules** (Daifugo, the "Add local rules" button next to the rules in the lobby; all off by default, the host switches them): Instant Capital Fall, Gekokujo (Revolt), Change Seats, 12-Bomber (a 12 lets its player name a number, and every player throws that number away), 9-Reverse (a 9 turns the direction of play, with the table's arrows turning too), Foul finish (going out with an 8-Drop, a Joker or a revolution ranks last), No passing (you cannot pass while you can play). Listed in the rulebook too (see "Rules notes" below for how they are read).
- **The last move stays visible**: after an 8-Drop, Spade-3 Counter or a cleared table the cards stay on the table for a moment with the effect named and a slash, then they are swept away (7-Pass and 10-Discard show the cards flying). The menu shows a tip bubble under each button in the top right (rules, look and feel, language) every time it comes up; any tap removes them.
- Napoleon extras: Same Two (strength selectable: between the right Jack and the left Jack by default), Yoromeki (♥Q beats ♠A), Almighty fixed to ♠A, Joker handling (weakest by default), picture cards each player has won are shown face up beside their seat
- Pt betting (play money, never real money): normal per-round betting or one pot that is paid out at the end (deviation score / proportional / podium / winner takes all) – in Daifugo and Napoleon. Daifugo pays by class points against the table average and always pays out exactly what was lost
- Blackjack and Poker play with chips (colour-coded chip discs that are stacked, bet, collected and paid out with animations); the host chooses the number of hands and the starting chips, and the final ranking is by chips
- **Special cards**: a second card design with painted pictures (34 pictures: every rank has a black and a red one, plus the Jacks, Aces and Jokers), next to the normal one. Number and suit sit big in two separate white circles in the corners. Switching them on shows a notice every time (do not tell others / do not let others see) and asks for consent; the choice is not stored
- **God Mode for everybody**: hand your own cards to someone, change points (or Pt). Nothing else, nobody's hand is ever shown, and every use is announced to the table
- **Original rules**: every player can write a rule memo (name, trigger condition, optionally secret). Once it is used, name and condition stay visible to everybody
- **Play assist can be switched off for the whole room** by the host when the room is created
- **Opponents' hands are drawn as big face-down cards that run off the edge of the table**, so the number of cards can be read at a glance (phone portrait first; landscape phones get a side-by-side layout)
- **Revolution / 11-Back change the look of the whole table** (magenta rays for Revolution, cyan for 11-Back) so nobody forgets that strengths are flipped
- **Light by design**: nothing loops while the table waits. Whose turn it is, your turn, the direction arrow, the revolution backdrop and the time-limit warning are static highlights; motion is kept for things that actually happen (cards flying, banners, revolutions, trick wins). Large numbers on the cards for easy reading
- Hand sorting on the table (strength / number / suit, strongest on the left or right) for Daifugo and Napoleon, flat casino UI, dealing / playing / collecting animations, auto-reconnect by player name
- **Hand size bar and sort button** (Daifugo, Napoleon, Sevens): a slider next to the sort button sets the card size (smallest: a little below the old size, largest: exactly five cards across the screen); the sort button cycles strength → number → suit with one tap, the arrow beside it has every option. Cards you do not select get a little darker while you pick, and picking is kept light (cached legal plays, no layout work per tap)
- **Chat for every game and the lobby**: type freely (the quick chat stays; "Type my own message" sits at its bottom); the panel is semi-transparent; 15 more quick phrases; the quick-chat box is small and scrolls
- **Spectating**: enter a room code and press **Watch** while the room is in a game. A blue eye pill with the number of spectators sits at the top of the table (tap it for the names); spectators tap a player's seat (or the chips at the bottom) to see the table from that seat. Spectators cannot act, and what they type in the chat is only seen by other spectators
- **Background from a special card**: Settings → Table theme → "Choose from special cards" turns the whole screen into one of the pictures (not the Queen of Hearts, the black King or the Joker; no numbers or suits). It asks for the special-card notice every time and is never stored
- **Same look for the room**: in the lobby the host switches "Match the background to the host" and "Match the card design to the host" on or off; when the host keeps the special card design for the room, the other players are **not** asked to accept the special-card notice (the host decides; they simply see the host's cards, and go back to their own choice when the host turns it off)
- **Word of thanks**: when the special cards start to show (after the notice is accepted, or when the host's card design is applied to the room) a small, quiet card appears at the bottom of the screen (it never covers the table) and closes by itself after about 12 seconds or with a tap
- **Update history** next to the version on the menu (full screen, dated, newest first, with the contact line pinned in red)
- **Template rooms** HAFY1 / HAFY2 / HAFY3 on the menu (between the Host buttons and Join): the first person to press a free room opens it, everybody else joins it (or watches it when it is in a game); the list shows the host's name. The "i" button explains them
- **User name rule**: once changed, a name cannot be changed for 7 days (per browser); if a name is already in the room, the one who comes later becomes "Name2世" / "Name3世"
- **Phone back button** closes the open dialog / chat / panel, or asks before leaving the game; on the menu with nothing open it leaves the site as usual
- **Members and kicking** (v2.3): the host sees who is in the room and can kick or ban a person (a banned person cannot come back to that room); joining and leaving shows a short notice
- **User icons** (v2.3): pick a special card or a normal card as your icon; special-card backgrounds and icons no longer ask for consent (the picker's bottom row is selectable again)
- **Sound effects** (v2.3): cards, banners (revolution, 8-Drop, Gekokujo ...), results; on / off switch and a volume slider in Settings. The sounds are synthesised, nothing is downloaded
- **Quick chat in the lobby** (v2.3): a small button fixed at the top of the screen (it stays while you scroll); the chosen phrase drops in from the top for everybody in the room. Spectators have five phrases of their own
- **Auto-skip** (v2.3): a small switch next to the hand-size bar; when you cannot play, the pass is made for you
- **Hanafuda (Koi-Koi)** is a link in the game list: it opens its own page (https://taronaogalaxy002-gif.github.io/hanahuda_koikoi/) in a new tab; the round "i" button next to it still shows its rules
- **Ad space at the bottom of the menu** (v2.3): a thin bar that stays at the bottom while the menu scrolls. It follows the standard banner sizes: **320×100** (3.2 : 1) on phones, **728×90** (about 8.09 : 1) when the screen is 728 px wide or more, **320×50** (6.4 : 1) on short screens (height up to 600 px). It hides while a text field has the keyboard open, never covers a button (the page keeps room for it), and tapping it does nothing. It shows a plain "Ad space available" card; to put a picture in, set `AD.img` in `src/94_ad.js` (recommended image sizes at 2x: 640×200, 1456×180, 640×100)
- Adjustable sizes: Revolution (3 or 4 cards of one rank), shortest Sequence (3 or 4), Sequence Revolution (4 or 5)
- Light effect stamps next to the pile for Bind (suit / number), 11-Back, 5-Skip, 7-Pass, 10-Discard, 12-Bomber and 9-Reverse
- **Old Maid (ババ抜き)** (v2.4): 2 to 8 seats on the same round table; pairs of the same number are thrown away, the one who ends with the Joker loses. Room settings (guests can change them too): who you draw from (the right neighbour or anybody), what makes a pair (same number, or same number and colour), how you pick the card (tap a face-down card or at random), CPU strength, rounds, time limit. Your hand is sorted by dragging only (nothing sorts it for you) and a tap pushes a card up a little, which the others see; the opponent's hand comes up big when you draw. Tap the middle to see every pair thrown away in order. Details in `docs/babanuki-design.md`
- **7-Pass can be limited to the next player** (v2.4, Daifugo, off by default): with the switch on, the 7s go to the next player only, not to anybody you like
- **Card exchange at the same time** (v2.4, Daifugo, on by default, can be switched off): Daifugo and Hinmin (and Fugo and Hinmin) hand over the cards at the same moment, and the cards you receive cannot be handed back
- **Fit to the screen** (v2.4): the game screen has three sizes (normal / compact / tiny) that follow the height your device really has (address bars, tablets, computers and phones held sideways included), so nothing is cut off or lying on something else. Settings → "Fit to my screen" lets you pick the size yourself if "Auto" is not right for your device
- **Tutorial mode** (v2.4): the button at the top left (on every screen) explains the screen you are looking at, one speech bubble after another, with a ring around the part it is about. Tap anywhere or press Next to go on, Back to return, "End tutorial" to stop; nothing underneath can be pressed while it runs. On the menu a red bubble points at the button
- **The room leader's card design needs no agreement from the others** (v2.4): when the leader keeps the special card design for the room, the other players are not asked (only the small word of thanks appears)
- **Everybody in the lobby can change the table settings** (v2.4): the game, the seats, the rules, the pace, the points; starting the game, removing people and the table look stay with the host. If the room leader disappears, another player can take the room over and the game goes on
- **Vibration** on your turn (v2.4, phones that support it; switch in Settings), **connection quality** shown as signal bars with the response time, the screen stays awake in a room, a **"typing…" notice** in the chat, name and icon can be changed inside a room, Blackjack waits a moment on a bust, the lobby rules are grouped by kind
- **CPU levels (Daifugo)** (v2.5): *Normal* (called "Active" on screen since v2.5) thinks in "turns to empty" (keeps pairs and sequences together, saves the A / 2 / Joker, passes instead of burning a power card early). *Advanced* also counts the cards that have been played or thrown away (`Game.pile` / `trash`), watches the players who are close to going out and looks the last cards (6 or fewer) through by playing them out. *Premier* does the same for the whole round: before every move it deals the unseen cards to the other players at random (as many deals as fit into about 120 ms), plays each of its best candidate moves to the end of the round with the Advanced brain, and takes the move that scores the most points. The CPUs only use what a player can see. 10-Discard, 7-Pass and the card exchange pick their cards by what stays in the hand (weak cards go, strong cards stay, no pair is torn apart for nothing) and 7-Pass hands junk to the player closest to going out. Premier is a Daifugo brain only (other games fall back to Advanced). `node test/cpu_lab.js` plays the brains against each other (mean finishing place), `node test/sim_cpu.js` checks that every CPU move is legal under many rule sets
- **Rule memory** (v2.5): every game keeps its settings on this device and starts the next room with them; "Reset to defaults" in the lobby settings clears them
- **Rule changes during a game** (v2.5): the host opens Game → Change the rules; each item says whether it applies at once, from the next round, or cannot be changed (seats, jokers, chips)
- **End the game by vote** (v2.5): anybody asks, at least 3/4 of the players must agree; the standings so far are shown. Works in every game
- **Watching after you are out** (v2.5): a player who has gone out sees the whole table (nobody's hand, as a spectator would)
- **Rank colours, log icons, chat avatars, full-screen button, realistic card texture** (v2.5): ranks are coloured and also marked with a shape and a word (colour-blind safe); the realistic texture is a per-player switch in Settings → Appearance
- **New Daifugo rules** (v2.5): banned finishes (2, Joker, ♠3, 8-cut, 11-Back, revolution: off / easy / strict, optionally counting cards thrown away by 7-Pass / 10-Discard), Ambulance (9-9), Sandstorm (3-3-3), Lucky Seven, Rokurokubi (6), Grand Revolution, Coup, how many cards 7-Pass / 10-Discard move (any / exact), a balanced deal
- **One tap for the only play** (v2.5): when a pair, a triple or a sequence can be played in only one way (binds included), tapping one card lifts all of them; whoever receives 7-Pass cards sees a small effect
- **Choosing cards on the table** (v2.5): the card exchange, 7-Pass and 10-Discard no longer open a pop-up with small chips; you tap the cards of your real hand (they are lifted like a play) and press the button at the bottom right; 7-Pass has a button for who gets the cards. There is **no time limit** while cards are chosen for the exchange, 7-Pass, 10-Discard or 12-Bomber
- **Fox cards** (v2.5): a card design for icons and backgrounds that needs a password; when the room leader keeps a design for the room, the others need no password
- **Anonymous Survey (匿名アンケート)** (v2.7; v2.8: 2 to 10 players) on a round table (CPUs fill the empty seats). A casino-style roulette in the middle picks the asker (every player's icon and name, equal chances, a slow clean stop); the asker has a time limit (countdown) to write a question - YES / NO is the standard, "Extended" gives 2-4 choices, free text or a % slider. Everybody answers in secret on a big card; the cards gather in the middle. The result is ranked from the minority up (YES / NO huge left and right, the slider shows the average first, every free-text answer can be read). Nobody can tell who asked or who answered. Room settings: time to write, time to answer, whether the asker answers too, rounds, CPU speed
- **Party-game base** (v2.7, `175_party_base.js`, `551_party_ui.js`): the parts every party game shares - phase deadlines that survive a host takeover, secret per-seat data, ballots that only count (never name) who answered, the countdown pill and the pile of cards. Word Wolf and Werewolf will use them
- **Genre folders** (v2.7): the game list on the first screen and in the lobby is in three folders (`GENRES` in `420_home_and_lobby_screens.js`): Everybody, Two-player and Face to face. A tap opens one folder (the others close); a closed folder shows the name of the chosen game that is inside it. Games that are not ready are shown as "Coming soon" (Speed, Othello, Chess, Shogi, Match Out, Word Wolf, Werewolf); Exploding Kittens is an external link (`GAME_LINKS.nekobaku`, empty until its address is given, so it shows "Coming soon" for now)
- **Icons next to names** (v2.7): the other players' icons are on the table plates (also on phones, smaller than your own), in the standings, in the results and in the lists
- **Othello, Chess and Shogi** (v2.8; engines `260_lib_othello_engine.js`, `262_lib_chess_engine.js`, `264_lib_shogi_engine.js`, boards in `261/263/264_lib_*_ui.js`, the shared base in `266_board_game_engine.js` and `553_board_table.js`): two players or one against a CPU. Every game has a folded rule box in the lobby (switches, rows of choices and one-by-one pickers: castling, en passant, promotion, repetition and so on) and the host's choice is shown to everybody. Shogi keeps the pieces in hand fixed at the bottom right; all three boards use as much of the phone screen as possible.
- **Real clock for the board games** (v2.8): an official-match timer next to the normal "adds up" limit; the Shogi-style analog clock and a small digital readout are both shown.
- **Ready / play again** (v2.8, `441_ready_and_play_again.js`): every game starts when everybody has pressed "Ready" (a button fixed at the bottom); "Play again" works the same way with the icons of those who agreed above the button, and one "no" returns everybody to the lobby.
- **Template rooms HAFY1 to HAFY10** (v2.8, `340_template_rooms_and_the_name_rule.js`): each row has a "Connect" and a "Watch" button; "Create room" opens the free HAFY with the smallest number (a private room only when all ten are taken).
- **Taking a CPU seat in a running game** (v2.8, `442_seat_at_the_next_round.js`): a guest or spectator asks, the host approves, and the person sits at the NEXT round on the lowest CPU number (nobody sees a hand halfway).
- **Pins** (v2.8, `443_pins.js`): a round button right of the status line opens the emoji list; the pin comes out of the player's own name plate as a speech bubble; players only; a 5 second cool-down.
- **Chat additions** (v2.8, `300_chat_typed_messages_every_game_and.js`): the host can block a person (spectators too; the block lasts for the room), quick phrases and stamps appear in the chat history, spectators have a phrase button, and a typing mode keeps the table visible above the keyboard.
- **Versus record** (v2.8, `444_versus_record.js`): how many times you played each person, per device and counted by name, under the names in the lobby.
- **Anonymous Survey for two** (v2.8): the seat setting goes down to 2; the survey warns everybody when a screenshot key is pressed (only a keyboard can be seen; a phone's screenshot is invisible to a web page).
- **Game list** (v2.8): Mahjong is a link; Go is listed as "Coming soon". Opening the game in an app's built-in browser (LINE etc.) shows a warning each time.
- **Zaka and Zaka mode** (v2.9, `182_zaka_wallet.js`, `445_zaka_ui.js`, `153_i18n_v29_tables.js`): Zaka is play-money kept on the device (5,000 to begin with since v3.0, when every wallet was set to 5,000 once: `zakaMigrate` and the mark `dfg.zkrv`; terms with a check box once per player; betting for real and cashing out are forbidden). A button at the top of the menu switches the device to Zaka mode: the HAFY rooms become ten tables (JOKER, BLITZ, MAVERICK, PHANTOM, ROGUE, VORTEX, NEXUS, ECLIPSE, APEX, MIRAGE) with the same template-room mechanism, only the games in `ZAKA_GAMES` can be chosen, Blackjack and Roulette (coming soon) exist only in this mode, Mahjong stays an external link, and the screen gets a casino look (`html[data-zaka]`) with a ZAKA mark in the top bar. In a Zaka room the stake of every player is taken from his own Zaka when the game begins and what he has at the end is paid back.
- **Slot & Pachinko stores ACE1-ACE5** (v2.9 store model, v3.0 machines; `183_hall_model.js`, `448_hall.js`, `449_hall_ui.js`): the store model (settings that change at 10:00 JST, ledger / data counters, ranking, the spare-store rule), the store screen and the machines exist: a slot machine (`446_slot_engine.js`, `447_slot_ui.js`: three reels, swipe lever, three stop buttons, pull-in, GOGO lamp, bonuses) and a pachinko machine "Ace Falls" (`446_pachi_engine.js`, `447_pachi_ui.js`: a physics board, a liquid crystal, jackpot rounds and a rush). They are paid and counted in Zaka (1 medal / ball = 1 Zaka x the rate 1 / 5 / 10 / 50 chosen at the machine); see `docs/spec_slot_pachinko.md`. The stores are still listed as "Coming soon" and can not be entered until the release that opens them (`ACE_OPEN = false` in `183_hall_model.js`; the tests open them with `__DFG.setAceOpen(true)`).
  - Pachinko cabinet (`447_pachi_ui.js`, `app.css` `.pcm-*`): the screen is laid out like a real machine: a marquee crown with the machine number, a top lamp unit (CALL = the rules, the Zaka / OUT 7-segment displays, a bar graph of the balls on the board), a ball-lending unit at the left (the rate keys, full screen, fit / tall, sound), the board in a red frame, the upper tray and the lower tray (the balls that are paid pile up in the upper tray and overflow into the lower one; AUTO and FAST are on the lower tray) and a round handle at the lower right. The handle is turned with a finger round its middle (or with the arrow keys): the further clockwise, the stronger the shot; the first part of the scale is the left / middle shot, the gold part (from 75 %) the right shot (`pachiHandle` in the engine). While a jackpot round runs, the knob turns by itself into the gold part and the machine shoots to the right. A machine starts with the whole machine fitted into one phone screen ("fit"); "tall" shows a bigger board and the page scrolls.
  - Sounds: every sound of the machines has a name; a file `art/audio/NAME.mp3|wav|ogg` replaces the synthesised stand-in at the next `python3 build.py` (see `art/audio/README.txt`). Tests: `node test/v30_slot_engine.js`, `node test/v30_pachi_engine.js`, `python3 test/v30_slot.py`, `python3 test/v30_pachi.py`, `python3 test/v30_pins.py`, `python3 test/v30_bet.py`, `python3 test/v30_audio.py`; the numbers of the machines can be simulated with `tools/slot_sim.js`, `tools/slot_rtp.js`, `tools/pachi_sim.js`, `tools/pachi_rtp.js`.
- **Jackpot pop-out over the whole page** (v3.0, `447_hall_pop.js`, `app.css` `.slm-pop`): at a slot BIG / REG / rush (`slPop` in `447_slot_ui.js`) and a pachinko jackpot / rush (`pcPop`) one fixed layer (8 elements, CSS only, removed after 2.9 s and by `hallAudioPanic`) shows a flash, rays and rings in gold / blue / orange from the middle of the machine's screen; the slot's pictures are `sp_char` / `sp_big` / `sp_reg` / `sp_rush` (stand-ins: the pachinko's `pop_*`; none: light only). A bright band also runs once across the screen (`.shine`). Not made for "reduce motion". List of pictures: `docs/pachinko_effects_asset_spec.md` (4-2) and `art/pachi/README.txt`. Test: `python3 test/v30_pop.py`.
- **More sounds** (v3.0, `447_hall_audio_more.js`): `zk_up` / `zk_down` / `zk_neg` (a Zaka settlement, played 0.7 s after the toast by `zakaSettleSound` from `zakaSettle`), `zk_raise` (each answer of the raise before the deal at a Zaka table, one note higher each time; from `sfxView`, log kind `raised`) and `zk_pot` (when the raise phase ends), `hl_seat` / `hl_up` (a machine seat). They use the machines' mixer (`HSD`: priority, least gap, plays at once); a poker raise keeps its chip. Replaceable by files like the others (`art/audio/README.txt`). Test: `python3 test/v30_sound2.py`.
- **Brighter machines** (v3.0, `app.css`): the slot's screen while it waits (`.lc-bg`, three layers of light: pink, teal and blue-violet) and the GOGO lamp before it lights (`.slm-lamp`: a violet-to-teal glass, gold stars, teal bulbs) are colourful. It is static colour only: no new animation, the lit lamp still differs by letter size, filled stars and the glow (not by colour alone). The pachinko cabinet keeps its colours (red jewel push button, gold crown, rainbow side lamps). Test: `test/v30_color.py`.
- **Promo banner at the top of both home screens** (v3.0, `432_home_promo.js`, `162_i18n_v30_promo.js`, `app.css` `.promo` / `.pm-*`): three pictures (Go, the Zaka rating tables, the Pachinko / Slot stores; the third only while `ACE_OPEN`) that cross-fade every 5 seconds, marked PR, with a stop / resume button and three dots. Tapping a picture goes there (Go: leaves Zaka mode and chooses Go; the others: Zaka mode, after the terms, and scroll to the table list / the stores). It is changed in place by one timer (nothing typed is lost) and holds while the page is hidden, the mouse is on it or a keyboard user is inside it; with "reduce motion" it starts stopped. The pictures are inline SVG (the fox uses the machine's cut-in `cu_fox` when present); texts are `promo.*` keys. It is separate from the fixed bar at the bottom (`#ad`, `360_sound_effects.js`). Test: `python3 test/v30_ad.py`.
- **Speech bubbles on one layer** (v2.9, `431_bubble_layer.js`): a quick phrase, a typed line, a pin and a spectator's phrase are drawn in `#bubl` above the whole page and placed by the plate of the player they belong to (the top or bottom of the screen when there is no plate), so they are never hidden by a board or a window; pins bob inside the bubble.
- **Long games do not drop guests** (v2.9): a message longer than about 9 KB is sent in pieces (`sendTo` / `ckRx` in `270_p2p_networking_peerjs_webrtc.js`, only to a guest that announced `ck` in its join message); the standby copy of a board game carries the position and the moves instead of the list of positions (`BrdGame.packKey` / `histRebuild`) and the last 60 log lines; the host sees a stalled line (`connBacklog`). The host gets a warning notice when a player's line gets unstable (`linkHostWatch` in `390_connection_quality.js`).
- **Checking a new game** (v2.9): add the game to `GAME_LIST` and run `python3 test/v29_gamecheck.py` (a host and a guest play each game; it checks that the table moves, that no message is large, that the standby copy wakes up and that nobody is dropped; a game that is led by a person goes to `NOAUTO` in that file) and, for a board game, a whole-game stress of its engine like `node test/v29_shogi_stress.js`.
- **Hand-over documents** (v2.8, `docs/`): prompts for the engines that are still to come (`chatgpt_prompt_matchout.md`, `chatgpt_prompt_go.md`) and for the external game (`claude_prompt_naoki_explosion.md`).
- Chat stamps, bilingual rulebook, EN / JA toggle
- Independent Table / Color Scheme / Typography themes

日本語: 大富豪をブラウザで遊べる単一HTMLです。サーバー不要で、GitHub Pagesに置くだけでオンライン対戦できます。

## Put it online with GitHub Pages

1. Create a new repository on GitHub and push this folder to the `main` branch.
2. Open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**. The included workflow `.github/workflows/pages.yml` deploys `index.html` on every push.
   - Alternative without Actions: choose **Deploy from a branch → main → / (root)**.
4. Your game is live at `https://<user>.github.io/<repo>/` after a minute or so.

## Play online

0. Quick start: press a **template room** (HAFY1, HAFY2 or HAFY3) on the menu. If nobody has opened it you become the host, otherwise you join the host who did.
1. The host opens the page, sets the rules and presses **Host a room**. A 5-character code and a share link appear.
2. Friends open the link (or enter the code) and press **Join**. Empty seats are filled with CPU players when the host starts.
3. If someone drops, a CPU takes over. They can rejoin with the same browser while the game is running.

The page must be served over **HTTPS** (GitHub Pages is). WebRTC does not work inside sandboxed previews such as the Claude Artifact viewer; solo play against CPUs does.

### Connection stability

Connection brokering uses PeerJS's public cloud server. To make joining reliable:

- Several public STUN servers **and public TURN relays** are configured, so players on mobile carriers or strict routers can still connect (a relay carries the game when a direct link is impossible).
- Opening a room and joining a room are **retried automatically** (the host up to 5 times, a guest up to 4 times), each step with its own time limit, and the screen says "Connecting… (try 2/4)". Only then an error that says what went wrong (matchmaking server / direct link / host did not answer) is shown.
- Room codes are cleaned up: lower case, full-width letters from a Japanese keyboard, spaces, and a pasted room link all work.
- The host re-registers the room with the matchmaking server whenever that link drops (also when the phone wakes up), and a guest coming back to the page checks the connection immediately.
- If it still fails: keep the host's page open with the screen on, switch Wi-Fi / mobile data on either side, or use your own servers with query parameters:
  - own signalling server: `?peerhost=signal.example.com&peerport=443&peerpath=/&peersecure=1`
  - own TURN relay: `?turn=turn:turn.example.com:3478&tuser=name&tpass=secret` (several URLs may be separated by commas)
  - `?relay=1` forces everything through the relay (for testing)

## Blackjack rules notes

- 1 to 7 seats against the dealer, 1-8 decks (shoe reshuffled by a cut card), the rules follow the usual casino / Switch-style tables and are all switchable in the lobby: Blackjack pays 3:2 (or 6:5 / 2:1), dealer stands on soft 17 or hits it, Double Down on any two cards / 9-11 / 10-11 / off (also after a split), Split up to N hands (re-splitting Aces optional), Insurance, Surrender, Five-card Charlie.
- Bets are made with colour-coded chips (5 / 10 / 25 / 50 / 100 / 500 / 1000 / 5000), the starting chips, the table minimum and maximum and the number of hands are set in the lobby. Hint button: the basic-strategy move for your hand against the dealer's up-card.

## Poker rules notes (Texas Hold'em)

- 2 to 8 seats, a dealer button with small and big blind that move every hand, two hole cards each (face down; only your own are shown) and five community cards (flop 3, turn 1, river 1) with a betting round before each. Best five of seven cards; ranking Royal Flush … High Card; ties split the pot (odd chip to the first winner left of the button). All-in players create **side pots**: every pot is shown and paid to the best hand among the players who paid into it.
- Betting: **Fixed limit** (a bet is one big blind before the turn and two after it, with a raise cap of 2-4 per round) or **No-limit** (slider and the buttons Min / ½ Pot / Pot / All in). Blinds and starting chips are set in the lobby; the game ends after the chosen number of hands (0 = no limit) or as soon as only one player has chips left. A player with no chips left is out; the final ranking is by chips.
- The table shows the pot, the chips each player has bet in front of their seat, the hand name once the cards are known, and, at the showdown, the winning five cards glow gold. **Hint** shows your chance of winning (a quick simulation) and what a careful player would do. God Mode can add / remove chips; original rules work as everywhere.
- The ace plays high or low (A-2-3-4-5 is the lowest straight); K-A-2 around the corner is not a straight.

## Sevens rules notes (七並べ)

- 3 to 6 seats, one 52-card deck (no Jokers) dealt out. The four 7s open the four rows (♠ ♥ ♦ ♣); on your turn lay a card of the same suit one rank above or below a card on the table (A is low). The player with the Diamond 7 starts. **Lay the 7s first** (default on) puts all four 7s on the table before the first move; off: the Diamond 7 has to be laid first and the other 7s are played like any card.
- **Passing**: every player may pass 1-5 times per round (default 3; the dots next to each player show how many were used). The pass after that puts the player out of the round (the game asks before the last pass): the whole hand goes onto the table, **face up** (laid where it belongs, the rows go on through it) or **face down** (it blocks the rows, nobody can play past it).
- A round ends when only one player is left or nobody can lay a card any more. Places: the players who went out in that order, then those who still hold cards (fewer first), then the ones who were out of the round (the first is last). Points: seats − 1 for first place down to 0 for last; the game runs for the chosen number of rounds.
- Same tools as the other games: online rooms (a guest never gets anyone else's hand), CPU Normal / Advanced (Advanced keeps blocking cards back and holds a pass in reserve), time limit, chat, My rule, God Mode (points only), assist (playable cards glow / hint), special-card design for the hand.

## Napoleon rules notes

- 3 to 8 players (set in the lobby). 52 cards plus the optional Joker are dealt evenly and the rest (at least two) is the kitty: with five players 10 each and a kitty of 3 (2 without the Joker). The default lowest bid goes from 13 (3-5 players) down to 12 / 11 / 10 for 6 / 7 / 8 players and can be set from 8 to 19. Role points are fixed per role (Napoleon +2, adjutant +1, each coalition player −1), so the score sum is zero only with five players; Pt betting always pays out exactly what was lost. A bid is a number of picture cards (A K Q J 10 = 20 in total) plus a trump suit or no-trump; equal numbers are ranked ♣ < ♦ < ♥ < ♠ < NT.
- Strength (as in Trump Stadium): Almighty ♠A > right Jack (trump Jack) > Same Two > left Jack (the other Jack of the trump's colour; it stays a card of its own suit) > trump A K Q 10 … 2 > led suit A K Q J 10 … 2 > other suits (cannot win) > Joker (weakest). The Joker's place is a setting: strongest / next after the Almighty / next after the left Jack / weakest (default). Yoromeki: ♥Q beats ♠A when both are in the same trick. Same Two: when every card of a finished trick is of one suit and one of them is a 2, that 2 wins (strength selectable). Follow suit is required; the Joker is exempt, and a Joker that leads demands the trump (or the leader names a suit - a setting).
- When a trick is taken, the table shows **why** in a big label: Almighty / Yoromeki / Joker / Right Jack / Left Jack / Same Two / Trump / Lead suit (a one-shot pop, nothing loops).
- The Napoleon discards, may change the trump for +1, and names the adjutant by a card, as “first trick winner”, or plays alone. Scores, minimum bid and every special rule (Same Two, Yoromeki, Joker handling, Almighty, …) are switchable.

## Rules notes

- **8-Revolution**: playing three or more 8s triggers a revolution in addition to the normal 8-Drop (this is how the option is interpreted here).
- **Capital Fall**: if last round's top player does not finish first, they drop to last place.
- **J-Back**: a second J reverses the strength order back.
- Round 1 is led by the holder of the Diamond 3; afterwards the previous last place leads.
- **12-Bomber**: the player of a 12 names one number (3 to 2, or the Joker; the number, not the suit) and everybody, the player included, throws every card of that number away (as read from several rule sites: the declared number is removed from all hands; the thrown cards are shown face up). A player may also name nothing.
- **Gekokujo (Revolt)**: if last round's Daihinmin is the first to go out, the round ends at once and the ranks are turned over: Daifugo and Daihinmin swap, and so do Fugo and Hinmin (the middle stays).
- **Change Seats**: before every deal everybody sits down again by rank, as at a real table (Pagat's main variant): going round the table in the order of play it runs Daihinmin (leads), Hinmin, ... Fugo, Daifugo, so the Daifugo sits right before the Daihinmin. A table is a ring, so the host keeps seat 1 and the others turn round with it. Some groups seat the Daifugo on the other side and let the Daifugo lead; that variant is not included. Needs 3 players or more.
- **Same Two (Napoleon)**: whether it works when a Joker is in the trick is a switch (off by default).

## Development

The page is assembled from `src/` by a tiny script:

```
python3 build.py          # writes dist/index.html
cp dist/index.html index.html
python3 tools/make_art.py # after adding or changing a picture in art/ (see art/README.md)
python3 build.py --no-art # a build without the painted special cards (much smaller)
# the version on the first screen comes from the file VERSION: the right number counts the deliveries, the left one goes up after a big change
```

Tests (Node 18+, Python 3 with Playwright):

```
node test/counts.js       # card counts and deck checks
node test/sim.js          # 300 random full Daifugo games, rule invariants
node test/bj_sim.js       # Blackjack engine: unit checks and about 100k hands (house edge about 0.5 %)
node test/pk_sim.js 300   # Poker engine: hand ranking, side pots, 300 random games (+ a God Mode fuzz), chip conservation
node test/nap_sim.js 6    # random full Napoleon games with 3-8 seats (SEATS=n to fix it) + unit checks (keep the count small)
node test/scenarios.js    # hand-written rule scenarios
node test/i18n_check.js   # EN/JA key parity
python3 test/v30_zreset.py   # the one-time reset of every wallet to 5,000 (a new player begins with 5,000; a device with the mark is left alone; a stake left on a table is dropped)
python3 test/v30_color.py   # the colour of the slot's screen and lamp: still (also with reduce motion), the lit lamp still differs, 360 / 390 / 430 px, the pachinko keeps its colours
python3 test/v30_pop.py   # the page-wide pop-out of a jackpot: layer, colours, pictures, light, reduced motion, removal
python3 test/v30_sound2.py   # the Zaka / Zaka table / machine-seat sounds: render, mixer limits, when they are asked for, the poker chip kept
python3 test/v30_ad.py   # the promo banner: 5-second change, PR, stop button, dots, hold, tap targets, first screen, EN / JA, layout from 320 px to desktop
python3 test/v29_gamecheck.py   # every game in GAME_LIST: a host and a guest play, message sizes, the standby copy, no drop (run it whenever a game is added)
python3 test/v29_net.py   # long messages in pieces, a whole Shogi game between two pages, the host's warnings for an unstable line
node test/v29_shogi_stress.js 60   # the Shogi engine: whole random games under every rule and handicap, text round trips
python3 test/smoke.py     # UI smoke test
python3 test/net_mock.py  # two-browser lobby/game sync with a fake PeerJS bridge
python3 test/net_nap.py   # host switches the game in the lobby, guests follow, a Napoleon round is played
python3 test/net_pk.py    # Poker host + guest: lobby sync, hole cards stay private, a full game to the final ranking
node test/local_rules.js  # Daifugo local rules (12-Bomber, 9-Reverse, foul finish, no passing): hand-made scenarios
node test/v23_rules.js    # Daifugo v2.3: 10 + Joker, every card of a stair, Instant Capital Fall, Gekokujo, Change Seats, full games
node test/sv_sim.js 400   # Sevens engine: random games (CPU and time-out moves), card conservation, places and points
node test/sv_strength.js  # Sevens: Advanced CPU against Normal CPUs
python3 test/sv_ui.py [phone|pc|land] [en|ja]    # Sevens UI flow: lobby (3-6 seats), table, laying cards, results
python3 test/sv_burst.py [phone|pc] [en|ja]      # Sevens: the last pass is asked first, the hand goes face up / face down
python3 test/sv_misc.py [phone|pc] [en|ja]       # Sevens: rulebook, God Mode, my rule, chat, settings, side panel
python3 test/net_sv.py    # Sevens host + guest: settings sync, private hands, a full round, next round
python3 test/local_ui.py [phone|pc] [en|ja]      # Daifugo "Add local rules" panel, 9-Reverse on the table, no-pass button
python3 test/tips.py [phone|pc|land] [en|ja]     # menu tip bubbles: shown every time, a tap removes them
python3 test/cut_ui.py [phone|pc] [en|ja]        # 8-Drop / Spade 3 Counter: the cards stay visible with the effect named
python3 test/overlap.py   # overlapping special cards: edges and ornaments never poke through the card in front
python3 test/bj_ui.py [phone|pc] [en|ja] [seats] [art] # Blackjack UI flow with screenshots
python3 test/pk_ui.py [phone|pc|land] [en|ja] [seats] [fixed|nolimit] [art] # Poker UI flow: buy-in, blinds, deal, bet / raise presets, hint, showdown, results
python3 test/art_check.py # every card has its picture or is drawn as a normal card
python3 test/nap_ui.py    # Napoleon UI flow (add `greedy` so the human becomes Napoleon)
python3 test/nap_seats.py 8 phone ja # Napoleon with 3-8 seats: lobby stepper, one full round, screenshots
python3 test/perf.py napoleon 14 4 phone /abs/path/index.html # frame times with a 4x slower CPU
python3 test/net_flaky.py # flaky network: automatic retries when joining / opening a room, full-width codes, pasted links
python3 test/assist_room.py # the room-level switch for play assist
python3 test/final_ui.py pc|mob # Pt, God Mode, original rules, piles, hand sorting (desktop / phone)
python3 test/special_cards.py phone|pc # special cards: the notice on every switch-on, decline keeps normal, nothing is stored
python3 test/cards.py out.png 130 S14,X # card faces (CARDS=classic for the normal design)
python3 test/dfg_bet.py phone # Daifugo hand sort + Pt betting
python3 test/inv_look.py  # Revolution / 11-Back table look
python3 test/ring_shots.py [names] # screenshots of the round table for several seat counts and screen shapes
python3 test/v22_net.py      # chat + spectator over the fake PeerJS bridge: spectator refused in the lobby, accepted in a game, viewpoint switch, chat privacy, reconnect, host back to the lobby
python3 test/v22_net_games.py # a spectator in each of the five games
python3 test/v22_net_look.py  # the room's shared background / card design, the special-card notice for guests and spectators
python3 test/v22_tmpl.py      # template rooms: free / opened / in a game, the first to press opens, a simultaneous press, the "2世" name
python3 test/v22_tmpl_shots.py # screenshots: the menu list, the info screen, the name lock and its confirmation
python3 test/v22_look.py      # the background picker, the full-screen thanks, nothing stored
python3 test/v22_back.py      # the phone back button (dialogs, chat, quick chat, leaving a game)
python3 test/v22_ui.py        # hand size bar, sort button, selection darkening, quick chat and chat panel
python3 test/v23_bomber_ui.py # 12-Bomber: naming a number
python3 test/v23_ad.py        # the ad bar: sizes, scrolling, buttons under it stay pressable, keyboard, dialogs
python3 test/v23_lobbychat.py # lobby quick chat: the fixed button, the list, bubbles dropping in
python3 test/v23_reseat_ui.py # Change Seats on the real screens: seats, a guest and a spectator follow their people
python3 test/v23_net_kick.py  # kick / ban / join notices over the fake PeerJS bridge
python3 test/v23_dfg_ui.py    # chooser for readings, 10-Discard face up, auto-skip, new local rules in the lobby
python3 test/v23_icons.py     # user icons
python3 test/v23_picker.py    # the background picker's bottom row
python3 test/v23_sfx.py       # sound effects: what is played when, the switch and the volume
python3 test/v23_koikoi.py    # Koi-Koi external link + rules button
python3 test/v23_layout.py    # layout stability (sort buttons, Assist)
node test/sim_rules.js       # v2.5 rules: banned finishes, 7-Pass / 10-Discard counts, Ambulance, Sandstorm, Lucky Seven, Rokurokubi, Grand Revolution, Coup, balanced deal
node test/sim_cpu.js         # CPUs (all levels) under many rule sets: every move legal, every game ends, no card lost
node test/cpu_lab.js 60 5 5 oldN,newN,newA,prem   # the CPU lab: mean finishing place of each brain over whole games (the old v2.4 brain is test/cpu_old150.js)
python3 test/v25_rules.py    # rule memory, rule changes during a game, the end-game vote, ranks, chat avatars, full screen
python3 test/v25_watch.py    # watching after you are out
python3 test/v25_fox.py      # fox cards: password, icon, background, room design
python3 test/v25_dfg.py      # one tap for the only play, 7-Pass effect, new local rules in the lobby
python3 test/v25_resume.py   # resuming a game that was stopped
python3 test/v25_xch.py      # the card exchange, 7-Pass and 10-Discard chosen on the table, no time limit
python3 test/v25_cpu.py      # the Premier level: lobby, labels, a whole game against Premier CPUs, other games fall back to Advanced
python3 test/v26_survey.py   # Anonymous Survey: roulette, composer, answering, results, takeover, spectators, privacy of the views
python3 test/v26_icons.py    # icons next to names (tables on phones, standings, spectator chips)
python3 test/v26_genres.py   # the genre folders on the menu and in the lobby
python3 test/v28_rooms.py    # HAFY1-10 rows (Connect / Watch), "Create room" takes the lowest free HAFY
python3 test/v28_ready.py    # ready-up and play again in every game
python3 test/v28_seat.py     # taking a CPU seat in a running game with the host's approval
python3 test/v28_pins.py     # pins: button, panel, cool-down, bubble from the name plate
python3 test/v28_chat.py     # chat block, quick phrases in the history, spectator phrases, typing mode
python3 test/v28_vs.py       # versus record
python3 test/v28_clock.py    # real clock of the board games
python3 test/v28_othello.py  # Othello (also v28_chess.py, v28_shogi.py, v28_rules.py / v28_rules.js for the rule options)
python3 test/v28_survey2.py  # Anonymous Survey with two people and the screenshot warning
python3 test/v28_overflow.py # overflow audit of every new screen at phone sizes (JA / EN)
```

Fonts (Shippori Mincho, Zen Maru Gothic) load from Google Fonts with system fallbacks.
