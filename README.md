# tll-airport-departures

Tracking departures from Tallinn Airport. Data and graphs are updated daily.

## Flights in the terminal

| Hour | 1 Jan | Flights | | 2 Jan | Flights |
| --- | --- | ---: | --- | --- | ---: |
| 04:00 | 1 Jan | 3 | | 2 Jan | 3 |
| 05:00 | 1 Jan | 6 | | 2 Jan | 6 |
| 06:00 | 1 Jan | 6 | | 2 Jan | 6 |
| 07:00 | 1 Jan | 8 | | 2 Jan | 8 |
| 08:00 | 1 Jan | 6 | | 2 Jan | 6 |
| 09:00 | 1 Jan | 5 | | 2 Jan | 5 |
| 10:00 | 1 Jan | 4 | | 2 Jan | 4 |
| 11:00 | 1 Jan | 4 | | 2 Jan | 4 |
| 12:00 | 1 Jan | 5 | | 2 Jan | 5 |
| 13:00 | 1 Jan | 8 | | 2 Jan | 8 |
| 14:00 | 1 Jan | 8 | | 2 Jan | 7 |
| 15:00 | 1 Jan | 9 | | 2 Jan | 8 |
| 16:00 | 1 Jan | 9 | | 2 Jan | 7 |
| 17:00 | 1 Jan | 7 | | 2 Jan | 5 |
| 18:00 | 1 Jan | 4 | | 2 Jan | 2 |
| 19:00 | 1 Jan | 4 | | 2 Jan | 2 |
| 20:00 | 1 Jan | 5 | | 2 Jan | 3 |
| 21:00 | 1 Jan | 7 | | 2 Jan | 4 |
| 22:00 | 1 Jan | 4 | | 2 Jan | 2 |

Each flight is counted in the two hours before it leaves.

## When the terminal is busiest

Averages from 1 Aug 2024 through 1 Jan 2027, 806 days. Weekday and month numbers are the average of that day’s busiest hour.

05:00 is the busiest hour (9.9 flights). 22:00 is the quietest (1.9).
Friday is the busiest weekday (13.0). Saturday is the quietest (10.2).
September is the busiest month (12.7). January is the quietest (10.7).

| Hour | Avg flights | | Weekday | Avg peak | | Month | Avg peak |
| --- | ---: | --- | --- | ---: | --- | --- | ---: |
| 04:00 | 5.5 | | Monday | 12.4 | | January | 10.7 |
| 05:00 | 9.9 | | Tuesday | 11.9 | | February | 11.1 |
| 06:00 | 8.9 | | Wednesday | 11.3 | | March | 11.5 |
| 07:00 | 7.6 | | Thursday | 11.7 | | April | 11.6 |
| 08:00 | 5.1 | | Friday | 13.0 | | May | 11.9 |
| 09:00 | 5.5 | | Saturday | 10.2 | | June | 12.1 |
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
    x-axis ["19.09", " ", " ", " ", " ", " ", " ", "26.09", " ", " ", " ", " ", " ", " ", "03.10", " ", " ", " ", " ", " ", " ", "10.10", " ", " ", " ", " ", " ", " ", "17.10", " ", " ", " ", " ", " ", " ", "24.10", " ", " ", " ", " ", " ", " ", "01.11", " ", " ", " ", " ", " ", " ", "09.11", " ", " ", " ", " ", " ", " ", "21.11", " ", " ", " ", " ", " ", " ", "29.11", " ", " ", " ", " ", " ", " ", "09.12", " ", " ", " ", " ", " ", " ", "18.12", " ", " ", " ", " ", " ", " ", "26.12", " ", " ", " ", " ", "01.01"]
    y-axis "# departures" 0 --> 64
    bar [43, 52, 55, 46, 51, 53, 57, 40, 48, 54, 42, 46, 52, 54, 40, 48, 50, 36, 45, 46, 53, 35, 49, 50, 34, 46, 52, 58, 44, 55, 56, 46, 48, 52, 57, 46, 50, 46, 51, 27, 49, 49, 50, 44, 20, 43, 24, 45, 47, 38, 20, 23, 41, 22, 37, 24, 41, 21, 30, 46, 23, 29, 31, 49, 47, 33, 37, 48, 50, 38, 41, 43, 36, 45, 36, 39, 38, 58, 57, 48, 32, 21, 24, 19, 40, 19, 36, 43, 37, 19]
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
    x-axis ["2024 Q3", "2024 Q4", "2025 Q1", "2025 Q2", "2025 Q3", "2025 Q4", "2026 Q1", "2026 Q2", "2026 Q3", "2026 Q4", "2027 Q1"]
    y-axis "per day" 0 --> 58
    bar [51.9, 43.6, 40.5, 49.4, 48.6, 46.7, 44.3, 50.0, 51.4, 40.7, 19.0]
    line [26.6, 22.5, 21.3, 23.1, 23.1, 22.1, 20.9, 23.4, 24.5, 21.3, 13.0]
