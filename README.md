<p align="center">
  <img src="./docs/header.svg" width="100%" alt="YTM Player. A music player on a shelf in the evening, with a song playing" />
</p>

<p align="center">
  <a href="#install-the-plugin"><strong>Install</strong></a> &nbsp; · &nbsp;
  <a href="#pair-the-player"><strong>Pair</strong></a> &nbsp; · &nbsp;
  <a href="#troubleshooting"><strong>Troubleshooting</strong></a>
</p>

**YouTubeMusicPlayer** adds a mini player above the Discord account panel in Vencord. YouTube Music Desktop App handles playback. The panel shows the current track and artwork, with controls for seeking, volume, mute, likes and skipping tracks.

> [!IMPORTANT]
> This is an unofficial userplugin for a source build of Vencord. [Discord’s terms](https://discord.com/terms) restrict client modifications. Review the code and [Vencord’s custom plugin guidance](https://docs.vencord.dev/installing/custom-plugins/) before deciding whether to use it.

## Install the plugin

1. Follow [Vencord’s source build guide](https://docs.vencord.dev/installing/) with Git, Node.js and pnpm. Confirm your desktop build works before adding the plugin.
2. Download this repository using **Code → Download ZIP** and extract it. Create `src/userplugins/youtubeMusicPlayer/` inside your Vencord checkout. Copy these four files directly into that folder.

   | File | Role |
   | --- | --- |
   | [index.tsx](./index.tsx) | Registers the panel, settings and Rich Presence |
   | [PlayerComponent.tsx](./PlayerComponent.tsx) | Renders the player and pairing prompt |
   | [YTMStore.ts](./YTMStore.ts) | Talks to the local companion server |
   | [ytmStyles.css](./ytmStyles.css) | Styles the controls and album art backdrop |

3. Run `pnpm build` from the **Vencord root**, then restart Discord. Find **YouTubeMusicPlayer** under **Settings → Vencord → Plugins**.

The four files above form the plugin. The repository’s top-level `package.json` contains a trailing comment that can break JSON parsing. Leave it outside the plugin directory.

## Pair the player

1. Open [YouTube Music Desktop App](https://ytmdesktop.app/) v2 on the same computer. Under **Settings → Integrations**, enable **Companion Server** and **Companion Authorization**. The default port is `9863`.
2. Check the plugin settings before playing anything. **Rich Presence is on by default.** Turn it off for private listening. Enable the plugin and reload Discord if prompted.
3. Match the PIN above the account panel with the request in the desktop app. Approve only the request you initiated. Start a track in the desktop app and try pausing it from the panel.

The plugin expects the ytmdesktop v2 HTTP API at `localhost:9863/api/v1`. Other players, including th-ch/youtube-music, may use a different API even on the same port.

### Optional Rich Presence

To display track details, create an application in the [Discord Developer Portal](https://discord.com/developers/applications). Replace the placeholder **Application ID** in the plugin settings and add a Rich Presence image asset named `ytm-logo`. Choose **Listening** or **Playing** and decide whether to include album art, elapsed time and a link to the track.

## Troubleshooting

- **No panel.** Check that `index.tsx` is directly inside `youtubeMusicPlayer/` and that **Show player panel** is enabled. The panel hides after five minutes paused. Resume playback to bring it back.
- **Companion offline.** Check that the ports match, then restart after changing the port. If pairing stalls, clear the authorization token in plugin settings and re-enable the plugin to request a fresh PIN. Keep tokens and PINs out of screenshots and issue reports.
- **Controls lag or revert.** The panel updates some controls immediately, then reconciles with the desktop app every six seconds. Rate-limited responses skip a poll. Rich Presence refreshes every 15 seconds.
- **Broke after an update.** The panel depends on Discord’s account bar layout. Include your Discord, Vencord and companion versions when [reporting a problem](https://github.com/raghavatgit/vencord-ytm-player/issues).

To remove the plugin, disable it, move its folder outside `src/userplugins/`, rebuild Vencord and restart Discord.

<p align="center">
  <a href="https://github.com/raghavatgit/Zenflow"><img src="./docs/next.svg" width="100%" alt="Next stop: Zenflow" /></a>
</p>

[Raghav Goyal](https://github.com/raghavatgit) · [Issues](https://github.com/raghavatgit/vencord-ytm-player/issues) · [GNU GPL v3](./LICENSE)
