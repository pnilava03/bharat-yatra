BHARAT YATRA QUIZ - how to put it online (free)

1. Go to https://app.netlify.com/drop
2. Sign up free (email or Google).
3. Drag this whole "web" folder onto the page.
4. Netlify gives you a link like https://something.netlify.app - share it.
   (Site settings > Change site name lets you pick e.g. bharatyatra.netlify.app)

To update later: Netlify > your site > Deploys > drag the folder again.
After changing questions, also change 'bharat-yatra-v1' in sw.js to v2, v3...
so phones download the new version.

Install on phone:
- Android (Chrome): open the link > menu (three dots) > "Add to Home screen"
  or "Install app". The Badges tab also shows an "Install app" button.
- iPhone (Safari): Share button > "Add to Home Screen".

Questions live in index.html inside "const Q=[ ... ]".
Each line: ['category', 'question', ['correct answer','wrong','wrong','wrong'], 'fact shown after answering']
Categories: ff, pm, sym, his, cul, geo
