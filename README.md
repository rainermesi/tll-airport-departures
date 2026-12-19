# tll-airport-departures

Tracking departures from Tallinn Airport. Data and graphs are updated daily.

## Flights in the terminal

| Hour | 19 Dec | Flights | | 20 Dec | Flights |
| --- | --- | ---: | --- | --- | ---: |
| 04:00 | 19 Dec | 7 | | 20 Dec | 8 |
| 05:00 | 19 Dec | 13 | | 20 Dec | 10 |
| 06:00 | 19 Dec | 13 | | 20 Dec | 9 |
| 07:00 | 19 Dec | 13 | | 20 Dec | 8 |
| 08:00 | 19 Dec | 9 | | 20 Dec | 9 |
| 09:00 | 19 Dec | 9 | | 20 Dec | 9 |
| 10:00 | 19 Dec | 10 | | 20 Dec | 8 |
| 11:00 | 19 Dec | 12 | | 20 Dec | 9 |
| 12:00 | 19 Dec | 14 | | 20 Dec | 12 |
| 13:00 | 19 Dec | 13 | | 20 Dec | 13 |
| 14:00 | 19 Dec | 11 | | 20 Dec | 10 |
| 15:00 | 19 Dec | 9 | | 20 Dec | 10 |
| 16:00 | 19 Dec | 8 | | 20 Dec | 9 |
| 17:00 | 19 Dec | 6 | | 20 Dec | 7 |
| 18:00 | 19 Dec | 4 | | 20 Dec | 4 |
| 19:00 | 19 Dec | 5 | | 20 Dec | 6 |
| 20:00 | 19 Dec | 5 | | 20 Dec | 7 |
| 21:00 | 19 Dec | 5 | | 20 Dec | 6 |
| 22:00 | 19 Dec | 2 | | 20 Dec | 2 |

Each flight is counted in the two hours before it leaves.

## When the terminal is busiest

Averages from 1 Aug 2024 through 19 Dec 2026, 795 days. Weekday and month numbers are the average of that day’s busiest hour.

05:00 is the busiest hour (10.0 flights). 22:00 is the quietest (1.9).
Friday is the busiest weekday (13.1). Saturday is the quietest (10.2).
September is the busiest month (12.7). January is the quietest (10.8).

| Hour | Avg flights | | Weekday | Avg peak | | Month | Avg peak |
| --- | ---: | --- | --- | ---: | --- | --- | ---: |
| 04:00 | 5.5 | | Monday | 12.4 | | January | 10.8 |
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
| 16:00 | 9.2 | |  |  | |  |  |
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
    x-axis ["08.09", " ", " ", " ", " ", " ", " ", "15.09", " ", " ", " ", " ", " ", " ", "22.09", " ", " ", " ", " ", " ", " ", "29.09", " ", " ", " ", " ", " ", " ", "06.10", " ", " ", " ", " ", " ", " ", "13.10", " ", " ", " ", " ", " ", " ", "20.10", " ", " ", " ", " ", " ", " ", "28.10", " ", " ", " ", " ", " ", " ", "05.11", " ", " ", " ", " ", " ", " ", "14.11", " ", " ", " ", " ", " ", " ", "24.11", " ", " ", " ", " ", " ", " ", "02.12", " ", " ", " ", " ", " ", " ", "13.12", " ", " ", " ", " ", "19.12"]
    y-axis "# departures" 0 --> 68
    bar [48, 53, 52, 61, 44, 54, 56, 47, 51, 52, 59, 43, 52, 55, 46, 51, 53, 57, 40, 48, 54, 42, 46, 52, 54, 40, 48, 50, 36, 45, 46, 53, 35, 49, 50, 34, 46, 52, 58, 44, 55, 56, 46, 48, 52, 57, 46, 50, 46, 51, 27, 49, 49, 50, 44, 20, 43, 24, 45, 47, 38, 20, 23, 41, 22, 37, 24, 41, 21, 30, 46, 23, 29, 31, 49, 47, 33, 37, 48, 50, 38, 41, 43, 36, 45, 36, 39, 38, 58, 57]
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
    bar [51.9, 43.6, 40.5, 49.4, 48.6, 46.7, 44.3, 50.0, 51.4, 42.1]
    line [26.6, 22.5, 21.3, 23.1, 23.1, 22.1, 20.9, 23.4, 24.5, 21.6]
