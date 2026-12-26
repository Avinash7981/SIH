# Fitzyouth

[Explore the live prototype](https://avinash7981.github.io/SIH/)

Compare activity, sleep, nutrition and weight trends in this Smart India Hackathon fitness prototype.

![Fitzyouth — The weekly view compares sample activity and sleep patterns with nutrition and weight trends.](docs/screenshots/fitzyouth.png)

*The weekly view compares sample activity and sleep patterns with nutrition and weight trends.*

## Technology stack

| Layer | Technology | Role |
| --- | --- | --- |
| Page structure | HTML5 and CSS | Sections, responsive cards and accessibility controls |
| Interaction | Vanilla JavaScript | Switch chart datasets, compare example sessions and handle messages |
| Visualization | Chart.js | Render activity, sleep, nutrition, weight and performance charts |
| Icons | Font Awesome 6 | Identify metrics, navigation and controls |
| Hosting | GitHub Pages | Serve static assets directly from this repository |

## How it works

[The entry page](index.html) opens [web7.html](web7.html). The HTML, styles, example datasets and event handlers live together in that file. Dashboard tabs switch datasets. The goals section updates progress bars independently. Athlete Skills shows a different set of example measurements for each activity.

Chat responses are selected locally from a small keyword list. **Load example**, **Analyze** and **Compare** operate on preset measurements. The app never requests a camera stream, connects to a wearable or sends messages to a model. Reloading resets the session.

## Explore the demo

- Browse the dashboard and switch between activity tabs.
- Try the contrast and text-size controls.
- Type “workout” or “running” in the assistant to see the scripted response.

This prototype has no account system or clinical assessment. All measurements are illustrative.

## Run locally

Run `python3 -m http.server 8000` in this directory and open [localhost](http://localhost:8000/). The entry page opens `web7.html`, which contains the HTML, styling and interaction logic. Chart.js and external styles need an internet connection.

## Checks and troubleshooting

Switch the dashboard to **Weekly** and look for the changed heading and chart values. Under **Running Form**, select **Compare** to see the previous 40-yard time. Change the goals period to **Monthly**, then send “running” in the chat. Check the high-contrast and large-text buttons independently.

The chart library and icons are loaded from CDNs. If the charts are blank, check connectivity and browser content blocking. Use fictional queries only.
