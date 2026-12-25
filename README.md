# Pit Watch

A single-page monitor for Inkbird "iBBQ" Bluetooth thermometers (the ones that use the BBQ Go app).
No build step: serve `index.html` and `icon.png` over HTTPS.

**iPhone:** open the hosted page in the free [Bluefy](https://apps.apple.com/app/id1492822055) browser; Safari has no Web Bluetooth.
Keep it on screen while cooking, because iOS pauses web pages in the background.

**Android:** open it in Chrome. A spare phone can sit by the barbecue, connected and on screen, and send alerts to
your own phone through [ntfy](https://ntfy.sh) (Settings > Alerts to another phone). The topic is random and stays in that browser.

Protocol references: sworisbreathing/go-ibbq, the `cloudbbq` crate, atessmer/ibbqweb.

Hosted at https://jwaterworth.github.io/pit-watch/
