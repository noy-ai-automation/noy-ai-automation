# 🗺️ TrailPulse: off-road group navigation app

[← Back to profile](../README.md)

> 🔒 Source code is private.

**Navigation built for dirt bikes, ATVs, UTVs and jeeps, where there are no roads, often weak signal, and a group of riders who need to stay together.**

## What it does

- **Live group riding.** Every rider in the group appears on the map in real time. Direct invites, group chat, and spoken alerts when someone falls behind.
- **SOS inside the group.** One tap sends *accident / breakdown / other* to the whole group, with a pulsing marker, a popup and a voice alert. A rider who taps "navigate to them" gets turn-by-turn directions to the last known location, and the rider in trouble sees "[name] is on the way" with the live distance.
- **Turn-by-turn voice navigation** off-road, with direction arrows drawn along the route ahead.
- **A real 2D/3D map.** Satellite imagery over 3D terrain, compass-based heading, and the screen kept awake while riding.
- **Ride recording & route library.** Record a ride, save it, export to GPX, and share it.
- **Competition mode** with a live leaderboard between riders.
- **Rider community.** A rider directory with filters and 1:1 direct messages.
- **Electric vehicle range tab** for riders on electric bikes.
- Hebrew and English with full RTL support, and light and dark themes.

## The engineering story

1. **Prototype on a low-code platform** to validate the idea fast.
2. **Migration to an open stack.** I moved off the proprietary platform to React + Supabase (self-hostable Postgres) to avoid lock-in, porting page by page and keeping the original as the reference.
3. **A focused product carved out.** Rather than ship everything, I split out a leaner app around six core features. It moved to a WebGL map engine for real 3D terrain and solved the map-tile CORS problems that only appear when tiles are loaded as WebGL textures.
4. **Tested on real phones in the field.** GPS accuracy, compass fusion, wake lock and map rotation were each confirmed on a device, not just in a desktop browser.

## Status

Feature-complete as a web app and tested on real phones. Paused while I focus on the hardware products. Next: wrapping it as a native Android app with Capacitor for background tracking.

**Stack:** React · Vite · Supabase (Postgres, Auth, Realtime) · MapLibre GL (3D terrain) · Leaflet · Web Speech / Geolocation / Wake Lock APIs
