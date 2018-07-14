## Architecture

* [Bottle](https://bottlepy.org/docs/dev/) server, collects/caches data from various sources and serves it up
* JS front end, running in chromium kiosk mode
* Robust structure -- each on-screen component should be able to failover safely
* Auto-update via github (check for new updates)
* Robust auto-restart/keep-alive script, including watchdog for failsafe
* NTP for clock synchronisation

## JS libraries
* [Snap](http://snapsvg.io/about/) (allows using existing svg)
* [svgjs](http://svgjs.com/) (small, fast, simple)
* Using AJAX to make requests to JSON endpoints (or image endpoints for images) [AJAX example](https://www.w3schools.com/js/js_json_http.asp)
