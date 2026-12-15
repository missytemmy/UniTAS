# UniTAS

A tool that lets you TAS Unity games.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Overview

UniTAS is a [BepInEx 5] mod.

- The tool doesn't bypass anti cheat or anything, USE AT YOUR OWN RISK!
- The tool is early in development, TASes made in earlier versions may not work in later versions.

### What games work

- Currently, anything that [BepInEx 5] supports, ranging from Unity 3 to latest, and games that use Mono and not IL2CPP.
- Check the [compatibility list](docs/compatibility-list.md) for tested games.
- Any games using the [Rewired input system](https://guavaman.com/projects/rewired/) have limited support as of now. Games using it may not work correctly.

## Installation

### Thunderstore

UniTAS is packaged for some games on Thunderstore:

- [ULTRAKILL](https://thunderstore.io/c/ultrakill/p/UniTAS/UniTAS/)

### Manual

- Install [BepInEx 5] to your game.
- Download the latest release from [here](https://github.com/Eddio0141/UniTAS/releases/latest), or nightly versions from [here](https://github.com/Eddio0141/UniTAS/actions).
- Unzip and override paste it in your game folder (same folder as where your game executable is placed in).

## Usage

- Press `F1` to open the GUI, from there you can load a movie and play it.
- Check out `BepInEx/Config/UniTAS.cfg` to change most settings.

### TASing in UniTAS

Currently, you write a script in Lua to control the game rather than recording inputs in game.

This is planned to change to a more traditional emulator-like workflow, with frame advancing support later on.

To get the hang of it, check the [tutorial](https://github.com/Eddio0141/UniTAS/wiki/TAS-Movie-Script-Tutorial). If you are stuck on anything, the [wiki](https://github.com/Eddio0141/UniTAS/wiki) should help you out. Otherwise you can ask on [Discord](https://discord.gg/ddMqdqgPeB) or GitHub discussions.

## Contributing

### Building from source

#### Requirements

- Install [.NET SDK](https://dotnet.microsoft.com/en-us/download)
- Install [Rust](https://rustup.rs/)
- Install [Just](https://just.systems/man/en/installation.html)
- Add BepInEx nuget feed with `dotnet nuget add source "https://nuget.bepinex.dev/v3/index.json"`

#### Grab the source code

- Clone the repo with `git clone`
- Initialize submodules with `git submodule update --init --recursive`

#### Build UniTAS

- Run `just build`
- Output folder would be in `UniTAS/Patcher/bin/Release`
- The output content can be copied directly inside a `BepInEx` folder to be used

## License

MIT. See [LICENSE](LICENSE).

[BepInEx 5]: https://docs.bepinex.dev/articles/user_guide/installation/index.html
