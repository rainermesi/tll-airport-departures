# tll-airport-departures

Tracking departures from Tallinn Airport. Data and graphs are updated daily.

## Flights in the terminal

| Hour | 2 Dec | Flights | | 3 Dec | Flights |
| --- | --- | ---: | --- | --- | ---: |
| 04:00 | 2 Dec | 4 | | 3 Dec | 5 |
| 05:00 | 2 Dec | 10 | | 3 Dec | 10 |
| 06:00 | 2 Dec | 8 | | 3 Dec | 9 |
| 07:00 | 2 Dec | 6 | | 3 Dec | 8 |
| 08:00 | 2 Dec | 3 | | 3 Dec | 6 |
| 09:00 | 2 Dec | 5 | | 3 Dec | 6 |
| 10:00 | 2 Dec | 6 | | 3 Dec | 4 |
| 11:00 | 2 Dec | 6 | | 3 Dec | 4 |
| 12:00 | 2 Dec | 5 | | 3 Dec | 8 |
| 13:00 | 2 Dec | 6 | | 3 Dec | 10 |
| 14:00 | 2 Dec | 5 | | 3 Dec | 10 |
| 15:00 | 2 Dec | 6 | | 3 Dec | 8 |
| 16:00 | 2 Dec | 6 | | 3 Dec | 9 |
| 17:00 | 2 Dec | 4 | | 3 Dec | 7 |
| 18:00 | 2 Dec | 3 | | 3 Dec | 5 |
| 19:00 | 2 Dec | 4 | | 3 Dec | 4 |
| 20:00 | 2 Dec | 5 | | 3 Dec | 5 |
| 21:00 | 2 Dec | 3 | | 3 Dec | 4 |
| 22:00 | 2 Dec | 1 | | 3 Dec | 2 |

Each flight is counted in the two hours before it leaves.

## When the terminal is busiest

Averages from 1 Aug 2024 through 2 Dec 2026, 783 days. Weekday and month numbers are the average of that day’s busiest hour.

05:00 is the busiest hour (10.0 flights). 22:00 is the quietest (1.9).
Friday is the busiest weekday (13.1). Saturday is the quietest (10.2).
September is the busiest month (12.7). January is the quietest (10.8).

| Hour | Avg flights | | Weekday | Avg peak | | Month | Avg peak |
| --- | ---: | --- | --- | ---: | --- | --- | ---: |
| 04:00 | 5.6 | | Monday | 12.4 | | January | 10.8 |
| 05:00 | 10.0 | | Tuesday | 11.9 | | February | 11.1 |
| 06:00 | 9.0 | | Wednesday | 11.4 | | March | 11.5 |
| 07:00 | 7.6 | | Thursday | 11.8 | | April | 11.6 |
| 08:00 | 5.1 | | Friday | 13.1 | | May | 11.9 |
| 09:00 | 5.6 | | Saturday | 10.2 | | June | 12.1 |
| 10:00 | 5.9 | | Sunday | 11.4 | | July | 12.1 |
| 11:00 | 5.3 | |  |  | | August | 12.5 |
| 12:00 | 7.4 | |  |  | | September | 12.7 |
| 13:00 | 8.2 | |  |  | | October | 12.1 |
| 14:00 | 8.8 | |  |  | | November | 11.0 |
| 15:00 | 8.7 | |  |  | | December | 11.0 |
| 16:00 | 9.3 | |  |  | |  |  |
| 17:00 | 6.9 | |  |  | |  |  |
| 18:00 | 6.1 | |  |  | |  |  |
| 19:00 | 5.1 | |  |  | |  |  |
| 20:00 | 5.0 | |  |  | |  |  |
| 21:00 | 4.3 | |  |  | |  |  |
| 22:00 | 1.9 | |  |  | |  |  |

## Trend of Daily Departures

Last 90 days. One bar per day.

```mermaid
---
xyChart:
    xAxis:
      labelFontSize: 8
---
xychart-beta
    title "Departures by day"
    x-axis ["27.08", " ", " ", " ", " ", " ", " ", "03.09", " ", " ", " ", " ", " ", " ", "10.09", " ", " ", " ", " ", " ", " ", "17.09", " ", " ", " ", " ", " ", " ", "24.09", " ", " ", " ", " ", " ", " ", "01.10", " ", " ", " ", " ", " ", " ", "08.10", " ", " ", " ", " ", " ", " ", "15.10", " ", " ", " ", " ", " ", " ", "22.10", " ", " ", " ", " ", " ", " ", "30.10", " ", " ", " ", " ", " ", " ", "07.11", " ", " ", " ", " ", " ", " ", "16.11", " ", " ", " ", " ", " ", " ", "26.11", " ", " ", " ", " ", "02.12"]
    y-axis "# departures" 0 --> 69
    bar [33, 32, 34, 52, 54, 45, 54, 49, 62, 42, 56, 57, 48, 53, 52, 61, 44, 54, 56, 47, 51, 52, 59, 43, 52, 55, 46, 51, 53, 57, 40, 48, 54, 42, 46, 52, 54, 40, 48, 50, 36, 45, 46, 53, 35, 49, 50, 34, 46, 52, 58, 44, 55, 56, 46, 48, 52, 57, 46, 50, 46, 51, 27, 49, 49, 50, 44, 20, 43, 24, 45, 47, 38, 20, 23, 41, 22, 37, 24, 41, 21, 30, 46, 23, 29, 31, 49, 47, 33, 37]
```

