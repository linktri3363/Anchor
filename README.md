> [!CAUTION]
> # 🛑 DO NOT CONTACT ME IN GAME ABOUT THIRD-PARTY CONTENT OR ADD-ONS 🛑
> **This means no tells, no party chat, no linkshell chat. Do not bring it up in game at all.**

# Anchor

A Windower 4 addon for Final Fantasy XI that stops enemy attacks from knocking you back.

**Version:** 1.1 · **Author:** Seth VanHeulen (Acacia@Odin)

## Installation

1. Put `anchor.lua` in `Windower/addons/anchor/`.
2. In game: `//lua load anchor`
3. To load it every time, add `lua load anchor` to `Windower/scripts/init.txt`.

## Usage

There's nothing to set up and there are no commands. Anchor works while it's loaded; `//lua unload anchor` turns it off.

## How it works

When a monster uses a TP move, the game sends an action packet (0x28, category 11). For each target in that packet, Anchor clears the three bits that hold the knockback, then passes the rest along unchanged. It only edits what your own game receives and sends nothing to the server.

## Changes in this copy

- Checks for missing data, so a short packet no longer causes an error.

## License

GNU Lesser General Public License, version 3 or later.

## Disclaimer

This addon changes game packet data. Use it at your own risk.
