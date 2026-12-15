# ZxAchievements for LeviLauncher Android

## Introduction

ZxAchievements keeps achievements earnable on worlds that normally lock them in [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android). Enable an experiment, play in Creative, or turn on cheats and commands: achievements keep unlocking, and your world's settings stay exactly as you set them. The mod has no in-game interface; you switch it on or off in the launcher's mod list.

## Features

- **Experiments:** keep earning achievements on worlds with experiments enabled.
- **Creative mode:** worlds created in Creative, or switched to Creative mid-game, keep earning achievements.
- **Cheats and commands:** Activate Cheats and commands no longer lock achievements.
- **Your settings stay as you set them:** the mod never changes a world's Cheats, command or experiment settings.
- **No warning banner:** "Achievements cannot be earned in this world" no longer appears on the world settings screen while the mod is enabled.
- **Vanilla when off:** turn the mod off in the launcher and the game behaves as if it were not installed. Nothing in your world save is modified.

## System Requirements

| Requirement | v1.3.1 |
| --- | --- |
| Platform | Android, 64-bit ARM (`arm64-v8a`) |
| Launcher | LeviLauncher Android with Preloader support |
| Minecraft Bedrock targets | 1.26.70 and 1.26.66 |

## Installation

1. Install [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android/releases) with Preloader support.
2. Download `ZxAchievements-1.3.1.mcmod` from [Releases](https://github.com/Zxwmwmwm/ZxAchievements-LL-Android/releases) and import it through the launcher's mod manager.
3. Enable **ZxAchievements** in the launcher's mod list, then launch one of the Minecraft versions listed above.

To return to vanilla behaviour, turn **ZxAchievements** off in the mod list.

## Configuration

ZxAchievements has no settings: no in-game Mod Menu entry, no options, no HUD and no keybinds. The only switch is its entry in the launcher's mod list. On means achievements stay enabled; off means vanilla behaviour. While enabled, nothing appears on screen.

## Scope

- **Local worlds, including worlds you host:** your own unlocks are covered on both the client and the server side of the world. Friends joining your world run the unmodified game on their device: the server side on your device no longer blocks their awards, but their own game decides whether to record an unlock and may still show the "Achievements cannot be earned in this world" warning on their screen.
- **A friend's world you join:** only if the friend hosting the world also runs the mod. On its own, the mod only hides the warnings on your own screen; the host's game still decides.
- **Realms and dedicated servers:** the remote server decides whether an achievement is awarded. The mod only changes what your own screen displays.
- **Xbox Live and Google Play Games:** whether the platform accepts an unlock from a world with experiments or cheats is decided by its servers. The mod does not touch sign-in or the network.

## Credits & Acknowledgements

- **[Zxwmwmwm](https://github.com/Zxwmwmwm):** ZxAchievements development.
- **[LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android):** Native mod support and Preloader.

## Contact & Troubleshooting

- **Achievements still locked:** confirm the mod is enabled in the launcher's mod list (there is no in-game entry) and that you launched a supported Minecraft version.
- **The warning banner still shows, or a cheat setting changed:** send the `[achv]` lines from the launcher's log (LogLens) together with your ZxAchievements, Minecraft and LeviLauncher versions.
- **No achievements in a friend's world:** the host has to run the mod as well; see Scope.

When [reporting a bug](https://github.com/Zxwmwmwm/ZxAchievements-LL-Android/issues), include your ZxAchievements, Minecraft and LeviLauncher versions, the world type (experiment, Creative or cheats) and the steps to reproduce the issue.
