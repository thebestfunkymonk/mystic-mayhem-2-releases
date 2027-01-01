# Mystic Mayhem 2

A 2D fighting game for Windows, Mac and Linux. You aim your attacks, your spells and your guard with the mouse or the right stick. There are eleven fighters, matches for two people on one machine or online, and a single-player mode with bosses and cards.

![Valen against Briar in the Unquiet Yard](pictures/fight.png)

## Download

| System | File | What it needs |
|---|---|---|
| Windows | [MysticMayhem2-Windows.zip](https://github.com/thebestfunkymonk/mystic-mayhem-2-releases/releases/latest/download/MysticMayhem2-Windows.zip) | Windows 10 or newer, 64 bit |
| Mac | [MysticMayhem2-Mac.zip](https://github.com/thebestfunkymonk/mystic-mayhem-2-releases/releases/latest/download/MysticMayhem2-Mac.zip) | macOS 13 or newer |
| Linux | [MysticMayhem2-Linux.zip](https://github.com/thebestfunkymonk/mystic-mayhem-2-releases/releases/latest/download/MysticMayhem2-Linux.zip) | 64 bit, glibc 2.34 or newer, such as Ubuntu 22.04, Debian 12 or SteamOS 3 |

The game also needs OpenGL 3.3, 4 GB of memory and 400 MB on the disk. To update itself it needs 1 GB of free room for a moment.

[CHANGES.md](CHANGES.md) says what is new in each version.

## The first start

Windows and macOS warn you the first time, because the game has no paid certificate. Every zip has a file "How to open it.txt" with these steps.

**Windows**

1. Unpack the zip and keep the files together.
2. Start `MysticMayhem2.exe`.
3. If Windows says "Windows protected your PC", click "More info", then "Run anyway".

**Mac**

1. The zip becomes a folder. Open it and move the app "Mystic Mayhem 2" from there into your Applications folder. If your account may not change that folder, leave the app where it is.
2. Double-click it. Your Mac says that it was not opened. Click "Done".
3. Open System Settings, click "Privacy & Security" and scroll down to "Security".
4. Next to "Mystic Mayhem 2 was blocked to protect your Mac" click "Open Anyway", then "Open Anyway" once more.
5. Enter the password of an administrator of your Mac. That is needed once and not for updates.

**Linux**

1. Unpack the zip and keep the files together.
2. Start `MysticMayhem2.x86_64`. If nothing happens, run `chmod +x MysticMayhem2.x86_64` first.

## Updates

The main menu shows your version at the bottom left. The button there looks for a newer one. When it is loaded, the same button says "Update and restart".

You do not have to press it. The game also looks here when it starts and every hour, loads the new version in the background and installs it when you quit. Most updates load only what changed.

On a Mac where the game may not replace itself, the new version goes into the Applications folder of your home folder. The old app then opens the new one, so you can go on using the same icon.

You can switch this off in Options, on the Help page: "Automatic updates". The game only reads files from here. It sends nothing about you or how you play.

## What is in it

- Gauntlet: the single-player mode. Three acts with monsters, bosses, platform courses, shops, and cards that change your moves. Every fighter has a story of their own.
- Versus: two people on one machine, or one against the computer at six levels.
- Online: two people over the internet. One hosts, the other joins by address.
- Academy: 17 lessons, 55 combo trials and a training room with hit boxes and frame data.
- Nine arenas, replays and 45 awards.
- Every fighting button can be changed.

![The map of the third act of the Gauntlet](pictures/map.png)

## Controls

These are the buttons at the start. The lessons in the Academy explain them.

| | Keyboard and mouse | Gamepad |
|---|---|---|
| Move | A and D | Left stick or D-pad |
| Jump | W or Space | A |
| Crouch | S | Down |
| Aim | Mouse | Right stick |
| Basic attack | Left button | RT |
| Ward, which is the guard | Right button | LT |
| Dash | Shift | B |
| Abilities | Q, E, R | RB, LB, Y |
| Throw | F | X |
| Mayhem, the strongest attack | C | LB and RB together |

The gamepad column has the names of an Xbox gamepad. Gamepads for PlayStation and Switch work too, and the game shows their names. On a Mac this includes the controllers of the Switch 2. Windows and Linux do not pass those on yet.

## Problems

Write an [issue](https://github.com/thebestfunkymonk/mystic-mayhem-2-releases/issues). Say which system you have and which version number stands in the main menu.

## What this repository is

It holds this page and the finished game. The source code is not public.

Most of the code, the pictures, the music and the announcer's voice were made with AI tools. The game generates nothing while it runs. [THIRD_PARTY.txt](THIRD_PARTY.txt) lists the work of other people that is in the game, with its licenses.
