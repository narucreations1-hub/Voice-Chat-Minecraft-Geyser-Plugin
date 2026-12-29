# VCMC Java/Geyser Plugin 3.0.7

<div align="center">

<img src="https://antoic.com/icons/vcmc.png" width="110" alt="VCMC logo">

**Proximity voice chat for Java servers and Bedrock players connected through Geyser**

[Download VCMC](https://antoic.com/app.html) · [Documentation](https://antoic.com/docs/vcmc.html) · [Changelog](https://antoic.com/changelog/vcmc/) · [Discord](https://discord.gg/HA5gKcpsaq)

[![Version](https://img.shields.io/badge/VCMC-3.0.7-5865F2)](../../releases/latest)
[![API](https://img.shields.io/badge/Paper_API-1.20%2B-DBA53A)](https://papermc.io/)
[![Geyser](https://img.shields.io/badge/Geyser-Compatible-2D88C9)](https://geysermc.org/)

</div>

## Download

- **[Latest plugin .jar](../../releases/latest)** (Java servers, with or without Geyser)
- Bedrock server without Java? Use the [VCMC Addon for servers](https://github.com/narucreations1-hub/Voice-Chat-Minecraft-Bedrock-VCMC-Addon/releases/latest/download/VCMC-SERVER.zip) instead.

> GitHub's green **Code > Download ZIP** button only downloads this page, not the plugin.

## What This Plugin Does

The VCMC plugin connects a Java server to the VCMC voice service. It publishes player position, dimension, mute state, groups, effects, and server settings so the app can route voice correctly.

It supports:

- Native Java players
- Bedrock players through Geyser and Floodgate
- Java inventory menus
- Native Bedrock forms for Geyser players
- Optional PlaceholderAPI integration
- The VCMC Java resource pack and voice-state icons

VCMC supports direct server voice, P2P/SFU voice, and an optional Simple Voice Chat bridge. With that bridge enabled, VCMC app users can speak with players using the native SVC mod. The managed relay default is `https://ws.antoic.com:8443`.

## Changes in 3.0.7

- For Bedrock players: if your server also uses a minimap resource pack, the map no longer covers the whole screen.
- Command help in Korean shows the right command words again.

For everyone else this update is optional.

## Changes in 3.0.6

For servers that also have Simple Voice Chat:

- Fixes a rare error that could leave everyone using the VCMC app without sound until the server was restarted.

If your server has Simple Voice Chat installed, we recommend this update. For everyone else it is optional.

## Changes in 3.0.5

- Arabic menus and messages are readable again for Bedrock players on Minecraft 26.70 and newer. Players on older versions still see them correctly.
- Clearer message when someone uses a code from a different room.

You only need this update if someone plays with Minecraft in Arabic. For everyone else it is optional.

## Changes in 3.0.4

For servers that also have Simple Voice Chat:

- The VCMC app now sends its voice straight to your server, through the same UDP port Simple Voice Chat already uses. You don't need to open another port.
- If someone's app can't reach that port, they still talk phone to phone with the other VCMC app users nearby, but they won't hear players who use the Simple Voice Chat mod.
- The voice of VCMC app users no longer goes through VCMC's own servers. Because of this, people who use VCMC in a web browser can talk with VCMC app users, but not with players who use the Simple Voice Chat mod.

If your server has Simple Voice Chat installed, we recommend this update. For everyone else it is optional.

## Changes in 3.0.3

- Fixed: on some servers that also have Simple Voice Chat, players using the VCMC app could not hear each other. It depended on the order in which the server started its plugins.
- If the server's voice route is not available, the apps now connect directly to each other instead of staying silent.
- Fixed the "Connecting you to voice chat..." message staying on screen when you verify again while already connected.

If your server has Simple Voice Chat installed, we recommend this update. For everyone else it is optional.

## Changes in 3.0.2

- Works on Paper 26.2 and 26.3.
- Fixed name icons changing when someone with the same name joined or left (for example, your Java account and your Bedrock account).
- Bedrock players now show their voice icon in the Java player list too, and the icons there have the right size.
- Bedrock players are recognized on servers that use Geyser without Floodgate.

## Changes in 3.0.1

- Fixed the voice icons of Bedrock players: they all shared the same icon, so someone who was talking could show the disconnected icon.
- Fewer icon updates while people talk, which is lighter for busy servers.

## Changes in 3.0.0

- Verify by tapping the number you see in the VCMC app (app 3.0 or newer). The `/vcmc:verify` command still works.
- Publish your server in the new VCMC server list with `/vcmc:publish`.
- The command book is no longer handed out by default. Players can use `/vcmc:book`, or you can set `give-command-book: true`.
- The app shows player names exactly as they are in Minecraft.
- New icons, and lighter on servers with many players.

## Requirements

- A Paper or compatible Java server using the Minecraft 1.20 API or newer
- The Java version required by your Minecraft server
- The VCMC app or web client for VCMC users; Java users may instead use the native SVC mod when the optional bridge is enabled
- Internet access to the VCMC service

Optional integrations:

- **Geyser + Floodgate:** Bedrock cross-play and native Bedrock forms
- **PlaceholderAPI:** voice state, level, mute, and megaphone placeholders
- **Simple Voice Chat 2.6.x:** native SVC interoperability, tested with 2.6.21. Keep its UDP port open (24454 by default): the VCMC app uses that same port. The bridge validates its adapter on startup; SVC 2.5.x is not supported by this adapter.

## Installation

1. Download the latest release from [CurseForge](https://www.curseforge.com/minecraft/bukkit-plugins/vcmc-voice-chat-for-mc-pluggin) or this repository's [Releases](../../releases/latest).
2. Place the VCMC `.jar` in the server's `plugins/` directory.
3. Restart the server.
4. Keep the generated `vcmc-room-token` private.
5. Make `rp-port` reachable if Java clients cannot download the VCMC resource pack.

The plugin creates its protected room automatically. Players never need to know the room ID or token.

## Player Setup

1. Open the VCMC app and add the server.
2. Join the Minecraft server.
3. Minecraft shows three numbers: tap the one you see in VCMC. You can also copy `/vcmc:verify "<code>"` from the app and paste it in chat.
4. After verification, the same device reconnects automatically on later visits.

Java and Bedrock players can use the same room. Java players receive inventory menus; Bedrock players connected through Geyser receive native forms.

## Features

- Distance and spatial voice data
- Custom-dimension support
- Bidirectional app and Minecraft settings
- Master and per-player volume
- Public, private, and administrative groups
- Password-protected groups
- Administrator password bypass with a confirmation warning
- Self mute and administrative mute
- Built-in, environmental, and custom voice effects
- Megaphone with P2P/SFU routing
- Speaking, mute, connection, and megaphone icons
- Stable speaking and connection icons while players join or relay presence snapshots update
- PlaceholderAPI values for TAB and nametag plugins
- Automatic room restoration and reconnection
- Compatibility with older VCMC clients through the legacy protocol
- Simple Voice Chat group interoperability with password validation
- Speaking-only native nametag microphone indicators
- Localized command books: ask for one with `/vcmc:book`
- Public server list in the VCMC app

## Player Commands

| Command | Description |
|---|---|
| `/vcmc:verify "<code>"` | Link the Minecraft player with the code shown by VCMC |
| `/vcmc:menu` | Open voice settings, groups, and per-player volume |
| `/vcmc:book [user\|admin]` | Receive the localized VCMC command guide (30-second cooldown) |
| `/vcmc:m [true\|false]` | Toggle or set your own mute state |
| `/vcmc:groups` | Open the groups menu |
| `/vcmc:groups create <name> [password]` | Create a group |
| `/vcmc:groups join <group_or_name> [password]` | Join a group |
| `/vcmc:groups leave` | Leave the current group |
| `/vcmc:groups list` | List groups |
| `/vcmc:groups delete [group_or_name]` | Delete a group you own |
| `/vcmc:sound <1-15\|stop>` | Play one of your VCMC app sound effects through your mic; `stop` or `0` stops it (app 2.3.7+ on Android or Windows) |

## Administrator Commands

These commands require `vcmc.admin`, which defaults to server operators.

| Command | Description |
|---|---|
| `/vcmc:admin` | Open the administration menu |
| `/vcmc:publish "<code>"` | Add your server to the VCMC server list, with the code from the app |
| `/vcmc:mute <player\|selector> <true\|false>` | Force or restore a player's microphone |
| `/vcmc:groups-settings <group> <global\|external\|environmental> <true\|false>` | Change group routing |
| `/vcmc:groups-admin create <group 1-255>` | Create an administrative group |
| `/vcmc:groups-admin move <group\|0> <player\|selector>` | Move players between groups |
| `/vcmc:groups-admin leave <player\|selector>` | Remove players from a group |
| `/vcmc:groups-admin list` | List administrative groups |
| `/vcmc:groups-admin delete <group>` | Delete an administrative group |
| `/vcmc:megaphone <player\|selector> <true\|false>` | Enable or disable megaphone |
| `/vcmc:sfx add <name> <json>` | Create a custom effect |
| `/vcmc:sfx delete <name>` | Delete a custom effect |
| `/vcmc:sfx list` | List custom effects |
| `/vcmc:sfx-player set <player\|selector> <effect>` | Assign a built-in effect |
| `/vcmc:sfx-player set <player\|selector> custom <name>` | Assign a custom effect |
| `/vcmc:sfx-player clear <player\|selector>` | Clear an effect |

### Custom SFX on Java

The Java command accepts a JSON object directly:

```text
/vcmc:sfx add grave {"base":"normal","pitch":-4,"gain":2,"lowpass":4200,"highpass":80,"q":0.8,"distortion":1.5,"dry":1}
```

The Bedrock Addon uses a quoted and escaped JSON string instead.

## Configuration

VCMC creates its room values automatically:

```yaml
vcmc-room-id: ""
vcmc-room-token: ""

server-ip: ""
bedrock-port: 19132

rp-port: 25580
rp-host: ""

settings:
  give-command-book: false
  nametag-mic-only-while-speaking: true
```

- Do not share or manually replace `vcmc-room-token`.
- Leave `server-ip` empty for automatic public-IP detection.
- Set `rp-host` only when the resource pack must use a specific public host.
- Open or forward `rp-port` if Java clients cannot receive the pack.
- Server settings can also be changed from `/vcmc:admin`.

## PlaceholderAPI

VCMC includes its own PlaceholderAPI expansion. No eCloud download is required.

| Placeholder | Value |
|---|---|
| `%vcmc_mic_icon%` | Current voice-state icon |
| `%vcmc_mic_state%` | `disconnected`, `muted`, `idle`, or `speaking` |
| `%vcmc_connected%` | `true` or `false` |
| `%vcmc_muted%` | `true` or `false` |
| `%vcmc_speaking%` | `true` or `false` |
| `%vcmc_voice_level%` | Current level from `0` to `100` |
| `%vcmc_megaphone_icon%` | Megaphone icon or an empty value |
| `%vcmc_megaphone%` | `true` or `false` |
| `%vcmc_disconnected_icon%` | Disconnection icon or an empty value |
| `%vcmc_disconnected%` | `true` or `false` |

`%vcmc_icon%` and `%vcmc_state%` are aliases for the first two placeholders.

To let TAB or another formatting plugin control prefixes:

```yaml
settings:
  show-icons: true
  native-name-icons: false
```

See [PLACEHOLDERAPI.md](PLACEHOLDERAPI.md) for the complete integration notes.

## Removed Commands

`/vcmc:join`, `/vcmc:room`, and `/vcmc:reconnect` no longer exist. Room discovery and reconnection are automatic.

## Building from Source

```bash
mvn clean package
```

The release artifact is processed by ProGuard. Generated and obfuscated JARs belong in GitHub or CurseForge releases, not in source commits.

## Related Downloads

- [VCMC app](https://antoic.com/app.html)
- [Bedrock Addon](https://github.com/narucreations1-hub/Voice-Chat-Minecraft-Bedrock-VCMC-Addon)
- [Windows releases](https://github.com/NARUxd/Voice-Chat-Minecraft-PC-VCMC/releases)
- [Official documentation](https://antoic.com/docs/vcmc.html)
- [VCMC changelog](https://antoic.com/changelog/vcmc/)

## Help

- [Discord support](https://discord.gg/HA5gKcpsaq)
- [Repository issues](../../issues)

VCMC is a free, independent project created by Naru. It is not affiliated with Mojang Studios. Minecraft is a trademark of Mojang AB.
