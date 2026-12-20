# Two Horizons. A Shared Journey.

An interactive year-end postcard comparing everyday moments in Germany and China, with a thank-you message for the people who shared ideas, offered support, and encouraged the journey.

![Postcard preview](preview.png)

## Run locally

Open `index.html` in Chrome or Safari. Keep the `assets` directory next to it. No build step, dependencies, or API keys are needed.

Alternatively, serve this directory with:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Interactions

- Drag the divider to compare Germany (left) with China (right).
- Choose Urban drive, Highway, Parking, or Camping using the scene selector.
- The dark selection pill slides between scenes with a 480 ms ease-in-out transition.
- Scenes advance every 30 seconds while playing. Manual scene selection resets the timer; pausing stops it.
- Auto compare moves the divider automatically. Manual dragging stops this animation.
- Reset split restores the divider to 50/50.
- Keyboard users can focus the divider and use arrow keys or Home/End.
- Reduced-motion preferences disable initial autoplay and the sliding transition.

The 4:3 view crops footage without stretching it. Urban drive uses synchronized eight-second clips; other scenes retain their original durations and loop independently at their original speed. All eight clips are silent.

## Files

- `index.html`: HTML, CSS, and JavaScript for the complete experience.
- `assets/*.mp4`: eight user-provided video clips, repackaged from MOV for browser playback.
- `preview.png`: current desktop preview.
- `README.txt`: detailed Chinese usage notes.

This repository contains the interactive website. A rendered social-media video is not included.
