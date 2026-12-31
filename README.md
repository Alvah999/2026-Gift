# 2026 Gift

Play it: https://alvah999.github.io/2026-Gift/

A blocky Santa holds a red envelope that runs away when you hover over it or click it. Hovers and clicks add up, and after 20 it is caught and goes back to Santa. Press it once more to open it.

The scene is 3D (three.js, loaded from the internet). If it cannot load, a flat version is shown instead.

Open `index.html` in a browser to play. It asks for a name first, and the name decides the amount: edit `AMOUNTS` at the top of that file. Oyunkhuslen and Munkhtushig each get 100,000₮. Erkhembayar gets 25,000₮. `GIFT` holds the message and the amount for any other name. `TRIES`, just below, sets how long the chase lasts. Named guests are then asked for a bank account number: pressing Send passes it to a Google script (`SEND_URL`) that emails it to `MAIL_TO`. Without `SEND_URL`, a ready-made email opens instead. The page itself sends no money.