```

## Unique destinations and departures

Departures to each city since 1 Aug 2024. Airports in the same city are counted together. A multi-stop flight is counted once for each city on the title. The rates are averages over that whole span, and a longer bar means more departures.

```
Helsingi                         7138   8.2/day   57.4/wk   249.7/mo  2996.7/yr  ████████████████████████
Stockholm                        3351   3.9/day   27.0/wk   117.2/mo  1406.8/yr  ███████████
Riia                             3225   3.7/day   25.9/wk   112.8/mo  1353.9/yr  ███████████
Varssavi                         2650   3.0/day   21.3/wk    92.7/mo  1112.5/yr  █████████
Frankfurt                        2014   2.3/day   16.2/wk    70.5/mo   845.5/yr  ███████
Kopenhaagen                      1761   2.0/day   14.2/wk    61.6/mo   739.3/yr  ██████
Amsterdam                        1377   1.6/day   11.1/wk    48.2/mo   578.1/yr  █████
Kardla                           1351   1.6/day   10.9/wk    47.3/mo   567.2/yr  █████
London                           1332   1.5/day   10.7/wk    46.6/mo   559.2/yr  ████
Kuressaare                       1324   1.5/day   10.7/wk    46.3/mo   555.9/yr  ████
Vilnius                          1211   1.4/day    9.7/wk    42.4/mo   508.4/yr  ████
Istanbul                          985   1.1/day    7.9/wk    34.5/mo   413.5/yr  ███
Antalya                           821   0.9/day    6.6/wk    28.7/mo   344.7/yr  ███
Munchen                           670   0.8/day    5.4/wk    23.4/mo   281.3/yr  ██
Berliin                           658   0.8/day    5.3/wk    23.0/mo   276.2/yr  ██
Oslo                              627   0.7/day    5.0/wk    21.9/mo   263.2/yr  ██
Pariis                            594   0.7/day    4.8/wk    20.8/mo   249.4/yr  ██
Zurich                            504   0.6/day    4.1/wk    17.6/mo   211.6/yr  ██
Brussel                           475   0.5/day    3.8/wk    16.6/mo   199.4/yr  ██
Milano                            395   0.5/day    3.2/wk    13.8/mo   165.8/yr  █
Barcelona                         393   0.5/day    3.2/wk    13.7/mo   165.0/yr  █
Sharm El Sheikh                   294   0.3/day    2.4/wk    10.3/mo   123.4/yr  █
Malaga                            290   0.3/day    2.3/wk    10.1/mo   121.7/yr  █
Heraklion                         246   0.3/day    2.0/wk     8.6/mo   103.3/yr  █
Dublin                            236   0.3/day    1.9/wk     8.3/mo    99.1/yr  █
Krakow                            236   0.3/day    1.9/wk     8.3/mo    99.1/yr  █
Viin                              200   0.2/day    1.6/wk     7.0/mo    84.0/yr  █
Budapest                          200   0.2/day    1.6/wk     7.0/mo    84.0/yr  █
Hurghada                          200   0.2/day    1.6/wk     7.0/mo    84.0/yr  █
Rooma                             183   0.2/day    1.5/wk     6.4/mo    76.8/yr  █
Praha                             155   0.2/day    1.2/wk     5.4/mo    65.1/yr  █
Nice                              154   0.2/day    1.2/wk     5.4/mo    64.7/yr  █
Tenerife                          143   0.2/day    1.2/wk     5.0/mo    60.0/yr  █
Gdansk                            137   0.2/day    1.1/wk     4.8/mo    57.5/yr  █
Tirana                            119   0.1/day    1.0/wk     4.2/mo    50.0/yr  █
Rhodos                            119   0.1/day    1.0/wk     4.2/mo    50.0/yr  █
Tivat                             115   0.1/day    0.9/wk     4.0/mo    48.3/yr  █
Billund                           114   0.1/day    0.9/wk     4.0/mo    47.9/yr  █
Burgas                            104   0.1/day    0.8/wk     3.6/mo    43.7/yr  █
Veneetsia                         101   0.1/day    0.8/wk     3.5/mo    42.4/yr  █
Split                              98   0.1/day    0.8/wk     3.4/mo    41.1/yr  █
Malta                              78   0.1/day    0.6/wk     2.7/mo    32.7/yr  █
Veneetsia-Treviso                  67   0.1/day    0.5/wk     2.3/mo    28.1/yr  █
Paphos                             66   0.1/day    0.5/wk     2.3/mo    27.7/yr  █
Palma De Mallorca                  65   0.1/day    0.5/wk     2.3/mo    27.3/yr  █
Gran Canaria                       60   0.1/day    0.5/wk     2.1/mo    25.2/yr  █
Dusseldorf                         58   0.1/day    0.5/wk     2.0/mo    24.3/yr  █
Hamburg                            47   0.1/day    0.4/wk     1.6/mo    19.7/yr  █
Tampere                            38   0.0/day    0.3/wk     1.3/mo    16.0/yr  █
Funchal                            38   0.0/day    0.3/wk     1.3/mo    16.0/yr  █
Enfidha                            35   0.0/day    0.3/wk     1.2/mo    14.7/yr  █
Salzburg                           27   0.0/day    0.2/wk     0.9/mo    11.3/yr  █
Genf                               26   0.0/day    0.2/wk     0.9/mo    10.9/yr  █
Dubrovnik                          21   0.0/day    0.2/wk     0.7/mo     8.8/yr  █
Kittila                            21   0.0/day    0.2/wk     0.7/mo     8.8/yr  █
Reykjavik                          20   0.0/day    0.2/wk     0.7/mo     8.4/yr  █
Manchester                         17   0.0/day    0.1/wk     0.6/mo     7.1/yr  █
Bodrum                             16   0.0/day    0.1/wk     0.6/mo     6.7/yr  █
Ateena                             16   0.0/day    0.1/wk     0.6/mo     6.7/yr  █
Larnaca                            16   0.0/day    0.1/wk     0.6/mo     6.7/yr  █
Edinburgh                          16   0.0/day    0.1/wk     0.6/mo     6.7/yr  █
Lamezia                            14   0.0/day    0.1/wk     0.5/mo     5.9/yr  █
Birmingham                         14   0.0/day    0.1/wk     0.5/mo     5.9/yr  █
Madriid                            10   0.0/day    0.1/wk     0.3/mo     4.2/yr  █
Leeds Bradford                      6   0.0/day    0.0/wk     0.2/mo     2.5/yr  █
Catania                             5   0.0/day    0.0/wk     0.2/mo     2.1/yr  █
Faro                                5   0.0/day    0.0/wk     0.2/mo     2.1/yr  █
Kerkira                             4   0.0/day    0.0/wk     0.1/mo     1.7/yr  █
Visby                               4   0.0/day    0.0/wk     0.1/mo     1.7/yr  █
Goteborg                            3   0.0/day    0.0/wk     0.1/mo     1.3/yr  █
Tromso                              2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Trieste                             2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Bratislava                          2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Linz                                2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Leon                                2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Cagliari                            2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Istres Le Tube Istres Air Base      2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Tel Aviv                            2   0.0/day    0.0/wk     0.1/mo     0.8/yr  █
Bucharest                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Szczecin-Goleniow Solidarnosc       1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Katowice                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Pardubice                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
La Rioja                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kuusamo                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Tbilisi                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Bern                                1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Debrecen                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Pamplona                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Brno                                1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Sofia                               1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Liverpool                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Verona                              1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kalamata                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Pisa                                1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Akureyri                            1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
RAF Brize Norton                    1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Trondheim                           1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Luxembourg                          1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
RzeszowJasionka                     1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Fort Worth                          1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Malmo                               1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kosice                              1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Craiova                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Kaunas                              1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Farnborough                         1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Bahrain                             1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
Hambantota                          1   0.0/day    0.0/wk     0.0/mo     0.4/yr  █
```
