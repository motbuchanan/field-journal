# eBird regions for each pack

One bar chart download per state (plus DC), 2015 through the current year, passed together to the builder.

| Pack | States | eBird region codes |
|---|---|---|
| Midwest | 12 | US-OH US-IN US-IL US-MI US-WI US-MN US-IA US-MO US-KS US-NE US-SD US-ND |
| Northeast | 12 | US-ME US-NH US-VT US-MA US-RI US-CT US-NY US-PA US-NJ US-DE US-MD US-DC |
| Southeast | 12 | US-VA US-WV US-KY US-TN US-NC US-SC US-GA US-FL US-AL US-MS US-AR US-LA |
| Texas & Oklahoma | 2 | US-TX US-OK |
| Southwest | 5 | US-AZ US-NM US-NV US-UT US-CO |
| California | 1 | US-CA |
| Northwest | 5 | US-WA US-OR US-ID US-MT US-WY |

49 downloads cover the Lower 48 and DC. Ohio stays its own pack too; the Midwest pack uses the same Ohio file.

Bar chart URL pattern (2015 to 2026, all months):

    https://ebird.org/barchart?r=US-OH&byr=2015&eyr=2026&bmo=1&emo=12

The builder weights each state by how many checklists it has, so a bird common in one state and absent from the rest does not look common region-wide.
