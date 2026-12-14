# The Meditation Room

A room you build from sound. Tap anywhere to add a light; every light is a sound: rain, fire, ocean, a café, a night train, a cat purring. Drag a light to place it in the room, and pull its handle to grow it. Then let go of whatever the day left with you.

**Live:** [theofflineman.com/meditation](https://www.theofflineman.com/meditation)

- One HTML file, no framework and no build step.
- Web Audio: procedural synths, plus recorded loops played as crossfaded overlapping voices to hide the loop point.
- Each light is panned and filtered by where it sits in the room.
- Rooms save locally and share as a link that encodes every sound, position and size.
- Built for iPhone: fills the screen, handles the keyboard and zoom properly, and keeps playing with the phone locked.

Run it: open `index.html` through any static server, for example `python3 -m http.server`.
