## Timing
* Enable ntp, either with [this](https://raspberrypi.stackexchange.com/questions/8231/how-to-force-ntpd-to-update-date-time-after-boot) or [this](http://raspberrypi.tomasgreno.cz/ntp-client-and-server.html)

## Watchdog

* Enable watchdog
* Configure to restart when file not updated
* Update file from Flask server
* Only update file when request made from JS page to redraw screen

## SD card
* Ensure [read only mode](https://gitlab.com/larsfp/rpi-readonly)
* Boot into R/O sd card
* RAM drive for storage

## Browser
* Chromium, in [kiosk mode](https://www.danpurdy.co.uk/web-development/raspberry-pi-kiosk-screen-tutorial/)

## Config
* Ensure [wifi autopoweroff is disabled](http://thelowercasew.com/disabling-wifi-power-management-permanently-for-raspberry-pi-3-with-raspbian-jessie)
* [Remove boot messages](https://raspberrypi.stackexchange.com/questions/59310/remove-boot-messages-all-text-in-jessie)


