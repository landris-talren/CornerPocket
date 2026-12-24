# Corner Pocket 0.9.0

**Update both players and spectators through /xlplugins.** The new physics change shot outcomes. Older clients can finish their own games and appear as older games in the directory.

## Table and sound

All six pockets have dark leather surrounds and recessed openings. A glancing ball can rebound off a rounded jaw, while a clean shot drops into the pocket. The table stays overhead.

The floating **Play Pool** and **Resume Pool** buttons use a fixed layout and stay anchored through small camera shifts. The prompt follows a camera pan and resets when you switch tables.

The plugin includes real recordings of cue strikes, ball collisions, cushion rebounds and pocket drops. Hard and soft hits use different samples. Intensity follows impact speed and stereo position follows the ball. Audio plays through the default Windows output device during practice, online games and spectating.

The CC0 recordings come from Hankof, AmberdeMeillon, harrisonlace, mccarthy@bedmas.com and Yarmonics on Freesound. Audio-Credits.txt in the download links to each recording.

Use **Sound** below the board or in **/cpool local** to change the volume. The default is 65%. Set it to zero to mute. Your preference is saved. Hiding the board suppresses new sounds.

## See players and watch live

- Open **/cpool** to browse 24 public tables. Each card shows both seats. Gold highlights the player whose turn it is. Hover over a card to read full names.
- Click **Watch** on a full table at any point in the game. You can see the current layout and follow each shot from overhead. The live view may trail the players slightly. **Stop watching** or close the window to return without disrupting either player.
- For a nearby furnishing, click **Table info** above it or **Nearby table** in the room browser. This opens a separate listing for that specific table. Stay nearby to keep watching.
- The lobby starts you with a random guest alias. Edit **Display name**, click **Use character name** or pick **Random alias** before playing. The name is used for both room and walk-up games until you change it, log out or reload the plugin. Display names are unverified and may be shared by multiple people. Spectators do not publish a name or occupy a seat.

## Ball motion

Short pulls give finer control over soft shots. Full power reaches a break speed of about 8.6 m/s. The simulation checks when each ball reaches another ball, a rail or a pocket jaw within each 1/240 second step. A tight group of balls compresses and releases together on impact.

The cue ball slides into a natural roll. Draw wears off with distance and follow carries the cue ball forward after impact. Side spin affects cuts and bank angles. Simultaneous contacts share momentum on a break, and slow rolling balls hold their direction as they stop. The guides account for power, vertical spin and side spin at the first contact.

## Play in an online room

1. Both players update Corner Pocket through **/xlplugins**. The GitHub repository URL stays the same.
2. Type **/cpool** or click **Rooms** next to **Play Pool** over a nearby table. Choose **The Lounge**, **Velvet Room**, **Blue Hour** or **The Loft**. Each room has six tables. The room count shows seated players out of 12.
3. Pick **Eight-ball** or **Nine-ball** and click **Start** on an empty table. The first player breaks. Your friend chooses the same room and table and clicks **Join**. The second player automatically uses the host’s rules. If you both click Start together, the first seat determines the rules.
4. The rack starts automatically. Shots sync without chat, a party or an invite code. Click **Leave game** and confirm to return to the room.

The 24 tables are public across worlds. Any player can take an open seat. **0 / 2** means empty, **1 / 2** means waiting for an opponent, and **2 / 2** means a game is in progress. The list refreshes about every four seconds while visible. Click **Refresh** to check immediately.

You can play in a room from anywhere you can open the plugin. No furnishing is needed. Changing territory or logging out ends your game. Closing the window while waiting releases your seat. During a game it hides the board. Type **/cpool** to reopen it.

Choose **Other modes & settings** or type **/cpool local** for practice, appearance, table settings, party invitations or direct play.

## Play together at the same table

