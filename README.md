# The Long Way

We built an Uber that takes longer to get you home. On purpose.

The Long Way is our take on Uber for scenic routes. Kevin (YunJong) Na, Bo-Yi (Bowie) Yeh and Dennis Wang built it at the UMich AIET × SpaceX Super Intelligence Grokathon (November 30 to December 2, 2026). An AI agent, Grok Bot, considers your mood, the weather, the daylight and road conditions to find you a scenic route, then coordinates the ride with your driver.

![A practice ride on the stage page: the rider app, what Grok Bot did, and the crew app. The rider took the long way Grok suggested, and Grok sent Maya.](docs/ride.png)

*A practice ride on the stage page: the rider app (left), what Grok Bot did (middle), and the crew app (right). The rider took the long way that Grok suggested, and Grok sent Maya, a driver who matches the way the rider wants to ride. The pictures in this README come from practice mode, so Grok is the pretend one and the map is the plain drawing you get without a Google key.*

Demo video: https://www.youtube.com/watch?v=pcOiIX1yVbM

## Try it without any keys

You need Python 3.9 or newer on macOS (Linux should work but is untested). There is nothing to install.

```bash
python3 launch.py --practice
```

This runs both apps with a pretend Grok on your own machine, so it needs no account and spends nothing. Each start begins with an empty ledger. Stop it with Ctrl+C.

- Rider app: http://127.0.0.1:8642
- Crew app, with the dispatch board and a driver's phone: http://127.0.0.1:8643
- Both on one screen: http://127.0.0.1:8642/stage
- The phone page, with Rider, Grok and Crew tabs: http://127.0.0.1:8642/phone

Without a Google Maps key the map is a plain drawing. To see Google Maps and Street View, copy `.env.example` to `.env` and set `GOOGLE_MAPS_KEY` to a browser key that allows `http://127.0.0.1:8642/*` and `http://127.0.0.1:8643/*`.

## How a ride works

1. The rider picks a pickup and a destination, and says how many minutes they can spare, how they feel and how much talk they want.
2. The rider app sends the ride to the Grok Bot intake routine by webhook. Grok looks up tonight's weather, sunset, road closures and games, then answers with two or three routes and the one it recommends. It may ask one question first.
3. The app calculates and checks the routes, minutes and prices. The rider chooses.
4. The dispatch routine weighs the live roster, picks a driver and a pickup time, and writes the driver's brief. The crew board and the driver's phone update.

<img src="docs/routes.png" width="600" alt="Grok's plan for the ride: what it looked up, the three routes it sent and the long way it suggests, next to the rider app's list of routes.">

*Steps 2 and 3 in the practice ride: what Grok looked up, the long way it suggests, and the routes the rider chooses from.*

The rule behind it, from `bot/standing.txt`: the app calculates and checks, Grok judges, the rider chooses. If a rider says they don't feel safe, the app accepts only the direct drive, marked urgent.

A webhook answer of 200 only means a Grok run started. Grok answers later by POSTing to a one-time callback address, and the app checks that answer before it shows anything.

## Run it with the real Grok Bot

Each booking starts two Grok Bot runs, intake and dispatch, and both spend your Grok usage.

1. In Grok Bot, make two routines with a webhook trigger, one from `bot/intake.txt` and one from `bot/dispatch.txt`. `bot/standing.txt` holds the Bot's standing instructions.
2. Copy `.env.example` to `.env` and put each routine's webhook address and key in it. `GOOGLE_MAPS_KEY` and `XAI_API_KEY` (the spoken voice) are optional.
3. Install `cloudflared`. Grok answers by POSTing back to your machine, so the launcher opens a Cloudflare quick tunnel and writes its address into `.env` as `PUBLIC_BASE_URL`.
4. Start both apps and the tunnel:

```bash
python3 launch.py
```

`python3 launch.py --fresh` moves the old ledger aside first and keeps the stored routes. The launcher refuses a port that is taken and names the process that holds it. It never stops a process it did not start.

When a driver starts the ride, the car on the rider's map runs the route once in 40 seconds. That speed is for the demo, not the real drive.

## On a phone

`python3 launch.py --phone` (also with `--practice`) serves the rider app at `https://<tailscale-name>` and the crew app at `https://<tailscale-name>:8443` through Tailscale Serve, which needs Tailscale with HTTPS certificates turned on. Open `https://<tailscale-name>/phone` on a phone in your tailnet, and add `https://<tailscale-name>/*` to the Google key. `python3 launch.py --phone-off` turns those two addresses off. The callback tunnel stays as it is.

<img src="docs/phone.png" width="720" alt="The phone page during the same ride: the Rider, Grok and Crew tabs.">

*The phone page during the same ride, one tab at a time: Rider, Grok and Crew.*

## Changing a routine

One routine at a time. Wait for done before the next. Put this sentence on the clipboard, then a blank line, then the file (`bot/intake.txt`, `bot/dispatch.txt`, or `bot/standing.txt`):

Replace the whole instruction of this routine with the text below. Keep its webhook trigger, address and key exactly as they are, keep it active, and do not create a second routine.

Then, in Grok Bot:

1. Click the Bot's name at the top of the chat.
2. Choose Details.
3. Choose the routine.
4. Choose Edit.
5. Then click at the end of the text that appears in the message box.
6. Then paste.
7. Then send.

## Tests

```bash
python3 scripts/check.py
```

This runs both apps against a pretend Grok, with a temporary ledger, on free ports. It can run while the real apps are up. On a fresh clone one check, shown trips, is skipped: it replays real roads from the route cache that running the app leaves in `data/ledger.sqlite`.

`python3 scripts/live_check.py` books one real ride through your routines. It needs both webhook lines and an https `PUBLIC_BASE_URL` in `.env`, and it spends Grok usage.

## Files

| What | Files |
| --- | --- |
| Rider app | `customer.py`, `index.html`, `app.js`, `app.css` |
| Crew app: dispatch board and driver's phone | `crew.py`, `crew.html`, `crew.js` |
| Phone page with Rider, Grok and Crew tabs | `phone.html`, `phone.js`, `phone.css` |
| Both apps on one screen | `stage.html`, `stage.js` |
| The shared ride ledger (SQLite) | `ledger.py` |
| Webhooks to Grok Bot, callbacks and checks | `calls.py`, `office.py`, `contract.json` |
| The Grok Bot instructions | `bot/standing.txt`, `bot/intake.txt`, `bot/dispatch.txt` |
| Routes, places and fares | `routing.py`, `places.py`, `plan.py`, `pricing.py`, `places.json`, `route.json` |
| Pretend Grok, for practice and tests | `pretend.py` |
| Starts everything | `launch.py` |
| The pictures in this README | `docs/` |

## Photos

The three place photos in `photos/` are by Dwight Burdette, CC BY 3.0 (see `photos/CREDITS.md`). In the demo, rides along Main Street and through Kerrytown ended on holiday photos and a short drive video. We don't have the rights to share those, so they are not in this repo, and those rides end like any other.

## Credits

Built by Kevin (YunJong) Na, Bo-Yi (Bowie) Yeh and Dennis Wang, with Cursor. This is the version in the demo video, from the branch [`dennis/the-long-way`](https://github.com/kevinyjn1/grokathon/tree/dennis/the-long-way) of the team repo [kevinyjn1/grokathon](https://github.com/kevinyjn1/grokathon), which keeps the full commit history. The repo's `main` branch has a Next.js version of The Long Way.

## License

MIT for the code (see `LICENSE`). The photos keep their CC BY 3.0 license. Google Maps and Street View run on your own key, under Google's terms.
