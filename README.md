# whenrain

Short-term rain forecast in the browser, for any city worldwide. It shows the next break and the next rain for the next 3 hours, plus which way the clouds are moving.

Single static file, no build, no dependencies: [index.html](index.html).

## Run

Geolocation needs a secure context, so serve it instead of opening the file:

```
python -m http.server 8123
```

Open http://localhost:8123. Without location permission, search for a city.

Live: https://giamat13.github.io/whenrain

## How it works

1. Radar ([RainViewer](https://www.rainviewer.com/api.html)): the latest frame and the one ~30 min earlier. The best-matching shift gives cloud direction and speed; the radar is read "upwind" of you for each 5-minute step of the first hour.
2. Model ([Open-Meteo](https://open-meteo.com/), no key): rain per 15 min. In the first hour rain needs radar and model to agree; after that the model alone decides.
3. If the hourly weather code says showers or thunderstorm, the page says "Showers around".
4. Steps are grouped into rain / break segments.

## Limits

- After the first hour the forecast is model-only and cannot time short breaks.
- Radar echoes are not always rain on the ground; the model must agree.
- Outside central Europe and North America the data is interpolated from hourly values, so short breaks can be missed.
- The 0.4 mm threshold was tuned on a few real cases only.


## Credits and license

Data: Open-Meteo (check their terms before heavy use). Code: [MIT](LICENSE) © GIAMAT13. Repo: https://github.com/GIAMAT13/whenrain
