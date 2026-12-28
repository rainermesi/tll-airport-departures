# tll-airport-departures

Tracking departures from Tallinn Airport. Data and graphs are updated daily.

## Flights in the terminal

| Hour | 28 Dec | Flights | | 29 Dec | Flights |
| --- | --- | ---: | --- | --- | ---: |
| 04:00 | 28 Dec | 6 | | 29 Dec | 7 |
| 05:00 | 28 Dec | 7 | | 29 Dec | 11 |
| 06:00 | 28 Dec | 7 | | 29 Dec | 10 |
| 07:00 | 28 Dec | 7 | | 29 Dec | 11 |
| 08:00 | 28 Dec | 6 | | 29 Dec | 8 |
| 09:00 | 28 Dec | 6 | | 29 Dec | 10 |
| 10:00 | 28 Dec | 6 | | 29 Dec | 9 |
| 11:00 | 28 Dec | 9 | | 29 Dec | 9 |
| 12:00 | 28 Dec | 13 | | 29 Dec | 10 |
| 13:00 | 28 Dec | 13 | | 29 Dec | 10 |
| 14:00 | 28 Dec | 12 | | 29 Dec | 9 |
| 15:00 | 28 Dec | 10 | | 29 Dec | 8 |
| 16:00 | 28 Dec | 11 | | 29 Dec | 9 |
| 17:00 | 28 Dec | 7 | | 29 Dec | 8 |
| 18:00 | 28 Dec | 3 | | 29 Dec | 5 |
| 19:00 | 28 Dec | 5 | | 29 Dec | 4 |
| 20:00 | 28 Dec | 6 | | 29 Dec | 4 |
| 21:00 | 28 Dec | 7 | | 29 Dec | 6 |
| 22:00 | 28 Dec | 3 | | 29 Dec | 3 |

Each flight is counted in the two hours before it leaves.

## When the terminal is busiest

Averages from 1 Aug 2024 through 28 Dec 2026, 803 days. Weekday and month numbers are the average of that day’s busiest hour.

05:00 is the busiest hour (9.9 flights). 22:00 is the quietest (1.9).
Friday is the busiest weekday (13.1). Saturday is the quietest (10.2).
September is the busiest month (12.7). January is the quietest (10.8).

| Hour | Avg flights | | Weekday | Avg peak | | Month | Avg peak |
| --- | ---: | --- | --- | ---: | --- | --- | ---: |
| 04:00 | 5.5 | | Monday | 12.4 | | January | 10.8 |
| 05:00 | 9.9 | | Tuesday | 11.9 | | February | 11.1 |
| 06:00 | 8.9 | | Wednesday | 11.3 | | March | 11.5 |
| 07:00 | 7.6 | | Thursday | 11.7 | | April | 11.6 |
| 08:00 | 5.1 | | Friday | 13.1 | | May | 11.9 |
| 09:00 | 5.6 | | Saturday | 10.2 | | June | 12.1 |
| 10:00 | 5.9 | | Sunday | 11.4 | | July | 12.1 |
| 11:00 | 5.3 | |  |  | | August | 12.5 |
| 12:00 | 7.4 | |  |  | | September | 12.7 |
| 13:00 | 8.2 | |  |  | | October | 12.1 |
| 14:00 | 8.8 | |  |  | | November | 11.0 |
| 15:00 | 8.7 | |  |  | | December | 10.8 |
| 16:00 | 9.2 | |  |  | |  |  |
| 17:00 | 6.9 | |  |  | |  |  |
| 18:00 | 6.0 | |  |  | |  |  |
| 19:00 | 5.0 | |  |  | |  |  |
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
    x-axis ["16.09", " ", " ", " ", " ", " ", " ", "23.09", " ", " ", " ", " ", " ", " ", "30.09", " ", " ", " ", " ", " ", " ", "07.10", " ", " ", " ", " ", " ", " ", "14.10", " ", " ", " ", " ", " ", " ", "21.10", " ", " ", " ", " ", " ", " ", "29.10", " ", " ", " ", " ", " ", " ", "06.11", " ", " ", " ", " ", " ", " ", "15.11", " ", " ", " ", " ", " ", " ", "25.11", " ", " ", " ", " ", " ", " ", "03.12", " ", " ", " ", " ", " ", " ", "15.12", " ", " ", " ", " ", " ", " ", "23.12", " ", " ", " ", " ", "28.12"]
    y-axis "# departures" 0 --> 65
    bar [51, 52, 59, 43, 52, 55, 46, 51, 53, 57, 40, 48, 54, 42, 46, 52, 54, 40, 48, 50, 36, 45, 46, 53, 35, 49, 50, 34, 46, 52, 58, 44, 55, 56, 46, 48, 52, 57, 46, 50, 46, 51, 27, 49, 49, 50, 44, 20, 43, 24, 45, 47, 38, 20, 23, 41, 22, 37, 24, 41, 21, 30, 46, 23, 29, 31, 49, 47, 33, 37, 48, 50, 38, 41, 43, 36, 45, 36, 39, 38, 58, 57, 48, 32, 21, 24, 19, 40, 19, 36]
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
    bar [51.9, 43.6, 40.5, 49.4, 48.6, 46.7, 44.3, 50.0, 51.4, 40.8]
    line [26.6, 22.5, 21.3, 23.1, 23.1, 22.1, 20.9, 23.4, 24.5, 21.3]
