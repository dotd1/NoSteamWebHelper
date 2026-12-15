# NoSteamWebHelper — delayed disable

A fork of [etil2jz/NoSteamWebHelper](https://github.com/etil2jz/NoSteamWebHelper) v7.0.0 (the Rust port).
It adds one setting: **how long to wait after a game starts before Steam's web helper (CEF) is shut down.**

## Why this fork exists

The upstream `umpdc.dll` suspends Steam's UI thread and terminates every `steamwebhelper.exe`
the moment Steam reports a running game (`HKCU\Software\Valve\Steam\RunningAppID` turns non-zero).
That frees memory, but anything in the game that renders a web page through Steam goes with it.

Deadlock's HUD++ / CompLock mod is one example: its in-game settings panel is a web page served through
Steam's browser. With the upstream DLL the panel shows **"Not loaded"** ("page did not load"), and your
saved panel settings never arrive, because the web helper is already gone when the game's menu first
asks for the page.

## Why this version works

The DLL still does exactly what upstream does, just later:

1. A game starts. Instead of suppressing at once, the monitor thread records the time and waits
   `DisableDelaySeconds` (it sleeps on the same wait it already uses, so it still reacts to registry
   changes and the tray toggle immediately).
2. During that window the web helper keeps running, so in-game web pages load and read their saved
   settings.
3. When the delay is over, the web helper is suspended and terminated as upstream does, and stays that way
   for the rest of the game.
4. If the game exits during the delay, nothing is suppressed, and the timer starts over for the next game.
   Unticking **Toggle** in the tray menu still restores the web helper at once, delay or not.

The delay is read each time a game is detected, so changing it takes effect on the next game without
restarting Steam.

The DLL also runs **only inside `steam.exe`**. Every program in the Steam folder loads `umpdc.dll` from
there, the game overlay (`gameoverlayui64.exe`) included. Upstream runs its monitor in all of them, so the
overlay kept its own copy, which suspended the overlay's thread and killed the web helper on its own
schedule. That copy kept running after Steam was restarted by a script that closes only `steam.exe` and
`steamwebhelper.exe`, such as AveYo's Steam_min/Steam_lite. The web helper then died within seconds of
the next game starting, whatever the delay.

## Setting the delay

```powershell
# seconds; 0 or missing = suppress at once (upstream behaviour); capped at 3600
New-Item -Path 'HKCU:\Software\NoSteamWebHelper' -Force | Out-Null
Set-ItemProperty -Path 'HKCU:\Software\NoSteamWebHelper' -Name DisableDelaySeconds -Type DWord -Value 300
```

300 seconds is enough for Deadlock to reach the main menu and for the CompLock panel to load and fetch
its saved settings. Changes made in such a panel after the delay are kept for the session but cannot be
saved, because the page behind them is gone. Change settings early, or raise the delay.

## Install

1. Download `umpdc.dll` from the latest successful run under **Actions → Build and Release**
   (artifact `umpdc-dll`; you must be signed in to GitHub). No binary is committed to this repository:
   every DLL comes from that workflow, built from the source you can read here.
2. Close Steam completely, **including `gameoverlayui64.exe`**: the overlay loads `umpdc.dll` too and
   keeps the file locked while it runs.
3. Put `umpdc.dll` next to `steam.exe`, keeping the old one as a backup (for example `umpdc.dll.bak`).
4. Set `DisableDelaySeconds`, then start Steam.

## Troubleshooting

- **The panel still says "Not loaded".** An overlay from before the update may still run an older copy
  of the DLL. Close Steam, the overlay and the game, check that nothing in Task Manager still runs from
  the Steam folder, and start Steam again.
- **The web helper is suppressed with no game running.** Steam can leave `RunningAppID` set after a game
  exits; the DLL then treats the game as still running and suppresses once the delay is over. Restart
  Steam, or set `RunningAppID` back to 0.

## Building

The **Build and Release** workflow builds the DLL on every push and pull request, runs `rustfmt`,
`clippy` and the upstream import check, and uploads the DLL as an artifact. Tags still create releases,
as upstream does.

To build locally, follow the [upstream instructions](https://github.com/etil2jz/NoSteamWebHelper#build-from-source)
(MSYS2 CLANG64 and `cargo build --release`). The change itself is `src/lib.rs` (the delay in the
monitor loop and `load_disable_delay_ms`) and one `windows-sys` feature in `Cargo.toml`.

## Credits and licence

All of the original work is by [Aetopia](https://github.com/Aetopia) (the original NoSteamWebHelper),
[veksha](https://github.com/veksha/NoSteamWebHelper) and [etil2jz](https://github.com/etil2jz) (the Rust port). GPL-3.0, as upstream; see `LICENSE`.
