=====================================================================
 SCOREHUB - Offline Multi-Sport Scorer + Village Tournament Hub (PWA)
=====================================================================
One codebase for Android, iPhone and any web browser. No server, no
build step, no external CDN. All scores are saved on the device and
work 100% offline. Hindi / English switch inside the app (More tab).

FILES IN THIS ZIP
  index.html            the whole app (HTML + CSS + JS in one file)
  manifest.json         PWA install info (name, icons, colours)
  sw.js                 service worker (offline cache)
  icon-192.png, icon-512.png, icon-maskable-512.png   app icons
  README.txt            this file


1) DEPLOY ON GITHUB PAGES (free, 3 minutes)
-------------------------------------------
  a. Create a new public repository on github.com (example: scorehub).
  b. Upload ALL 6 files from this ZIP to the repository root
     (Add file -> Upload files -> Commit).
  c. Settings -> Pages -> Source: "Deploy from a branch",
     Branch: main, Folder: / (root) -> Save.
  d. After ~1 minute open  https://YOUR-NAME.github.io/scorehub/
  e. On Android Chrome: menu -> "Install app" / "Add to Home screen".
     On iPhone Safari: Share -> "Add to Home Screen".
  Any static host works the same way (Netlify, Cloudflare Pages, your
  own server). The app must be served over https:// (or localhost) for
  the service worker / offline install to work. Opening index.html
  directly from a file also works for scoring, just without install.

  Testing locally:  python3 -m http.server 8000   then open
  http://localhost:8000/index.html

  UPDATING: change VERSION in sw.js (for example scorehub-v1.0.1) every
  time you replace the files, so phones pick up the new version. Match
  data is never touched by an update.


2) QUICK START (Hinglish)
-------------------------
  * Home par koi khel dabao (Cricket, Kabaddi, Football, Volleyball,
    Badminton, TT, Kho-Kho, Basketball, Local Sport) -> teams ke naam
    likho -> START MATCH.
  * Cricket: pehle Striker / Non-striker / Bowler daalo. Phir Wide /
    No Ball / Bye / Wicket chun kar run dabao. Over poora hone par
    agla bowler poocha jata hai. Wicket par "kaise out" aur agla
    batsman poochha jata hai. Har tap UNDO ho sakta hai.
  * Village rule: "Last man batting" option se aakhri batsman akela
    khel sakta hai.
  * Kabaddi: Pro style (revival, bonus, super tackle, all-out, do-or-
    die) ya Circle / Village style. Raid timer aur half timer built in.
  * Tournament tab: Knockout (byes ke saath), League, ya Group + Knockout.
    Points table, NRR (cricket) / score difference, MVP, champion, CSV
    export sab automatic.
  * Players tab: profile + photo upload + career stats + rankings.
    Player ka naam scoring ke time jaisa likhoge waisa hi stats mein judta hai.
  * Clubs tab: gaon ke clubs register karo (village / district / state)
    -> district aur state leaderboard apne-aap banta hai.
  * Share tab (har match mein): live link, QR, snapshot link, TV
    scoreboard, OBS overlay, poster (PNG), print / PDF.
  * More tab: language, organisation naam, Firebase live sync, PIN,
    backup / restore, trash, install, erase.


3) FEATURES
-----------
  Sports      Cricket (ball-by-ball, wickets, FOW, partnerships,
              worm + run-rate + over graphs, village rules), Kabaddi,
              Football (cards, subs, penalty shootout), Volleyball,
              Badminton, Table Tennis, Kho-Kho, Basketball, Athletics
              trials (multi-runner stopwatch + personal bests) and a
              fully custom local sport with your own scoring buttons.
  Safety      Auto-save after every ball/point, undo / redo, event
              history, two rotating storage slots with checksum,
              3 automatic backups, 30-item trash, result lock,
              export / import backup (merge or replace, tamper check).
  Roles       Admin / Scorer / Viewer PIN on the device (More tab).
  Live        Optional Firebase Realtime Database sync, spectator
              link (any browser, no install), QR join, offline queue
              that uploads when internet returns.
  Broadcast   TV scoreboard page, transparent OBS overlay page,
              posters in 3 themes (1080x1350 PNG).
  Languages   English and Hindi (Devanagari).


4) LIVE SYNC SETUP (optional, free)
-----------------------------------
  1. Go to console.firebase.google.com -> create a free project.
  2. Build -> Realtime Database -> Create database (any region).
  3. Copy the database URL (https://xxxx-default-rtdb....firebasedatabase.app).
  4. Rules tab -> use the rules below -> Publish.
  5. In the app: More -> Live sync -> paste URL -> Save -> Test connection.
  6. Open any match -> Share tab -> copy the spectator link / show QR.

  Simple rules (village events):
      {
        "rules": {
          "scorehub": {
            ".read": true,
            ".write": true
          }
        }
      }

  IMPORTANT: with these open rules anyone who knows your database URL
  can write under /scorehub. Keep the URL private, use it for the
  event, and delete the data afterwards. For real security put your own
  authentication rules in Firebase.

  Spectators see updates within about 2-3 seconds (polling, not
  websockets). Spectator clocks can differ by a few seconds if the
  phones' clocks are not in sync.


5) STREAMING / TV
-----------------
  * TV scoreboard: Share tab -> TV scoreboard link. Open it on a smart
    TV browser, laptop with HDMI, or cast it. Press F for fullscreen.
  * OBS / YouTube / Streamlabs: add a Browser Source with the OBS
    overlay link (transparent background, add ?zm=1.5 to scale it).
    Needs live sync (section 4) so OBS can read the score.
  * The app does NOT push RTMP video by itself. It supplies the score
    graphics; your streaming software supplies the video.


6) KNOWN LIMITS (honest list)
-----------------------------
  * PINs are a device-side lock to stop accidental edits. They are not
    server security; someone with the phone and technical skills can
    bypass them.
  * Data lives in the browser storage of each device. Clearing browser
    data or "Erase" deletes it - export a backup regularly.
  * Athletics trials are stored locally and are not synced live.
  * Camera QR scanning works only in browsers that support the
    BarcodeDetector API (recent Chrome / Android). Elsewhere paste the
    link instead.
  * iPhone installs via Safari "Add to Home Screen". Safari may clear
    storage of sites not opened for several weeks - use backups.


7) PRIVACY
----------
  No analytics, no tracking, no third-party scripts. Data leaves the
  device only if you turn on live sync (to your own Firebase) or share a
  link / backup yourself.

=====================================================================
