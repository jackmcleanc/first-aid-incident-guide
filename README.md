# First Aid Incident Guide

A single-page first aid advice tool, written as a **template for an organisation**. It walks a member of staff through what to do in a critical incident, then shows a simple multi-site campus map.

This started as a first aid guide I built for a college critical incident plan. The public copy has been turned into a generic template: there is no real organisation name, no internal phone numbers, and no real campus names, addresses, coordinates or control rooms. The map uses five fictional sites in a made-up town called Exampleford.

Built as a single HTML file with AI coding tools.

## Features

- A persistent banner to call **999** (or **112**) for a life-threatening emergency.
- A step-by-step “immediate actions” flow, then a decision tree for common first aid situations (unresponsive casualties, bleeding, choking, burns, and so on). The medical advice is generic first aid guidance and does not replace First Aid at Work training.
- An “after the incident” checklist covering recording, RIDDOR-style reporting, safeguarding and restocking kits.
- A Leaflet map with five template campuses (Campus A–E). Tap a marker or a row in the list to see example primary and backup control rooms. First aider, kit and defibrillator locations are left as “to be supplied” so an organisation can fill in its own.

## Running it

Open `index.html` in a browser, or use the GitHub Pages site for this repository. The map tiles come from Esri World Imagery, so the map needs a network connection. Leaflet 1.9.4 is bundled in the page, so there is no build step.

## Important

This is **template and illustrative content**, not a live emergency plan for any real institution. Do not treat the map, rooms or example town as a real site. If you adapt it, add your own locations and internal contact arrangements, and have the first aid wording checked by a competent person. In a real emergency, call 999 or 112.

## Licence

MIT. See `LICENSE`. Leaflet is separately licensed by its authors (BSD-2-Clause).
