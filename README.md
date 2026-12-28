# Earthquakes in Japan Dashboard

An interactive web map of 42 earthquakes (magnitude 4.1 to 6.8) in and around Japan, from September 8 to October 6, 2017, using USGS data.

**[View the live dashboard](https://dvillas509.github.io/Earthquakes-In-Japan/)**

## Features
- Map points sized and colored by magnitude, with a popup on click
- Live count of earthquakes in the current map view
- Three charts that update as you pan and zoom: by magnitude, per day, and cumulative by magnitude
- Click a magnitude bar to filter the map, and use "reset" to clear it

## Analysis

| Magnitude | Earthquakes | Share |
|---|---|---|
| 4.0 to 4.9 | 33 | 79% |
| 5.0 to 5.9 | 6 | 14% |
| 6.0 and above | 3 | 7% |

- **Most events were moderate:** the median magnitude was about 4.7.
- **Most were shallow:** 33 (79%) were less than 70 km deep, 6 were 70 to 300 km, and 3 were deeper than 300 km.
- **Activity was spread out over time:** earthquakes occurred on 22 of the 29 days, with the most on September 10 (5 events).
- **Strongest records:** magnitude 6.8 on September 16, 6.1 on September 20 and 6.0 on October 6.
- **Tsunami flag:** none of the records in this dataset is flagged.

## Limitations
This is a 29-day snapshot of 42 records, so it cannot show long-term patterns or predict future earthquakes. Dates are in UTC.

## Built With
HTML, CSS, JavaScript, Mapbox GL JS, C3.js and D3.js
