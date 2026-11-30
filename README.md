# Garuda and Amrita

Interactive Madhubani story. Plain HTML + JavaScript (GSAP), no build step.

Pages: home.html → prologue.html → screen2.html → screen3.html → screen4.html → screen5.html

Mobile version: mobile/ (same pages, tap or swipe to move through the story, portrait framing).
Phones that open the home page are sent to mobile/ automatically; add ?desktop to the address to stay on the desktop version.
The mobile pages use the drawings from the main folders (../art, ../s2 …), so there is only one copy of the art.

Folders:
- art/ home page drawings · pro/ prologue drawings + story card
- s2/ s3/ s4/ s5/ drawings for screens 2–5
- fonts/ Yatra One · vendor/ gsap.min.js
- mobile/ the phone pages + mobile.js / mobile.css
- audio/music.mp3 the background music · music.js the player

Put everything at the top level of the repository (index.html must be in the root) and turn on GitHub Pages.

Background music: index.html is a small player page. It plays audio/music.mp3 on a seamless loop and shows the
story pages inside it, so the music carries on from page to page. Browsers only allow sound after the first
click, tap or key press, so the music starts then. Any page opened on its own address jumps into the player.
