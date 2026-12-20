# Whale Workbench

A self-contained pixel home page for the coding agents already installed on the phone.

The face reads `android.agents`, shows the crew, and can ask or open the selected agent. A short `ps` listing marks which crew members are running. The whale-girl frames are the original pixel sheets, nearest-neighbor scaled and embedded in `face.owl`. Nothing is downloaded, and the face does not control the phone or store keys.

## Use

1. Install the face from the store.
2. If no agent is installed, tap **agents** to open the launcher's agent settings.
3. Tap a crew member to select it, then type a question and tap **send**.
4. Tap **open** on a crew row to open that agent.
5. Tap the whale-girl to poke, or long-press to tickle.

The page still shows the clock, battery, and whale-girl when no agent is installed.

## Packages

```bash
pacman -S --needed procps-ng
```

`ps` comes from `procps-ng` and is used only to see whether an installed agent process is running.

## Language

UI text lives in `strings`. English is the default. Chinese is included as `zh`.

## License

The face code and this README are MIT. The embedded whale-girl pixel frames are the original character art and are not relicensed by this face.
