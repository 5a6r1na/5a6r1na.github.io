---
name: Bigfoot Sightings (BFRO)
tools: [Python, Altair, Vega-Lite]
description: Two interactive Vega-Lite visualizations of Bigfoot Field Researchers Organization (BFRO) sighting reports across the United States, 1869-2018.
image: assets/pngs/bfro.png
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# Bigfoot Sightings (BFRO)

This project visualizes reports of Bigfoot sightings collected by the Bigfoot Field Researchers Organization (BFRO), a dataset of 4,747 reports with 29 columns covering sightings from November 10, 1869 to December 31, 2018. Each report is classified by the BFRO by how convincing the evidence is: Class A reports describe a clear sighting of a Bigfoot-like creature, Class B reports describe possible evidence such as sounds, footprints, or smells without a clear sighting, and Class C reports are second-hand accounts. After dropping 950 rows missing a date or a location, 3,797 dated reports remain: 2,347 Class A, 2,370 Class B, and only 30 Class C. I made two visualizations of this same dataset that use different encoding types — a line chart over time and a stacked bar chart by state — so the reader can see both when sightings were reported and where they were reported.

## Plot 1: Reports per Year, by Classification

<vegachart schema-url="{{ site.baseurl }}/assets/json/bfro_chart1.json" style="width: 100%"></vegachart>

This line chart shows how many BFRO reports were filed in each year from 1869 to 2018, with one line per classification. The x-axis encodes the year (quantitative) and the y-axis encodes the number of reports filed that year (quantitative), with a point marking each year so individual years stay readable where counts are low. Color encodes classification (nominal): Class A is green (#1b7837), Class B is purple (#762a83), and Class C is orange (#e08214). I chose three highly distinct hues because the classes are categories with no natural order, and because Class C has only 30 reports in total — a distinct orange keeps its tiny line visible instead of disappearing into the other two. On the analysis side, I parsed the report dates to years in the Python notebook, dropped the 950 rows missing a date or location, and then grouped the remaining 3,797 reports by year and classification, counting reports in each group. The chart shows that sightings were rare before the 1970s, climbed steeply through the 1990s, peaked in 2004 with 241 reports (including 138 Class A), and then declined to just 34 reports in 2018 — a drop that most likely reflects reporting or data-entry lag for recent years rather than fewer sightings, since the dataset ends in 2018.

## Plot 2: Top 10 States, by Classification

<vegachart schema-url="{{ site.baseurl }}/assets/json/bfro_chart2.json" style="width: 100%"></vegachart>

This stacked bar chart shows which states have the most BFRO reports, broken down by classification. The y-axis encodes the state (nominal), ordered by total reports, and the x-axis encodes the number of reports (quantitative); each bar is stacked by classification using the same green/purple/orange color scheme as the first plot, so the reader can compare the mix of Class A and Class B reports across states at a glance. Washington leads by a wide margin with 563 reports, followed by California (402), Florida (292), Ohio (276), and Oregon (241); Illinois (232), Texas (215), Michigan (208), Missouri (141), and Georgia (121) round out the top ten. On the analysis side, I used the season recorded for each report, grouped the dated reports by state, classification, and season, counted reports in each group, and kept only the ten states with the highest totals — otherwise the chart would have had a bar for every state and been unreadable. Stacking by classification instead of using separate bars per class keeps the total per state immediately comparable while still showing, for example, that Washington's lead comes mostly from Class B reports while Florida's reports are split more evenly between Class A and Class B.

## Interactivity

Both plots are interactive. In the first plot, an interval brush on the x-axis lets the reader drag across a range of years to focus on one period — for instance, zooming into the steep rise from 2000 to 2004 or the decline after 2004 — and hovering over any point shows a tooltip with the exact year, classification, and report count. In the second plot, a season dropdown filter (All, Fall, Spring, Summer, Winter, Unknown) re-filters the bars to a single season, which lets the reader ask seasonal questions the static chart cannot answer: Washington's reports are strongly summer-heavy (78 Class A and 114 Class B in summer, versus 24 and 32 in winter), while Florida's are spread much more evenly across the year. Together, the brush and the filter let the reader move from the overall shape of the data to the specific years, states, and seasons they are curious about.

## Search The Data & Methods

Below are links to the data and to the Python notebook used to generate these visualizations:

<div class="left">
{% include elements/button.html link="https://raw.githubusercontent.com/UIUC-iSchool-DataViz/is445_data/main/bfro_reports_fall2022.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/5a6r1na/5a6r1na.github.io/blob/main/projects/bfro_bigfoot/Workbook.ipynb" text="The Analysis" %}
</div>
