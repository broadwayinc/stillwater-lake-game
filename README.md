# Stillwater Lake

![Stillwater Lake](./og.jpg)

A quiet, shared 3D lakeside game. Walk around the lake, fish, gather branches and stones, build a campfire, grill your catch, and meet other visitors. It runs in a browser on desktop and mobile, with no signup required.

This project is completely open source. 

**IMPORTANT**: Replace `SKAPI_PROJECT_ID` in `index.html` with your own project ID.


## Languages

The game is in English and Korean. It shows Korean when the browser's first language is Korean, or when the address ends in `#KR` (for example `https://stillwater.skapi.com/#KR`); otherwise it shows English. Share `https://stillwater.skapi.com/kr/` for a Korean link preview: [`kr/index.html`](./kr/index.html) carries the Korean title and description for chat apps and social sites, then sends the visitor on to `/#KR`. Words that travel between players (kind words, the fish names, made-up names like "Angler 123") are shown in each player's own language. Korean copy sits next to the English in `index.html`: `data-ko` holds an element's Korean text and `data-ko-<attribute>` a Korean attribute value, and the game script picks its words with `T(english, korean)`.

## How it was built

The application is a single-page experience implemented in [`index.html`](./index.html), using inline HTML, CSS, and JavaScript. [Three.js](https://threejs.org/) renders the WebGL world; the game logic handles movement, fishing, gathering, cooking, and player interactions. The page loads Three.js and the Skapi JavaScript SDK from CDNs.

## Skapi features demonstrated

- **Anonymous authentication:** visitors receive temporary Skapi sessions and can join without creating an account.
- **Realtime groups:** players join the `stillwater-lake` group. Realtime messages share player state and events, including movement, fishing, campfires, grills, and other interactions, so participants see one another in the same lake.
- **Presence and reconnection:** join/leave notices update who is at the lake, and the app handles reconnecting or returning visitors whose temporary session has expired.

## Run locally

You can open `index.html` directly in a browser, or run the app with the included local server. To start the server:

```sh
npm install
npm run dev
```

Then visit [http://localhost:5173](http://localhost:5173).