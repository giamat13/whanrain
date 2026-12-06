# whenrain

Short-term rain forecast in the browser, from radar, for any city worldwide. It reads two recent radar frames, measures which way the clouds move and how fast, then looks "upwind" of your location to estimate when the next break (even 5 minutes) and the next rain will come, for the next 3 hours.

Single static file, no build, no dependencies: [index.html](index.html).

## Run

Geolocation needs a secure context, so serve it instead of opening the file:

```
python -m http.server 8123
```

Open http://localhost:8123. Without location permission it falls back to Tel Aviv.

Live: https://giamat13.github.io/whenrain

## How it works

1. Radar frames and tiles come from the [RainViewer](https://www.rainviewer.com/api.html) public API (latest frame and the one ~30 min earlier, 3x3 tiles at zoom 7).
2. Cloud motion = the best-matching shift between the two frames (brute-force search on a downsampled grid).
3. For each 5-minute step, the rain value at your position is read from where the clouds currently are, `speed x time` upwind.
4. Steps are grouped into rain / break segments.

## Limits

- Only moves existing clouds; no growth or decay.
- Depends on the RainViewer palette (blue shades = rain); if they change it, update `frame()`.
- Beyond the edge of the loaded radar area, the forecast assumes dry.

## Credits and license

Radar data: RainViewer (check their terms before heavy use). Code: [MIT](LICENSE) © GIAMAT13. Repo: https://github.com/GIAMAT13/whenrain
