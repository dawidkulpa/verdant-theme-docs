---
title: "Overview"
nav_order: 1
permalink: "/"
---

# Verdant

A theme for Pterodactyl Panel 2.0. It has a sidebar layout that uses the whole window and a full-height console
with live resources beside it, in dark and light, in Verdant green or your own colour and logo. A built-in player
list shows who is playing on each game server, for 300+ games through
[GameDig](https://github.com/gamedig/node-gamedig).

- [Installation](installation.md): install, activate, update, remove.
- [Configuration](configuration.md): logo, accent colour, the player list switch, the panel settings it uses.
- [Player list](player-list.md): set up the agent, choose the game per egg or server, troubleshooting.
- [Changelog](changelog.md)

## A tour

### Console

The terminal fills the window. The resources column beside it shows CPU, memory and network with
20-second charts, the players online with their names, disk and uptime. Each tile folds away. On a phone the column
becomes a strip of three values that opens the tiles in a panel.

![Console]({{ '/assets/screenshots/01-console.png' | relative_url }})

### Dark and light

Every screen comes in both schemes. Each user switches with the button in the top bar.

![Dashboard, light]({{ '/assets/screenshots/04-dashboard-light.png' | relative_url }})

### Dashboard

Every server card shows how many players are online, from the built-in player list.

![Dashboard]({{ '/assets/screenshots/03-dashboard.png' | relative_url }})

### Server switcher

From any server page you can jump to another server. The list shows each server's state or players.

![Server switcher]({{ '/assets/screenshots/05-switcher.png' | relative_url }})

### Player list

One small agent, set up from **Admin › Player list** in a click, asks every game server who is online.
You pick the game once per egg and can override it per server.

![Player list before setup]({{ '/assets/screenshots/09-player-list-setup.png' | relative_url }})

![Egg player list]({{ '/assets/screenshots/10-egg-player-list.png' | relative_url }})

### Your brand

Set your logo and accent colour in **Admin › Themes › Verdant › Settings**. Every screen uses them, in dark and
light.

![Your logo and colour]({{ '/assets/screenshots/13-brand.png' | relative_url }})

### Phones

Every screen adapts to a phone (tested at 390 px wide).

![Phone]({{ '/assets/screenshots/12-phone.png' | relative_url }})

## Support

Support channels, and what to include in a report, are on the product page.

## Credits

- [GameDig](https://github.com/gamedig/node-gamedig) (MIT) answers the player queries; the agent bundles it with
  its licence notices.
- [Geist and Geist Mono](https://vercel.com/font) (SIL Open Font License 1.1) are the theme's typefaces; the licence
  ships in the package.
- Icons: [Lucide](https://lucide.dev) (ISC), through the panel.
