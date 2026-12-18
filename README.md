# Skyward — Tower Tycoon

An original tower-building management game. Build floors, rent offices, sell condos, run elevators and keep your tenants happy as you climb from 1★ to a 5★ landmark.

## Run it

Open `index.html` in Chrome, Edge or Safari. No install or internet needed. The game saves itself in the browser.

### On an iPad

Open the GitHub Pages address in Safari, then tap **Share → Add to Home Screen**. It opens full-screen with its own icon, and your tower stays on the device.

To publish changes, commit and `git push`; GitHub Pages updates within a minute or two. Bump the `?v=` number on the CSS and JS links in `index.html` so the iPad picks up the new files.

## Controls

- **👆 Look:** drag to pan, pinch to zoom, tap anything to inspect it (add elevator cars, extend shafts, demolish).
- **Build tools:** tap to place a room, or drag to lay floors, lobbies and elevator shafts. Use two fingers to move around while building.
- **Computer:** scroll to zoom, right-drag to pan, space to pause, Esc to cancel a tool.

## How it works

- One tick is 10 game seconds. At normal speed a day lasts about 3 minutes, and about 12 seconds at the fastest speed.
- Workers arrive 7:30–9am, half go to a café for lunch, and they leave 5–7pm on weekdays. Residents commute and shop on weekends. Hotel guests check in in the evening and leave the next morning. Shops, cafés, cinemas and the Sky Garden draw visitors based on population.
- People route across stairs, regular elevators (up to 30 floors) and express elevators (Ground, every 10th floor and their ends), transferring as needed.
- Room types unlock with stars. Offices: Startup and Office (1★), Exec Suite (3★), Corporate HQ (4★, floor 20+). Homes: Studio and Condo (1★), Loft (2★), Penthouse (4★, floor 30+). Hotels: Hotel Room and Family Room (2★), Hotel Suite (3★). Bigger, fancier rooms pay more but fill more slowly, and their tenants' ratings run lower.
- Every room that earns money has High, Medium and Low prices (1.3×, 1× and 0.7× the base). New rooms use your default price for that room type, which starts at High. Change it in the bar above the tools while building, or per room by tapping it. Higher prices bring in fewer tenants and customers and lower the rating; lower prices do the opposite. A sold condo's price is locked until it's resold.
- Every trip's waiting time feeds the room's rating. Offices and condos that stay unhappy three days in a row move out.

| Star | Needs |
|---|---|
| 2★ | Population 250 |
| 3★ | Population 1,000, a hotel room, a boutique and a café |
| 4★ | Population 2,500, a cinema and 2 parking garages |
| 5★ | Population 5,000, a Sky Garden (floor 50+) and an express elevator |

## Files

- `index.html`, `css/style.css`: page and interface
- `js/game.js`: the whole game (simulation, elevators, rendering, input, saves)
- `manifest.webmanifest`, `icons/`: home-screen install
