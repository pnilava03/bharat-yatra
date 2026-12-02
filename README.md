# Bharat Yatra Quiz

A fun quiz game for children about India: freedom fighters, leaders, national symbols, history, culture and places. Runs in any web browser (computer and mobile) and can be installed on a phone like an app.

## Features
- 72 quiz questions in 6 topics, 10 per round, 20 seconds each, with a 50:50 lifeline
- Questions and options read aloud in Bengali (browser text-to-speech)
- Score during the game; at the end, right / wrong / time-up counts and a "View answers" review
- Auto-moves to the next question when time runs out
- XP, levels, badges and an Ashoka Chakra progress wheel (24 spokes)
- Mayur the peacock mascot, sounds, confetti and a train progress track
- Interactive India map: 28 states and 8 union territories with names; hover or tap to hear the name, capital and what it is famous for in Bengali
- "Find the state" map game
- Works offline after the first visit (PWA)

## Run locally
```
python -m http.server 8000
```
Then open http://localhost:8000

## Files
- `index.html` - the whole game (questions are in `const Q=[...]`, Bengali versions in `const QB=[...]`, same order)
- `india-map.js` - India map shapes and state information
- `sw.js` - offline support (change the version name after every update)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` - phone install

## Credits
Map shapes from [@react-map/india](https://www.npmjs.com/package/@react-map/india) (MIT licence). Boundaries follow the official map of India.
