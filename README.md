# Stint Compare – SimHub Dashboard

A SimHub plugin and a Dash Studio dashboard that show [Stint Compare](https://github.com/ugf-creator/StintCompare)'s live data on any screen SimHub can drive: a second monitor, a tablet, a phone, a dash display.

Stint Compare keeps doing the analysis; this add-on only **displays** it. Everything stays on your PC: no accounts, no internet connection, no data leaves your machine.

## What you get

A 16:9 dashboard with three screens that switch by themselves with the iRacing session:

- **Practice / warm-up**
- **Qualifying**
- **Race**

plus a **"Waiting for Stint Compare"** screen. When Stint Compare is open but iRacing is closed, that screen says **"iRacing is not running"** instead, and stays until iRacing starts.

![Stint Compare - SimHub](docs/images/Stint%20Compare%20-%20SimHub.djson.00.png)

### Practice / warm-up

Laid out like Stint Compare's overlay:

- laps completed, reference and session clock
- wind compass and track, with sky and rain icons
- comparison with the reference lap: last lap time and average gap per lap ("avg"), or a note when no reference is chosen
- tyre temperatures with the same colour scale as Stint Compare (or a note when they can't be read)
- the **9 cars on track around you** (4 ahead, you, 4 behind) in large type, ordered by position around the lap, so your own row never disappears and the others don't flicker

![Stint Compare - SimHub](docs/images/Stint%20Compare%20-%20SimHub.djson.01.png)

### Race

- stint length, position and race lap (e.g. *P6 of 24 • lap 35 of 40*), race clock, wind box
- the 9 cars around your position: gap, last pit lap, stint lap (**BOX** when in the pits) and their last 5 laps compared with yours (green = slower than you, red = faster)
- your stints: laps, laps under yellow, and which tyres were changed (4-section tyre icon laid out like the car: light grey = changed, dark grey = kept)
- driver names written as *Surname N.* and iRating; alternating dark/light rows, your own row in teal

> iRacing doesn't report tyre tread live, so the dashboard doesn't show it.

![Stint Compare - SimHub](docs/images/Stint%20Compare%20-%20SimHub.djson.03.png)

**Under Yellow Flag**

![Stint Compare - SimHub](docs/images/Screenshot%202026-12-05%20142316.png)


## Units and colours

- **Metric or imperial**: follows the choice made in Stint Compare. The dashboard shows °C or °F, kPa or psi, km/h or mph accordingly.
- **Tyre colours**: same continuous colour scale as Stint Compare, based on the six temperature limits in its settings (recommended values when missing), with readable text colours.

## How the numbers are counted

Counting matches Stint Compare's overlay:

- **Laps completed**: the out lap from the pits doesn't count; it becomes 1 once a full lap from line to line is done, then goes up by one at every lap.
- **Stint lap**: the out lap is 0, and the first crossing of the line out of the pit lane is lap 1. A car already on track before its stint could be recorded shows **">"** in front of the number.

## For SimHub users and dashboard authors

The plugin reads the shared memory `Local\StintCompare.SimHub.v1` and publishes every field as a `StintComparePlugin.*` property, ready to use in your own dashboards.

| Property | Meaning |
|---|---|
| `StintComparePlugin.Available` | `false` when no data has arrived for more than 2 seconds |
| `StintComparePlugin.DataSource` | Whether the dashboard is using Stint Compare's full contract or the fallbacks |
| `StintCompareRunning`, `IRacingRunning`, `WaitingFor` | State of the two programs (only process names are checked) |
| `Display.*` | Ready-to-show values and unit labels, already converted to the chosen units |

Data counts as new only when Stint Compare's timestamp has moved on and is less than 5 seconds old, so what Stint Compare leaves behind when iRacing closes never brings back the last screen.

When Stint Compare sends the whole contract, the dashboard uses its values exactly as sent. For older Stint Compare versions the plugin falls back on other sources: Stint Compare's settings file (read only), its live session file, and iRacing's data as SimHub reads it. Cars around you, race standings, driver names, iRating, stint laps and last lap times are filled in this way when Stint Compare doesn't send them. SimHub's own data is used for a driver only when Stint Compare hasn't recorded that driver.

## Requirements

- Windows, with [SimHub](https://www.simhubwpf.com/) installed
- iRacing
- Stint Compare (recent version recommended, so the dashboard can use the whole contract)

## Installation

1. Close SimHub.
2. Copy `StintCompare.SimHub.dll` into SimHub's installation folder.
3. Start SimHub and enable **Stint Compare** in *Settings → Plugins*.
4. Double-click `StintCompare-SimHub.simhubdash` to import the dashboard, or add it from *Dash Studio*.
5. Start Stint Compare and iRacing: the dashboard switches screen by itself.

## Download

Get the latest `StintCompare-SimHub-x.y.z.zip` from the [Releases](../../releases) page. Each release lists the file's **SHA-256** and a **VirusTotal** link in the changelog, so you can verify the download.

## Support

Questions and bug reports are welcome, in English or Italian. Please include your SimHub and Stint Compare versions.
