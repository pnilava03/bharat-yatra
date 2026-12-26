# Bharat Yatra Quiz

A fun quiz game for children about India: freedom fighters, leaders, national symbols, history, culture and places. Runs in any web browser (computer and mobile) and can be installed on a phone like an app.

## Features
- Levels: Beginner (open to all) → Medium → Hard → Hardest (coming soon). Pass a level's Level Test to open the next one (pass marks 6/10, 7/10, 12/15)
- 192 All-India questions: 72 Beginner, 60 Medium, 60 Hard, in 6 topics
- West Bengal special: its own 4 levels (Beginner, Medium, Hard, Hardest; pass 6/10, 7/10, 8/10, 8/10), 120 questions on pujo and festivals, state symbols, famous Bengalis, cricket and sports, history, sweets and crafts
- Questions don't repeat: each player only gets questions they haven't seen yet; once all are seen, ones answered wrong come back first
- Practice by topic (10 questions) in every open level
- Questions and options read aloud in Bengali (browser text-to-speech)
- Score during the game; at the end, right / wrong / time-up counts and a "View answers" review
- Auto-moves to the next question when time runs out
- XP, ranks, badges and an Ashoka Chakra progress wheel (24 spokes)
- Mayur the peacock mascot, sounds, confetti and a train progress track
- Interactive India map: 28 states and 8 union territories with names; hover or tap to hear the name, capital and what it is famous for in Bengali
- "Find the state" map game
- Share cards for WhatsApp status: after every round (each level, test or practice) and a progress card in Badges, with the game link and a QR code
- Works offline after the first visit (PWA)

## Run locally
```
python -m http.server 8000
```
Then open http://localhost:8000

## Files
- `index.html` - the game
- `questions.js` - all questions. One line per question: `l` = level (beginner / medium / hard, or wb-beginner / wb-medium / wb-hard / wb-hardest), `c` = topic, `o` = options (first one is correct), `qb`/`ob` = Bengali versions. Keep every `id` unique and never change an old id
- `india-map.js` - India map shapes and state information
- `qr.js` - QR code maker for the share card (qrcode-generator, MIT licence)
- `sw.js` - offline support (change the version name after every update)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` - phone install

## Credits
Map shapes from [@react-map/india](https://www.npmjs.com/package/@react-map/india) (MIT licence). Boundaries follow the official map of India.
