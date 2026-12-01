<img width="428" height="108" alt="scrobbleflow-logo" src="https://github.com/user-attachments/assets/9e384e2d-9984-4a0f-a26b-c42b78330edf" />

---

An interactive data visualisation tool built to explore and analyse your Last.fm listening history. ScrobbleFlow uses your scrobbling history to create interactive and detailed charts, giving you new ways to explore your artist, album, and track listening history.

**Try it out at** https://westbrooke117.github.io/scrobbleflow/

## Key Features
- Compare your artist, album, or track data against each other with a variety of chart types
- Forecasting options let you see where your listening habits are trending
- Search through all of your scrobbled items for comparison
- Data smoothing lets find trends without spikes in data
- Export your chart as either an image or to a CSV file

## Running locally
Notice: Due to recent changes to the last.fm API, a Pro account is now needed to use most endpoints in the API.

1. Get a Last.fm API key at https://www.last.fm/api/account/create
2. Copy `.env.example` to `.env.local` and set `VITE_LASTFM_API_KEY` to your key
3. `npm install`, then `npm run dev`

## Preview Screenshots
<img width="2551" height="1287" alt="FireShot Capture 001 - ScrobbleFlow - westbrooke117 github io" src="https://github.com/user-attachments/assets/0ecb182a-1df0-4707-954d-1bf66dc28651" />
<img width="2551" height="1287" alt="FireShot Capture 002 - ScrobbleFlow - westbrooke117 github io" src="https://github.com/user-attachments/assets/3e42f692-762d-4a71-899f-29bc61897efc" />
<img width="2551" height="1287" alt="FireShot Capture 004 - ScrobbleFlow - westbrooke117 github io" src="https://github.com/user-attachments/assets/a32cea6e-e06c-497a-ba38-38ccb3f67e4a" />
<img width="2556" height="1285" alt="Screenshot 2026-10-13 235924" src="https://github.com/user-attachments/assets/615866a8-f156-4c52-9ecf-4a02d1f863c5" />