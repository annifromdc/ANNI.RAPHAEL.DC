ANNI Personal Website: upgraded edition

DEPLOY
Upload everything in this folder to the ROOT of your GitHub repository
(index.html, avatar.webp, poster.webp, video.mp4 stay side by side).
GitHub Pages: Settings > Pages > Deploy from a branch > main > /(root) > Save.

EDIT
Everything lives in the CONFIG block at the top of the <script> in index.html.
Live Discord status and Spotify need your Discord account to be in discord.gg/lanyard.

NEW IN THIS VERSION
- Instant status: loads from the Lanyard REST API first, then stays live over the socket
- Custom status and "Playing <game>" shown under Right now
- Spotify card links to the track; browser tab title shows the current song
- Side dots to jump between sections, plus keyboard: Up/Down, PageUp/PageDown, 1-4, M for sound
- Sections fade in as you scroll; phone and video screen tilt toward your mouse
- Share button (native share sheet, or copies the link) and a Discord profile button
- Optional live local-time chip: set timezone: "Asia/Kolkata" (or yours) in CONFIG
- Pauses video when the tab is hidden, skips the heavy blurred copy on Data Saver,
  and starts video on first tap if the browser blocked autoplay
- Skip link, reduced-motion support, richer social-preview tags
- Fixed: the phone's song row now hides when nothing is playing

ADDED IN V2
- Visit counter in the footer (counts each browser once; skips localhost) and a Send love button with a live count.
  Uses the free public service countapi.mileshilliard.com: no signup, but counts are public and can't be tamper-proof.
  If the service is unreachable, the counters simply hide. Set counterKey: "" in CONFIG to turn them off.
- Live "N online . Join" chip: set serverId (Server Settings > Widget > enable, copy Server ID) and invite in CONFIG.
- Spotify card tints itself from the album art and shows animated equalizer bars while playing
- Click/tap sparkles, soft cursor glow, and a hidden Konami-code meteor shower (up up down down left right left right B A)

TIP: for link previews on Discord/Twitter, change og:image in index.html to the
full URL of poster.webp on your site (https://YOURNAME.github.io/REPO/poster.webp).
