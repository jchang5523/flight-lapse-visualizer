# Flight Lapse Visualizer

Replay a year of your flights on a 3D globe. An airliner flies each route in date order while a timeline and mile counter keep up.

The site opens with made-up sample flights. Choose **Add your flights** to replace them.

## Add your flights

- **By hand:** enter the date and the two airports. Everything else is optional.
- **From a spreadsheet:** paste a table or choose a CSV file under **Import**.
- **With your AI:** copy a prompt from **Ask your AI**, or from [PROMPTS.md](PROMPTS.md). It asks your assistant to find your flights and return a table you can import.

### CSV columns

| Column | Required | Example |
|---|---|---|
| `date` | Yes | `2026-03-08` |
| `from`, `to` | Yes | `DEN`, `LIS` |
| `flight` | No | `Sample Air 101` |
| `departs`, `arrives` | No | `2:15 PM` |
| `type` | No | `personal` or `work` |
| `trip` | No | `Portugal` |

If `trip` is blank, flights are grouped by when you leave and return to the city you use most.

## Privacy

Flights are saved in your browser's local storage. The site has no server, accounts or tracking, and it loads every file from its own folder. Clearing your browser data removes your flights, so use **Download CSV** to keep a copy. Whoever hosts the site can still see ordinary web traffic, as with any website.

## Put your own copy online

1. Create a public repository on GitHub.
2. Upload everything in this folder, including `assets`.
3. Open **Settings**, then **Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. Wait a minute or two, then open the link GitHub shows on that page.

Don't add your own flight list to the repository. Anything in a public repository can be read by anyone.

## Run it on your computer

Opening `index.html` directly won't work, because browsers block pages from loading local data files. Start a small server in this folder instead:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Good to know

- Miles use the shortest path between airports, so the real distance flown is a little higher.
- The site shows one year at a time. Use the year menu to switch.
- It needs a browser with 3D graphics (WebGL).

## Credits

- Earth imagery: NASA, by way of [three-globe](https://github.com/vasturiano/three-globe) (MIT), recolored for this project
- Borders: [Natural Earth](https://www.naturalearthdata.com), by way of [world-atlas](https://github.com/topojson/world-atlas) and [us-atlas](https://github.com/topojson/us-atlas) (ISC)
- Airports: [OurAirports](https://ourairports.com/data/) (public domain)
- [three.js](https://threejs.org) (MIT), [TopoJSON](https://github.com/topojson/topojson) (BSD/ISC), and the [Geist](https://github.com/vercel/geist-font) font (SIL Open Font License)

The code is available under the [MIT License](LICENSE).
