# Load-Shedding Time Manager for Rural Areas

A simple web application that shows area-wise load-shedding schedules, the current power status, the next power cut or expected restoration time, and an advance warning before a scheduled cut.

## Features

- Select an area and view its daily power-cut schedule
- Check power status at the current or a manually selected time
- Shows **Power ON**, **warning**, or **Power OFF** status
- Warns the user when the next cut starts within 60 minutes
- Shows expected restoration time during load shedding
- Colour-coded alerts for quick understanding

## How it works

Schedule timings are stored in a JavaScript object named `schedules`. The `toMinutes()` function converts each `HH:MM` time into minutes since midnight so times can be compared numerically.

The application then checks:

1. Whether the selected time falls inside a load-shedding slot.
2. Which power-cut slot starts next.
3. Whether that next slot begins within 60 minutes.

The schedule timings in this prototype are sample/demo data and can be replaced with official electricity-board schedules without changing the program logic.

## Technologies used

- HTML
- CSS
- JavaScript

## How to run

Open `index.html` in any modern web browser. No installation or server is required.

## Test results

| Area and time | Status shown | Result |
|---|---|---|
| Hubli Rural, 10:00 | Power ON | Next cut shown as 13:00–15:00 |
| Hubli Rural, 18:30 | Power ON with warning | Alert that the cut starts in 30 minutes |
| Hubli Rural, 20:54 | Power OFF | Expected restoration shown as 21:00 |

## Screenshots

### Power ON
![Power on case](screenshots/power-on.png)

### Advance warning
![Warning case](screenshots/warning.png)

### Power OFF
![Power off case](screenshots/power-off.png)

## Future improvements

- Live schedule data from electricity boards
- SMS or WhatsApp alerts
- Kannada language support
- Village-wise and feeder-wise schedules
- Mobile app with notifications
