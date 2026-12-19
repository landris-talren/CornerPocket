# Corner Pocket 0.3.0

Play a rack of two-player eight-ball in FFXIV. Stand beside a Billiard Table and choose **Play Pool**. Type **/cpool** to open the game manually or mark a custom table.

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

The dotted line leads to the cue ball's position at impact. The **gold arrow** shows where the object ball will go. The **white arrow** shows the cue ball's carom after contact. They predict the initial directions of a centre-ball shot, before another collision or cushion. On a straight shot there is no sideways carom arrow.

- **Pull and release**. Point in the direction of the shot. Hold the left mouse button and drag back along the cue. Release to shoot. A longer pull gives more power.
- **Lock and shoot**. Click to lock your direction. Pull down the right-hand meter and release. Alternatively, use the horizontal slider and press **Shoot**.
- Right-click to cancel the stroke or unlock aim. After a foul, place the cue ball on clear felt before aiming.

The X closes the window while the match stays active. **Leave game** ends your side. Changing territory, logging out or unloading the plugin ends the session. Both players should leave before starting a fresh match.

## Table detection

- Standard indoor housing item 44896 is checked within about 4.5 yalms. The nearest table gets the prompt. Use **Table settings** to hide it.
- Optional Stagehand support reads the visible local layouts reported by Stagehand and checks the position of the game's billiard model. For a custom model, name its main object **Pool Table**, **Billiard Table**, or prefix its name with **[Pool]**. It uses the object's origin as the table base. Allow a few seconds for updates. Only local JSON layouts up to 32 MiB are read. No layouts are changed or sent.
- Temporary Monarc stages and some custom tables may be invisible to this API. Stand against a long rail, face the centre with your character and type **/cpool mark** on each PC. This saves a local marker 1.35 yalms ahead, scoped by world, territory and indoor house ID. Use **/cpool unmark** nearby to remove it. Outside housing, instances of the same territory may share markers.
- Corner Pocket has independent matches. It does not join native Monarc billiards sessions. Neither Monarc nor Stagehand is required for a regular furnishing. A venue may need both to display its stage.

## Play a rack

Choose **Practice / pass & play** to control both seats. Right-click again while unlocked to change ball-in-hand placement.

First legal pot claims a group, including on the break. Hit your own group first, then sink a ball or hit a cushion. Keep shooting when you legally pot one of yours. Fouls give the other player ball in hand. Clear your group before your eight-ball shot. Sinking the eight early or while fouling loses. These are casual house rules without called pockets or spin.

## Play a friend

Use the same build on both PCs. For internet play without a private network, form a two-person party and both open the lobby. Party messages are visible to all party members.

1. Player one chooses **Invite via party chat** and **Copy party message**, then pastes it into chat and presses Enter.
2. Player two clicks **Join party game**, then copies, pastes and sends the acceptance the same way.
3. Player one breaks. After **each shot**, copy, paste and send the new message for your friend to see the shot. The plugin reads party messages and never sends them automatically. Copying replaces the clipboard contents.
4. If a message is missed, use **Copy last message** and resend. Duplicate shots are ignored. Leave and start a new game if someone changes party, changes zone, or falls out of sync.

For automatic shots, use **Direct multiplayer** on a trusted LAN or private VPN. On the host PC choose **Find my private addresses**, select the one reachable by the other PC, and press **Host here**. Share **Copy direct invite** privately. The second player pastes the invite into the masked box and clicks **Join invite**. The host breaks. No party messages are needed.

The single-use invite includes your private IP, temporary TCP port and random token. It expires after five minutes or one connection attempt. A private-network firewall may block the connection. Use party mode if needed. Do not forward ports or share the invite publicly. Traffic is unencrypted at the plugin layer. Only moves and pairing data travel over the connection.

## Test status

The build passed 48 automated checks. It has not been tested in a running FFXIV client.
