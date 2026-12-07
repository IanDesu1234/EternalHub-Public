# Eternal Hub — Release Build

Public, obfuscated build of Eternal Hub. Everything here is generated output; the
readable source is not published.

## Run

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/IanDesu1234/EternalHub-Public/main/EternalHubLoader.lua"))()
```

The loader downloads the rest from this repo, runs the key check, then loads the
module for the current game.

## Contents

| File | Role |
| --- | --- |
| `EternalHubLoader.lua` | Entry point. Downloads and runs everything below. |
| `EternalHub.lua` | UI library (windows, themes, notifications). |
| `EternalKeySystem.lua` | Key gate. Runs before any game code. |
| `Throw A Food For Animal.lua` | Game module, PlaceId `120219252362013`. |
| `EternalHubIcons.png`, `EternalHubLogoWhite.png` | Optional UI assets; the hub falls back if your executor has no `getcustomasset`. |

## Requirements

An executor with `HttpGet` and `loadstring`. Local file reads are not needed —
every module is fetched over HTTP.

## Note

Obfuscated with [RealObfuscator](https://github.com/linkoro57/RealObfuscator)
in maximum mode: every function is compiled to a private register VM, with
identifier mangling, encrypted strings, packed number tables and control-flow
indirection. Deobfuscating or re-selling this build is not permitted.
