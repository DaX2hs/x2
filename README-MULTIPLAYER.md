# Multiplayer for x2

The game now has free online rooms using Firebase Realtime Database. Open [the game](https://dax2hs.github.io/x2/), create a room, and share its six-character code with friends. Friends open the same page and enter the code. Each room supports up to 10 players. Solo play with bots remains available; online rounds use PvP without bots, C4, or grenades.

## Firebase setup already completed

The game is connected to the `x2-multiplayer` Firebase project on the **Spark ($0/month)** plan. Its Realtime Database is hosted in Belgium (`europe-west1`). Anonymous sign-in is enabled, `dax2hs.github.io` is an authorized domain, and the database rules restrict access to signed-in players and their own player records. No billing account is attached.

The Firebase web API key and app ID appear in the browser code because Firebase web config is public. The database rules provide the access control. Never add a service-account key or other private credential to this repository.

## Free-plan limits and prototype notes

Firebase Spark quotas apply to all players and rooms in the project. This is a lightweight friends-play prototype: clients exchange movement and shot events, so it is not cheat-proof and does not use a dedicated authoritative game server. Keep the Firebase project on Spark to avoid usage charges.