## Departures by quarter

Full history. Bars are the average departures per day. The line is the average number of destinations per day.

```mermaid
---
config:
  xyChart:
    showDataLabel: true
    xAxis:
      labelFontSize: 12
---
xychart-beta
    title "Departures by quarter"
    x-axis ["2024 Q3", "2024 Q4", "2025 Q1", "2025 Q2", "2025 Q3", "2025 Q4", "2026 Q1", "2026 Q2", "2026 Q3", "2026 Q4"]
    y-axis "per day" 0 --> 58
    bar [51.9, 43.6, 40.5, 49.4, 48.6, 46.7, 44.3, 50.0, 51.4, 41.6]
    line [26.6, 22.5, 21.3, 23.1, 23.1, 22.1, 20.9, 23.4, 24.5, 21.6]
```

## Unique destinations and departures

Departures to each city since 1 Aug 2024. Airports in the same city are counted together. A multi-stop flight is counted once for each city on the title. The rates are averages over that whole span, and a longer bar means more departures.

```
Helsingi                         7031   8.2/day   57.7/wk   250.9/mo  3010.6/yr  ████████████████████████
Stockholm                        3314   3.9/day   27.2/wk   118.3/mo  1419.0/yr  ███████████
Riia                             3181   3.7/day   26.1/wk   113.5/mo  1362.1/yr  ███████████
Varssavi                         2610   3.1/day   21.4/wk    93.1/mo  1117.6/yr  █████████
Frankfurt                        1989   2.3/day   16.3/wk    71.0/mo   851.7/yr  ███████
Kopenhaagen                      1725   2.0/day   14.2/wk    61.6/mo   738.6/yr  ██████
Amsterdam                        1360   1.6/day   11.2/wk    48.5/mo   582.3/yr  █████
Kardla                           1329   1.6/day   10.9/wk    47.4/mo   569.1/yr  █████
London                           1317   1.5/day   10.8/wk    47.0/mo   563.9/yr  ████
Kuressaare                       1302   1.5/day   10.7/wk    46.5/mo   557.5/yr  ████
Vilnius                          1189   1.4/day    9.8/wk    42.4/mo   509.1/yr  ████
Istanbul                          970   1.1/day    8.0/wk    34.6/mo   415.3/yr  ███
Antalya                           817   1.0/day    6.7/wk    29.2/mo   349.8/yr  ███
Munchen                           666   0.8/day    5.5/wk    23.8/mo   285.2/yr  ██
Berliin                           658   0.8/day    5.4/wk    23.5/mo   281.8/yr  ██
Oslo                              620   0.7/day    5.1/wk    22.1/mo   265.5/yr  ██
Pariis                            589   0.7/day    4.8/wk    21.0/mo   252.2/yr  ██
Zurich                            500   0.6/day    4.1/wk    17.8/mo   214.1/yr  ██
Brussel                           468   0.5/day    3.8/wk    16.7/mo   200.4/yr  ██
Milano                            393   0.5/day    3.2/wk    14.0/mo   168.3/yr  █
Barcelona                         390   0.5/day    3.2/wk    13.9/mo   167.0/yr  █
Malaga                            287   0.3/day    2.4/wk    10.2/mo   122.9/yr  █
Sharm El Sheikh                   281   0.3/day    2.3/wk    10.0/mo   120.3/yr  █
Heraklion                         246   0.3/day    2.0/wk     8.8/mo   105.3/yr  █
Dublin                            230   0.3/day    1.9/wk     8.2/mo    98.5/yr  █
Krakow                            227   0.3/day    1.9/wk     8.1/mo    97.2/yr  █
Viin                              198   0.2/day    1.6/wk     7.1/mo    84.8/yr  █
Budapest                          191   0.2/day    1.6/wk     6.8/mo    81.8/yr  █
Hurghada                          190   0.2/day    1.6/wk     6.8/mo    81.4/yr  █
Rooma                             178   0.2/day    1.5/wk     6.4/mo    76.2/yr  █
Praha                             155   0.2/day    1.3/wk     5.5/mo    66.4/yr  █
Nice                              154   0.2/day    1.3/wk     5.5/mo    65.9/yr  █
Tenerife                          136   0.2/day    1.1/wk     4.9/mo    58.2/yr  █
Gdansk                            134   0.2/day    1.1/wk     4.8/mo    57.4/yr  █
Tirana                            119   0.1/day    1.0/wk     4.2/mo    51.0/yr  █
Rhodos                            119   0.1/day    1.0/wk     4.2/mo    51.0/yr  █
Tivat                             115   0.1/day    0.9/wk     4.1/mo    49.2/yr  █
Billund                           114   0.1/day    0.9/wk     4.1/mo    48.8/yr  █
Burgas                            104   0.1/day    0.9/wk     3.7/mo    44.5/yr  █
Split                              98   0.1/day    0.8/wk     3.5/mo    42.0/yr  █
Veneetsia                          97   0.1/day    0.8/wk     3.5/mo    41.5/yr  █
Malta                              78   0.1/day    0.6/wk     2.8/mo    33.4/yr  █
Veneetsia-Treviso                  67   0.1/day    0.5/wk     2.4/mo    28.7/yr  █
Paphos                             66   0.1/day    0.5/wk     2.4/mo    28.3/yr  █
Palma De Mallorca                  65   0.1/day    0.5/wk     2.3/mo    27.8/yr  █
Gran Canaria                       60   0.1/day    0.5/wk     2.1/mo    25.7/yr  █
Dusseldorf                         56   0.1/day    0.5/wk     2.0/mo    24.0/yr  █
Hamburg                            47   0.1/day    0.4/wk     1.7/mo    20.1/yr  █
Funchal                            38   0.0/day    0.3/wk     1.4/mo    16.3/yr  █
Tampere                            38   0.0/day    0.3/wk     1.4/mo    16.3/yr  █
Enfidha                            35   0.0/day    0.3/wk     1.2/mo    15.0/yr  █
Salzburg                           27   0.0/day    0.2/wk     1.0/mo    11.6/yr  █
Genf                               26   0.0/day    0.2/wk     0.9/mo    11.1/yr  █
Dubrovnik                          21   0.0/day    0.2/wk     0.7/mo     9.0/yr  █
Kittila                            21   0.0/day    0.2/wk     0.7/mo     9.0/yr  █
Reykjavik                          20   0.0/day    0.2/wk     0.7/mo     8.6/yr  █
Ateena                             16   0.0/day    0.1/wk     0.6/mo     6.9/yr  █
Larnaca                            16   0.0/day    0.1/wk     0.6/mo     6.9/yr  █
Bodrum                             16   0.0/day    0.1/wk     0.6/mo     6.9/yr  █
Lamezia                            14   0.0/day    0.1/wk     0.5/mo     6.0/yr  █
Manchester                         13   0.0/day    0.1/wk     0.5/mo     5.6/yr  █
Edinburgh                          11   0.0/day    0.1/wk     0.4/mo     4.7/yr  █
Birmingham                         11   0.0/day    0.1/wk     0.4/mo     4.7/yr  █
Madriid                            10   0.0/day    0.1/wk     0.4/mo     4.3/yr  █
Catania                             5   0.0/day    0.0/wk     0.2/mo     2.1/yr  █
Faro                                5   0.0/day    0.0/wk     0.2/mo     2.1/yr  █
Visby                               4   0.0/day    0.0/wk     0.1/mo     1.7/yr  █
Kerkira                             4   0.0/day    0.0/wk     0.1/mo     1.7/yr  █
Goteborg                            3   0.0/day    0.0/wk     0.1/mo     1.3/yr  █
Trieste                             2   0.0/day    0.0/wk     0.1/mo     0.9/yr  █
Tromso                              2   0.0/day    0.0/wk     0.1/mo     0.9/yr  █
Linz                                2   0.0/day    0.0/wk     0.1/mo     0.9/yr  █
Leon                                2   0.0/day    0.0/wk     0.1/mo     0.9/yr  █
Bratislava                          2   0.0/day    0.0/wk     0.1/mo     0.9/yr  █
Istres Le Tube Istres Air Base      2   0.0/day    0.0/wk     0.1/mo     0.9/yr  █
Cagliari                            2   0.0/day    0.0/wk     0.1/mo     0.9/yr  █
Leeds Bradford                      2   0.0/day    0.0/wk     0.1/mo     0.9/yr  █
Tel Aviv                            2   0.0/day    0.0/wk     0.1/mo     0.9/yr  █
Szczecin-Goleniow Solidarnosc       1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Katowice                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Bucharest                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Tbilisi                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
La Rioja                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Pardubice                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Bern                                1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Pamplona                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Brno                                1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Sofia                               1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Liverpool                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Verona                              1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kalamata                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Pisa                                1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Akureyri                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Debrecen                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
RAF Brize Norton                    1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
RzeszowJasionka                     1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Trondheim                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Luxembourg                          1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Fort Worth                          1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Malmo                               1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kosice                              1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Craiova                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Farnborough                         1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Bahrain                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Hambantota                          1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
```
