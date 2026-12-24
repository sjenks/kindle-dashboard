# Kids Dashboard for Kindle Oasis

A picture dashboard for a child, running on a jailbroken Kindle Oasis: the day
of the week, whether it is a school day, an analog clock, the season, the
weather with what to wear, the day's routine or the next few days' weather,
and what is coming up ("3 days").

Everything is drawn on the Kindle by one self-contained program. While it is
showing, the touchscreen is switched off; a secret sequence on the page-turn
buttons returns to the normal Kindle.

## Set it up

1. Edit `config.yaml`: timezone, latitude/longitude, units and the unlock
   sequence. Private calendar (ICS) links go in `calendars.txt`, one per line,
   not in `config.yaml`: each link is a password to its calendar, and
   `calendars.txt` is git-ignored so it never reaches GitHub.
2. Edit `events.yaml` for birthdays and other events. Photos of your own
   (`grandma.jpg`) go in a `pictures` folder next to it.
3. See how it looks on this PC:

   ```powershell
   .\scripts\preview.ps1                       # writes preview.png
   .\scripts\preview.ps1 -now 2026-12-24T08:30 # pretend it is another time
   ```

4. Build and install:

   ```powershell
   .\scripts\build.ps1
   ```

   Plug the Kindle in over USB and copy `dist\extensions\kidsdash` into the
   `extensions` folder on the Kindle. This needs KUAL (the Kindle Unified
   Application Launcher) installed.

5. On the Kindle: KUAL > Kids Dashboard > **Button test** shows what each
   page-turn button is called (`prev` / `next`), so you can check your unlock
   sequence. Then **Start**.

## The child lock

- The touchscreen is grabbed exclusively: taps reach nothing.
- To unlock: stop pressing for two seconds, then enter `unlock_sequence` on
  the page-turn buttons within `timeout_seconds`. One wrong press spoils the
  attempt until the next two-second pause, so button mashing does not get
  through.
- Between redraws the Kindle is asleep and the buttons do nothing. Press the
  power button to wake it: it then stays awake for `stay_awake_seconds`
  (60), long enough to pause and enter the sequence. Every button press
  restarts that wait.
- `grab_power_button: true` keeps the Kindle's own software from seeing the
  power button at all (experimental).
- Escape hatch: holding the power button for about 40 seconds restarts the
  Kindle, which comes back as a normal Kindle. The lock cannot outlive the
  dashboard process.

## School days and the routine

Both are set in `config.yaml`, and both are optional.

- `school.days` lists the weekdays with school. The dashboard then shows
  "School day" or "Home day" next to the season, and a little school on each
  school day of the week. A day with an event whose title has one of
  `school.off_words` in it ("No school", or a "Spring break" that lasts all
  week) is a home day; such events come from the calendars or `events.yaml`.
  The school's own closures (public holidays, staff training) go in
  `school.closed` as dates or ranges, and are home days without showing up
  under "coming up".
- `routine` is the day in pictures: each step has a `time`, a `title` and a
  `picture`, and `on: school` or `on: home` keeps a step to those days. The
  step under way stands out, the ones before it are ticked off, and the next
  ones follow. The routine takes the place of the forecast; `routine: []`
  brings the forecast back.

## Portrait or landscape

`display.orientation` in `config.yaml` is `auto`, `portrait`, `landscape` or
`landscape-flipped`.

- `auto` follows the Kindle as it is turned, using the Oasis motion sensor:
  portrait either way up, and landscape with its own layout. It redraws once
  the Kindle has been still for a second.
- The others fix the orientation. If landscape comes out upside down for the
  way the Kindle is propped up, switch to the other landscape setting.

The page-turn buttons keep their names whichever way the Kindle is turned, so
the unlock sequence is always pressed on the same physical buttons.

## Good to know

- Battery: the dashboard redraws every 5 minutes (`clock_minutes`) and puts
  the Kindle into its deep sleep in between, with an alarm to wake it for the
  next redraw; the e-ink screen keeps the picture without power. Wi-Fi is
  switched on only to fetch the weather and calendars (hourly), and the front
  light is off. Wi-Fi and the light are put back as they were on unlock. The
  log has a battery line every hour, to see how long a charge lasts.
  `power.sleep: false` keeps the Kindle awake instead (about a day on a charge).
  At 15% or less (`power.low_battery`) a big "Battery low" warning takes the
  place of the forecast (or the routine) until the Kindle is plugged in.
- If the weather or the calendars have not refreshed for three hours or more
  (the Wi-Fi is down, say), a small note at the bottom left says for how long.
- On a charger the dashboard keeps updating: it stays awake instead of
  sleeping between redraws, and goes back to sleeping once unplugged. The
  log says which it is doing ("on a charger" / "on battery").
- Charge it from a wall charger rather than a computer. Cabled to a computer
  the Kindle offers itself as a USB drive, which takes the dashboard's files
  away while it is running. If the screen is ever stuck on an old picture,
  hold the power button for about 40 seconds to restart the Kindle.
- With `orientation: auto`, the Kindle notices being turned only while it is
  awake. If the picture does not turn by the next redraw, press the power
  button.
- Weather comes from [Open-Meteo](https://open-meteo.com) (no account needed).
  Calendars are read from private ICS links; repeating events are supported
  for the common cases (daily, weekly, monthly, yearly).
- If [FBInk](https://github.com/NiLuJe/FBInk) is present (it ships with
  KOReader, or drop the binary in `extensions/kidsdash/bin/`), it is used for
  drawing; otherwise the Kindle's built-in `eips` is.
- Troubleshooting: `extensions/kidsdash/kidsdash.log` on the Kindle.
- Add pictures by adding a line to `assets\manifest.txt` and rebuilding.

## Development

Go lives in `.tools\` (nothing is installed system-wide). `. .\scripts\env.ps1`
puts it on the path for the current shell; then `go test ./...`.

## License

The code is under the MIT License (see `LICENSE`). The bundled artwork keeps
its own licenses: pictures are from [OpenMoji](https://openmoji.org)
(CC BY-SA 4.0) and the font is Lilita One (SIL Open Font License).
