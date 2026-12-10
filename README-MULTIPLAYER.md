# Online play setup

This adds small online rooms to the existing GitHub Pages game. A room can hold up to 10 players. Players use the same map, their positions and shots are synchronized, and Firebase anonymous sign-in protects the room data. Solo mode still uses the original bots. Online rooms use player-versus-player rounds without bots, C4, or grenades.

## Set up the free Firebase project

1. In the [Firebase Console](https://console.firebase.google.com/), create a project and keep it on the **Spark** plan. Do not add a billing account.
2. In **Build → Authentication → Sign-in method**, enable **Anonymous** sign-in.
3. In **Authentication → Settings → Authorized domains**, add `dax2hs.github.io`.
4. In **Build → Realtime Database**, create a database. Choose a location and leave it in locked mode until the rules are added.
5. In the database **Rules** tab, paste the contents of `firebase-rules.json` and publish them.
6. In **Project settings → General**, register a Web app and copy its Firebase config. In `index.html`, replace the five `PASTE_...` values in `FIREBASE_CONFIG` with the matching `apiKey`, `authDomain`, `databaseURL`, `projectId`, and `appId` values. Use the `databaseURL` shown in the Realtime Database console; its region-specific host may differ from the example placeholder.
7. Publish the changed `index.html` and `firebase-rules.json` to the GitHub Pages source. Reload the game, create a room, and share the six-character code with a friend. They open the same game page and enter that code.

The web API key in Firebase's web config is intended to be visible in browser code. Do not put a service-account key or other private credential in `index.html`. The included rules require anonymous authentication and restrict each player record to its owner.

## Free-plan limits

Firebase currently lists 1 GB stored data, 10 GB/month database downloads, and 100 simultaneous database connections on its no-cost Spark plan. If a Spark quota is exceeded, Firebase turns that product off until the next monthly cycle instead of charging for the overage. This game caps an individual room at 10 players, but total use across all rooms still counts toward the project quota. [Realtime Database billing](https://firebase.google.com/docs/database/usage/billing) · [Spark limits and over-quota behavior](https://firebase.google.com/docs/database/faq-and-troubleshooting)

This is a lightweight friends-play prototype: clients exchange movement and shot events, so it is not cheat-proof and does not use a dedicated authoritative game server. Keep the Firebase project on Spark to avoid usage charges.