```

## Unique destinations and departures

Departures to each city since 1 Aug 2024. Airports in the same city are counted together. A multi-stop flight is counted once for each city on the title. The rates are averages over that whole span, and a longer bar means more departures.

```
Helsingi                         7184   8.2/day   57.2/wk   248.8/mo  2985.2/yr  ████████████████████████
Stockholm                        3365   3.8/day   26.8/wk   116.5/mo  1398.3/yr  ███████████
Riia                             3242   3.7/day   25.8/wk   112.3/mo  1347.1/yr  ███████████
Varssavi                         2669   3.0/day   21.3/wk    92.4/mo  1109.0/yr  █████████
Frankfurt                        2027   2.3/day   16.1/wk    70.2/mo   842.3/yr  ███████
Kopenhaagen                      1773   2.0/day   14.1/wk    61.4/mo   736.7/yr  ██████
Amsterdam                        1383   1.6/day   11.0/wk    47.9/mo   574.7/yr  █████
Kardla                           1360   1.5/day   10.8/wk    47.1/mo   565.1/yr  █████
London                           1340   1.5/day   10.7/wk    46.4/mo   556.8/yr  ████
Kuressaare                       1334   1.5/day   10.6/wk    46.2/mo   554.3/yr  ████
Vilnius                          1219   1.4/day    9.7/wk    42.2/mo   506.5/yr  ████
Istanbul                          995   1.1/day    7.9/wk    34.5/mo   413.5/yr  ███
Antalya                           827   0.9/day    6.6/wk    28.6/mo   343.6/yr  ███
Munchen                           672   0.8/day    5.4/wk    23.3/mo   279.2/yr  ██
Berliin                           658   0.7/day    5.2/wk    22.8/mo   273.4/yr  ██
Oslo                              630   0.7/day    5.0/wk    21.8/mo   261.8/yr  ██
Pariis                            599   0.7/day    4.8/wk    20.7/mo   248.9/yr  ██
Zurich                            505   0.6/day    4.0/wk    17.5/mo   209.8/yr  ██
Brussel                           479   0.5/day    3.8/wk    16.6/mo   199.0/yr  ██
Milano                            398   0.5/day    3.2/wk    13.8/mo   165.4/yr  █
Barcelona                         397   0.5/day    3.2/wk    13.7/mo   165.0/yr  █
Sharm El Sheikh                   297   0.3/day    2.4/wk    10.3/mo   123.4/yr  █
Malaga                            292   0.3/day    2.3/wk    10.1/mo   121.3/yr  █
Heraklion                         246   0.3/day    2.0/wk     8.5/mo   102.2/yr  █
Krakow                            243   0.3/day    1.9/wk     8.4/mo   101.0/yr  █
Dublin                            242   0.3/day    1.9/wk     8.4/mo   100.6/yr  █
Budapest                          206   0.2/day    1.6/wk     7.1/mo    85.6/yr  █
Viin                              200   0.2/day    1.6/wk     6.9/mo    83.1/yr  █
Hurghada                          200   0.2/day    1.6/wk     6.9/mo    83.1/yr  █
Rooma                             183   0.2/day    1.5/wk     6.3/mo    76.0/yr  █
Praha                             155   0.2/day    1.2/wk     5.4/mo    64.4/yr  █
Nice                              154   0.2/day    1.2/wk     5.3/mo    64.0/yr  █
Tenerife                          143   0.2/day    1.1/wk     5.0/mo    59.4/yr  █
Gdansk                            138   0.2/day    1.1/wk     4.8/mo    57.3/yr  █
Rhodos                            119   0.1/day    0.9/wk     4.1/mo    49.4/yr  █
Tirana                            119   0.1/day    0.9/wk     4.1/mo    49.4/yr  █
Tivat                             115   0.1/day    0.9/wk     4.0/mo    47.8/yr  █
Billund                           114   0.1/day    0.9/wk     3.9/mo    47.4/yr  █
Veneetsia                         105   0.1/day    0.8/wk     3.6/mo    43.6/yr  █
Burgas                            104   0.1/day    0.8/wk     3.6/mo    43.2/yr  █
Split                              98   0.1/day    0.8/wk     3.4/mo    40.7/yr  █
Malta                              78   0.1/day    0.6/wk     2.7/mo    32.4/yr  █
Veneetsia-Treviso                  67   0.1/day    0.5/wk     2.3/mo    27.8/yr  █
Paphos                             66   0.1/day    0.5/wk     2.3/mo    27.4/yr  █
Palma De Mallorca                  65   0.1/day    0.5/wk     2.3/mo    27.0/yr  █
Dusseldorf                         60   0.1/day    0.5/wk     2.1/mo    24.9/yr  █
Gran Canaria                       60   0.1/day    0.5/wk     2.1/mo    24.9/yr  █
Hamburg                            47   0.1/day    0.4/wk     1.6/mo    19.5/yr  █
Funchal                            39   0.0/day    0.3/wk     1.4/mo    16.2/yr  █
Tampere                            38   0.0/day    0.3/wk     1.3/mo    15.8/yr  █
Enfidha                            35   0.0/day    0.3/wk     1.2/mo    14.5/yr  █
Salzburg                           28   0.0/day    0.2/wk     1.0/mo    11.6/yr  █
Genf                               28   0.0/day    0.2/wk     1.0/mo    11.6/yr  █
Kittila                            21   0.0/day    0.2/wk     0.7/mo     8.7/yr  █
Dubrovnik                          21   0.0/day    0.2/wk     0.7/mo     8.7/yr  █
Reykjavik                          20   0.0/day    0.2/wk     0.7/mo     8.3/yr  █
Manchester                         19   0.0/day    0.2/wk     0.7/mo     7.9/yr  █
Edinburgh                          18   0.0/day    0.1/wk     0.6/mo     7.5/yr  █
Ateena                             16   0.0/day    0.1/wk     0.6/mo     6.6/yr  █
Larnaca                            16   0.0/day    0.1/wk     0.6/mo     6.6/yr  █
Bodrum                             16   0.0/day    0.1/wk     0.6/mo     6.6/yr  █
Lamezia                            14   0.0/day    0.1/wk     0.5/mo     5.8/yr  █
Birmingham                         14   0.0/day    0.1/wk     0.5/mo     5.8/yr  █
Madriid                            10   0.0/day    0.1/wk     0.3/mo     4.2/yr  █
Leeds Bradford                      6   0.0/day    0.0/wk     0.2/mo     2.5/yr  █
Faro                                5   0.0/day    0.0/wk     0.2/mo     2.1/yr  █
Catania                             5   0.0/day    0.0/wk     0.2/mo     2.1/yr  █
Kerkira                             4   0.0/day    0.0/wk     0.1/mo     1.7/yr  █
Visby                               4   0.0/day    0.0/wk     0.1/mo     1.7/yr  █
Goteborg                            3   0.0/day    0.0/wk     0.1/mo     1.2/yr  █
Leon                                2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Tel Aviv                            2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Istres Le Tube Istres Air Base      2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Tromso                              2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Trieste                             2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Bratislava                          2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Cagliari                            2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Linz                                2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Bern                                1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Brno                                1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Pisa                                1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Farnborough                         1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Fort Worth                          1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Debrecen                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kosice                              1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Bucharest                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kuusamo                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Pamplona                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Tbilisi                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Luxembourg                          1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Trondheim                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Bahrain                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Hambantota                          1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Verona                              1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Katowice                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Liverpool                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
RzeszowJasionka                     1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Pardubice                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Szczecin-Goleniow Solidarnosc       1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Akureyri                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Sofia                               1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
RAF Brize Norton                    1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kalamata                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Malmo                               1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
La Rioja                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Craiova                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kaunas                              1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
```