1. Both players update Corner Pocket in **/xlplugins** using the existing GitHub repository.
2. Stand near the same Billiard Table in FFXIV and each click **Play Pool** above it. The first click opens a rack. The second starts the game.
3. The first player breaks. Corner Pocket sends each shot automatically over the internet. You do not need a party, chat messages, an invite code, a shared network, a browser or a separate login.

Eight-ball is the default. For nine-ball the first player can select **Nine-ball** in **/cpool local** and click **Play Pool online**. The other player can just press the floating button. Both players get the first seat's rules.

Only two seats are available per table. Closing the waiting window cancels the search. After the match begins, the X hides the board and **Resume Pool** reopens it. Use **Leave game** to release the table, or walk more than 6.5 yalms away for six seconds. Waiting times out after 2½ minutes. A disconnected seat expires within 45 seconds of its last heartbeat. If someone leaves, both players can start a fresh rack.

## Online service

Corner Pocket runs its own [table relay](https://corner-pocket-tables.kindheartedsong5.chatgpt.site/health). No installation or visit is needed. Opening the room browser requests public seat counts, display names, turns, rule sets and temporary rack IDs. Joining sends a public table number for room play. Physical tables stay out of the directory and use a hashed identifier based on the world, territory, house and table location or marked slot. Both online modes send your chosen display name, a random seat credential, game mode, turn, layout and shots. Anyone with the table identifier can request the listing and watch the game. Viewers receive names, the latest shot and its starting layout. Seat credentials stay private. The plugin only shares your character name if you choose it as your display name. It sends no game login details or chat contents to the service. Like any internet service, the host sees network metadata including your IP. Matching uses a shared table identifier and does not verify in-game identity or proximity on the server.

The relay keeps temporary table state and the latest shot. Leaving deletes the rack. Abandoned records expire and are cleaned up on future joins. Use **/cpool local** for practice or the optional modes below without the relay.

## Top-down controls

- The table stays directly overhead in every game and preview. Resizing the window keeps its proportions. Previous camera preferences have no effect.
- Use **Appearance** to choose your cloth and cue finish. These settings are local.
- Click the upper-right **SPIN** disc. Aim high for follow, low for draw, or to either side for English off the cushions. Right-click the disc to centre the tip. Spin resets between shots.
- The view is rendered in the plugin window. The in-world furnishing is unchanged.

## Rolling balls

Update Corner Pocket through **/xlplugins** using the same repository. Numbers and stripes follow the surface as each ball rolls. The cue ball has six red spots so you can follow its rotation too. When a number finishes underneath a ball, hover over the stopped ball to identify it.

## Add to Dalamud

Copy this repository URL.

```text
https://raw.githubusercontent.com/landris-talren/CornerPocket/main/repo.json
```

1. If you installed the development build, disable it and remove its Dev Plugin Location first.
2. Open **/xlsettings** and select **Experimental**. Paste the URL under **Custom Plugin Repositories**, press **+**, enable the entry and save.
3. In **/xlplugins** refresh the list, search for **Corner Pocket** and select **Install**. Both players need the same version.

Built for Dalamud API 15. Third-party plugins are against FFXIV's rules and using them puts your account at risk.

## Take a shot

The dotted line leads to the cue ball's position at impact. The **gold arrow** shows where the object ball will go. The **white arrow** shows the cue ball's carom after contact. The arrows estimate initial directions. Spin decays in transit, and subsequent collisions and rail bounces can change the path. A direct shot can leave a short follow or draw path depending on how much spin reaches the object ball.

- **Pull and release**. Point in the direction of the shot. Hold the left mouse button and drag back along the cue. Release to shoot. A longer pull gives more power.
- **Lock and shoot**. Click to lock your direction. Pull down the right-hand meter and release. Alternatively, use the horizontal slider and press **Shoot**.
- Right-click to cancel the stroke or unlock aim. After a foul, place the cue ball on clear felt before aiming.

For seated players the X hides the window while the match stays active. **Leave game** ends your side. Changing territory, logging out or unloading the plugin ends the session. Both players should leave before starting a fresh match.

## Table detection

- Standard indoor housing item 44896 is checked within about 4.5 yalms. The nearest table gets the prompt. Use **Table settings** to hide it.
- Optional Stagehand support reads the visible local layouts reported by Stagehand and checks the position of the game's billiard model. For a custom model, name its main object **Pool Table**, **Billiard Table**, or prefix its name with **[Pool]**. It uses the object's origin as the table base. Allow a few seconds for updates. Only local JSON layouts up to 32 MiB are read. No layouts are changed or sent.
- Temporary Monarc stages and some custom tables may be invisible to this API. Stand against a long rail, face the centre with your character and type **/cpool mark** on each PC. This marks a local spot 1.35 yalms ahead. Manual tables use slot 1 by default. For multiple custom tables, agree on different slots and use e.g. **/cpool mark 2** at the second table on both PCs. Marks can be made from opposite sides. Both clients should use the same detection method and slot. Slots are scoped by world, territory and indoor house ID. Use **/cpool unmark** nearby to remove it. Outside housing, instances of the same territory may share markers.
- Corner Pocket has independent matches. It does not join native Monarc billiards sessions. Neither Monarc nor Stagehand is required for a regular furnishing. A venue may need both to display its stage.

## Play a rack

Choose **Practice / pass & play** to control both seats. Right-click again while unlocked to change ball-in-hand placement.

**Eight-ball**. The first legal pot claims a group, including on the break. Hit your own group first, then sink a ball or hit a cushion. Keep shooting when you legally pot one of yours. Fouls give the other player ball in hand. Clear your group before your eight-ball shot. Sinking the eight early or while fouling loses. There are no called pockets.

**Nine-ball**. Hit the lowest ball first, then sink a ball or hit a rail. A legal pot lets you shoot again. Pocketing the nine legally, including by combination, wins. A foul gives ball in hand and a fouled nine returns to the table. These house rules omit push-outs and the three-foul rule.

## Optional modes in /cpool

**Party chat mode** also supports spectating via manual chat messages. For automatic two-player play, use the floating Play Pool button instead. For party mode, form a party and have everyone open **/cpool** before the invitation. Party messages are visible to all party members.

1. Player one chooses **Party chat mode** and **Copy party message**, then pastes it into chat and presses Enter.
2. Player two clicks **Join party game**, then copies, pastes and sends the acceptance the same way.
3. Player one breaks. After **each shot**, copy, paste and send the new message for your friend to see the shot. The plugin reads party messages and never sends them automatically. Copying replaces the clipboard contents.
4. If a message is missed, use **Copy last message** and resend. Duplicate shots are ignored. Leave and start a new game if someone changes party, changes zone, or falls out of sync.

**Spectate**. Open the lobby before the invite. Choose **Watch rack** on the invitation before the first shot. Spectators see the same moves from the same overhead view. No outgoing messages are required. For online rooms or walk-up games, use **Watch** in the table listing at any time.

For a private connection without the relay, use **Direct multiplayer** on a trusted LAN or private VPN. On the host PC choose **Find my private addresses**, select the one reachable by the other PC, and press **Host here**. Share **Copy direct invite** privately. The second player pastes the invite into the masked box and clicks **Join invite**. The host breaks. No party messages are needed.

The single-use invite includes your private IP, temporary TCP port and random token. It expires after five minutes or one connection attempt. A private-network firewall may block the connection. Use the floating Play Pool button for automatic online play. Do not forward ports or share the invite publicly. Traffic is unencrypted at the plugin layer. Only moves and pairing data travel over the connection.

## Test status

Local checks cover simulated prompt shake at 30, 60 and 144 FPS, high-speed cuts, 72 hard breaks, shot replay, pocket jaws, all six clean drops, stereo mixing, muting and the overhead view. Live relay tests cover both seats and late spectators. In-game visuals and Windows audio playback still need verification in FFXIV.
