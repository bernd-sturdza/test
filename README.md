# ERG Rider

A free, single-page app for riding structured ERG workouts on a Bluetooth FTMS smart trainer (tested design target: Elite Tuo) with a Bluetooth heart rate strap (e.g. Polar H10).

On iPhone, open the GitHub Pages URL in the **Bluefy** browser (Safari has no Web Bluetooth). Add `?demo` to the URL to try it with simulated devices.

After a ride, **Save FIT** gives a file for Strava (marked as an indoor ride); TCX and CSV are also available.

Workout format, one step per line: `10m 150`, `30s 400w`, `1:30 200`, `5m 120-200` (ramp), `20m 90%` (of FTP), `5x 1m 300, 2m 150` (repeats).
