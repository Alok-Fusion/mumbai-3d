# South Mumbai in 3D

Explore South Mumbai in your browser, or drive a taxi through it. The streets and buildings come from real OpenStreetMap data, and the whole game is one HTML file built with three.js.

## Run it

Download `mumbai-3d.html` and open it in Chrome, Edge or Firefox. It needs an internet connection, because three.js and the fonts load from a CDN, and a browser with WebGL.

## What you can do

- **Map view:** look around from above, and change the weather and time of day.
- **Ride mode:** move along the streets at eye level.
- **Play the city:** walk or drive your taxi, take on 10 missions, pick up passengers, find 20 places and 60 coins, and spend your money in the garage.
- **Taxi shift:** earn as much as you can in 5 minutes.

Traffic stops at red signals, and the city runs through day, night and changing weather. Progress is saved in your browser.

## Controls

| Key | Action |
| --- | --- |
| W A S D or arrows | Drive or walk |
| Drag the mouse | Look around |
| E | Get in, get out or take a photo |
| Space | Handbrake, or jump on foot |
| Shift | Run |
| R | Put your taxi back on the road |
| J, T, G | Missions, taxi duty, garage |
| N, B | Change the weather, skip 3 hours |
| H, M, Esc | Horn, sound, pause |

On a touch screen, buttons appear for driving and walking.

## How real is it?

Building heights come from the map data where it has them. Other buildings are drawn with 3 floors. Colours, shops, trees, people and traffic are made up to fill the scene, and so are extra buildings in areas the map data leaves empty.

## Credits

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/). The map data inside `mumbai-3d.html` is derived from it.
- [three.js](https://threejs.org), MIT License.
- Khand and Hind fonts by Indian Type Foundry, SIL Open Font License.