```

## Unique destinations and departures

Departures to each city since 1 Aug 2024. Airports in the same city are counted together. A multi-stop flight is counted once for each city on the title. The rates are averages over that whole span, and a longer bar means more departures.

```
Helsingi                         7207   8.2/day   57.1/wk   248.4/mo  2981.2/yr  ████████████████████████
Stockholm                        3369   3.8/day   26.7/wk   116.1/mo  1393.6/yr  ███████████
Riia                             3249   3.7/day   25.8/wk   112.0/mo  1343.9/yr  ███████████
Varssavi                         2679   3.0/day   21.2/wk    92.3/mo  1108.2/yr  █████████
Frankfurt                        2030   2.3/day   16.1/wk    70.0/mo   839.7/yr  ███████
Kopenhaagen                      1778   2.0/day   14.1/wk    61.3/mo   735.5/yr  ██████
Amsterdam                        1386   1.6/day   11.0/wk    47.8/mo   573.3/yr  █████
Kardla                           1365   1.5/day   10.8/wk    47.1/mo   564.6/yr  █████
London                           1342   1.5/day   10.6/wk    46.3/mo   555.1/yr  ████
Kuressaare                       1339   1.5/day   10.6/wk    46.2/mo   553.9/yr  ████
Vilnius                          1222   1.4/day    9.7/wk    42.1/mo   505.5/yr  ████
Istanbul                          999   1.1/day    7.9/wk    34.4/mo   413.2/yr  ███
Antalya                           828   0.9/day    6.6/wk    28.5/mo   342.5/yr  ███
Munchen                           673   0.8/day    5.3/wk    23.2/mo   278.4/yr  ██
Berliin                           658   0.7/day    5.2/wk    22.7/mo   272.2/yr  ██
Oslo                              632   0.7/day    5.0/wk    21.8/mo   261.4/yr  ██
Pariis                            600   0.7/day    4.8/wk    20.7/mo   248.2/yr  ██
Zurich                            506   0.6/day    4.0/wk    17.4/mo   209.3/yr  ██
Brussel                           480   0.5/day    3.8/wk    16.5/mo   198.6/yr  ██
Milano                            399   0.5/day    3.2/wk    13.8/mo   165.0/yr  █
Barcelona                         398   0.5/day    3.2/wk    13.7/mo   164.6/yr  █
Sharm El Sheikh                   302   0.3/day    2.4/wk    10.4/mo   124.9/yr  █
Malaga                            292   0.3/day    2.3/wk    10.1/mo   120.8/yr  █
Heraklion                         246   0.3/day    2.0/wk     8.5/mo   101.8/yr  █
Krakow                            245   0.3/day    1.9/wk     8.4/mo   101.3/yr  █
Dublin                            242   0.3/day    1.9/wk     8.3/mo   100.1/yr  █
Budapest                          208   0.2/day    1.6/wk     7.2/mo    86.0/yr  █
Hurghada                          201   0.2/day    1.6/wk     6.9/mo    83.1/yr  █
Viin                              200   0.2/day    1.6/wk     6.9/mo    82.7/yr  █
Rooma                             184   0.2/day    1.5/wk     6.3/mo    76.1/yr  █
Praha                             155   0.2/day    1.2/wk     5.3/mo    64.1/yr  █
Nice                              154   0.2/day    1.2/wk     5.3/mo    63.7/yr  █
Tenerife                          144   0.2/day    1.1/wk     5.0/mo    59.6/yr  █
Gdansk                            139   0.2/day    1.1/wk     4.8/mo    57.5/yr  █
Rhodos                            119   0.1/day    0.9/wk     4.1/mo    49.2/yr  █
Tirana                            119   0.1/day    0.9/wk     4.1/mo    49.2/yr  █
Tivat                             115   0.1/day    0.9/wk     4.0/mo    47.6/yr  █
Billund                           114   0.1/day    0.9/wk     3.9/mo    47.2/yr  █
Veneetsia                         107   0.1/day    0.8/wk     3.7/mo    44.3/yr  █
Burgas                            104   0.1/day    0.8/wk     3.6/mo    43.0/yr  █
Split                              98   0.1/day    0.8/wk     3.4/mo    40.5/yr  █
Malta                              78   0.1/day    0.6/wk     2.7/mo    32.3/yr  █
Veneetsia-Treviso                  67   0.1/day    0.5/wk     2.3/mo    27.7/yr  █
Paphos                             66   0.1/day    0.5/wk     2.3/mo    27.3/yr  █
Palma De Mallorca                  65   0.1/day    0.5/wk     2.2/mo    26.9/yr  █
Dusseldorf                         60   0.1/day    0.5/wk     2.1/mo    24.8/yr  █
Gran Canaria                       60   0.1/day    0.5/wk     2.1/mo    24.8/yr  █
Hamburg                            47   0.1/day    0.4/wk     1.6/mo    19.4/yr  █
Funchal                            39   0.0/day    0.3/wk     1.3/mo    16.1/yr  █
Tampere                            38   0.0/day    0.3/wk     1.3/mo    15.7/yr  █
Enfidha                            35   0.0/day    0.3/wk     1.2/mo    14.5/yr  █
Salzburg                           28   0.0/day    0.2/wk     1.0/mo    11.6/yr  █
Genf                               28   0.0/day    0.2/wk     1.0/mo    11.6/yr  █
Kittila                            21   0.0/day    0.2/wk     0.7/mo     8.7/yr  █
Dubrovnik                          21   0.0/day    0.2/wk     0.7/mo     8.7/yr  █
Manchester                         20   0.0/day    0.2/wk     0.7/mo     8.3/yr  █
Reykjavik                          20   0.0/day    0.2/wk     0.7/mo     8.3/yr  █
Edinburgh                          18   0.0/day    0.1/wk     0.6/mo     7.4/yr  █
Ateena                             16   0.0/day    0.1/wk     0.6/mo     6.6/yr  █
Larnaca                            16   0.0/day    0.1/wk     0.6/mo     6.6/yr  █
Bodrum                             16   0.0/day    0.1/wk     0.6/mo     6.6/yr  █
Lamezia                            14   0.0/day    0.1/wk     0.5/mo     5.8/yr  █
Birmingham                         14   0.0/day    0.1/wk     0.5/mo     5.8/yr  █
Madriid                            10   0.0/day    0.1/wk     0.3/mo     4.1/yr  █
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
