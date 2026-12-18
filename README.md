# Hardloopweer

**[Nederlandstalige README: klik hier](#nederlands)**

## English

A simple web app for runners who want to quickly check whether the weather is good for a run.

Select dew point to see the temperature and dew point charts. Wind, UV and air quality each open their own detail panel. The blue line marks the current time interval when it falls within the chart.

### Why I built it

I’m a runner. Before a long run, especially while training for a marathon, I used to check the forecast, UV and rain on several sites. Hardloopweer puts it all in one place. I started with the Netherlands and later added other locations.

## What does it do?

At a glance you get:

- Temperature, feels-like temperature, wind, dew point and air quality
- Running advice and warnings based on local conditions
- Clothing recommendations tailored to the conditions
- UV index with a day chart and real-time RIVM measurements (Netherlands)
- Temperature and dew point for the next 12 hours, plus a rain chart when precipitation is expected
- Rain radar via Buienradar in the Netherlands and RainViewer elsewhere (recent radar history, not a forecast)
- Official weather warnings via MeteoAlarm (Europe) and NWS (US)
- City search with autocomplete, or use your current location

## Tech

Plain HTML/CSS/JS — no build tool, no framework.

| What | Source |
|---|---|
| Weather data & geocoding | [Open-Meteo](https://open-meteo.com) (free, no API key) |
| Reverse geocoding | [Nominatim](https://nominatim.org) (OpenStreetMap) |
| UV measurements (NL) | [RIVM Zonkrachtwijzer](https://www.rivm.nl/zonkracht) |
| Weather warnings Europe | [MeteoAlarm via MET.no](https://api.met.no) |
| Weather warnings US | [NWS](https://www.weather.gov/documentation/services-web-api) |
| Rain radar | [Buienradar](https://www.buienradar.nl) |
| International rain radar | [RainViewer](https://www.rainviewer.com/api.html) |
| Charts | [ApexCharts](https://apexcharts.com) for temperature, dew point, wind and rain, [Chart.js](https://www.chartjs.org) for UV |
| Weather icons | [Meteocons](https://github.com/basmilius/weather-icons) |

## Live

[Open the app in English](https://hardloopweer.olaflemmers.nl/?lang=en) · [Open in Dutch](https://hardloopweer.olaflemmers.nl/?lang=nl)

## License

MIT — see [LICENSE](LICENSE).

## Nederlands

Hardloopweer laat in één oogopslag zien of het prettig weer is om te gaan hardlopen. Je ziet onder meer temperatuur, gevoelstemperatuur, wind, dauwpunt, luchtkwaliteit, UV en regen, met kledingadvies en actuele waarschuwingen waar beschikbaar. De kaart toont Buienradar in Nederland en recente RainViewer-radarbeelden elders. Die beelden tonen het verleden, geen neerslagvoorspelling.

[Open de app in het Nederlands](https://hardloopweer.olaflemmers.nl/?lang=nl) · [Bekijk de Engelse versie](https://hardloopweer.olaflemmers.nl/?lang=en)

Tik op **Dauwpunt** voor de temperatuur en het dauwpunt in de komende 12 uur. Wind, UV en luchtkwaliteit hebben elk een eigen detailvenster. De blauwe lijn markeert het huidige tijdvak als dat binnen de grafiek valt. De regengrafiek verschijnt alleen als er neerslag wordt verwacht.

### Waarom ik dit maakte

Ik loop zelf hard. Zeker tijdens marathontraining wil ik voor een lange duurloop weten of ik regen of felle zon kan verwachten. Daarvoor keek ik steeds op verschillende sites. Hardloopweer brengt dat in één overzicht. Het is vooral op Nederland gericht, maar werkt ook op andere plekken.

De app is gebouwd met HTML, CSS en JavaScript. Weergegevens komen onder meer van Open-Meteo; voor Nederlandse locaties worden aanvullende bronnen zoals RIVM en Buienradar gebruikt. De code valt onder de [MIT-licentie](LICENSE).
