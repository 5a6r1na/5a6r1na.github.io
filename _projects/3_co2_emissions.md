---
name: The Carbon Price of Prosperity
author: Sabrina Li and Murphy Tso
tools: [Python, Altair, Vega-Lite]
description: "An interactive look at who emits the world's carbon: how wealth and CO2 per person are linked across 164 countries, how global emissions grew about 20-fold since 1900, which countries dominate the total today, and how each country's energy mix shapes its emissions."
image: assets/pngs/co2_emissions.png
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# The Carbon Price of Prosperity

**By Sabrina Li and Murphy Tso**

Every year, the world releases tens of billions of tonnes of carbon dioxide into the atmosphere, and the bill is not shared equally. Some countries emit a little per person, others emit a lot, and the pattern is not random. This article asks a simple question: does being richer mean emitting more carbon? The answer comes from the Our World in Data dataset on CO2 and Greenhouse Gas Emissions, built from the Global Carbon Project's Global Carbon Budget 2026 and shared under a CC BY 4.0 license. It covers 259 countries and regions from 1750 to 2025 (56,269 rows in total) and lets us compare countries on the same footing: how much each economy produces per person, and how much carbon each person in that country is responsible for. We are Sabrina Li and Murphy Tso, and we built the first three visualizations below from this one dataset using Python and Altair; a fourth chart adds context from a second Our World in Data dataset, on energy.

## Plot 1: Wealth and Emissions per Person by Year

<vegachart schema-url="{{ site.baseurl }}/assets/json/co2_chart1.json" style="width: 100%"></vegachart>
<noscript><p><em>Chart description: Scatter plot of 164 countries in 2022, with a year slider from 1990 to 2022, plotting GDP per person on a logarithmic horizontal axis against CO2 emissions per person on the vertical axis and coloring countries by continent; richer countries generally emit more, with a correlation of 0.76, a median of $12,606 and 2.85 tonnes per person, and Qatar highest at 35.77 tonnes per person.</em></p></noscript>

This scatter plot shows 164 countries in 2022, one dot per country. The horizontal axis is GDP per person in international dollars at 2011 prices (the average income a country's economy produces for each resident, adjusted for inflation and for differences in living costs between countries), and the vertical axis is CO2 emissions per person in tonnes. Countries are colored by continent. Because incomes range from a few hundred dollars per person to more than $100,000, the horizontal axis uses a logarithmic scale: each step to the right multiplies income by ten, which keeps the poorest and richest countries on the same readable chart. The dots climb from the bottom-left to the top-right, and the numbers back up what your eye sees: the correlation between income per person and emissions per person is 0.76, a strong link. The typical (median) country produces $12,606 per person and emits 2.85 tonnes of CO2 per person, but the spread is enormous. Qatar sits at the extreme: $131,991 per person and 35.77 tonnes of CO2 per person, the highest in the world. The United States is at $57,075 per person and 14.83 tonnes, China at $18,921 and 8.21 tonnes, and India at $7,350 and 1.98 tonnes. In other words, the average American's carbon footprint is about seven and a half times the average Indian's, and the average Qatari's is about eighteen times. On the analysis side, we derived GDP per capita by dividing each country's total GDP by its population (the dataset records total GDP, not per-person GDP), grouped countries by continent using their ISO codes, and kept only the countries that have both GDP and emissions data for 2022. The lesson is not that wealth alone decides emissions (countries at similar incomes still differ), but that, around the world, prosperity and carbon have so far gone together.

## Plot 2: The World Total, 1900–2025

<vegachart schema-url="{{ site.baseurl }}/assets/json/co2_chart2.json" style="width: 100%"></vegachart>
<noscript><p><em>Chart description: Line chart of world total CO2 emissions from 1900 to 2025, rising from 1,967 million tonnes in 1900 to 38,995 million tonnes in 2025, about a 20-fold increase, with growth steepening after the Second World War and a small dip in 2020.</em></p></noscript>

The first plot is a snapshot of one year; this line chart is the long view. It shows the world's total CO2 emissions every year from 1900 to 2025, using the dataset's "World" aggregate row. In 1900 the world emitted 1,967 million tonnes of CO2. By 1950 that had roughly tripled to 5,924 million tonnes, and by 2025 it reached 38,995 million tonnes, about 20 times the 1900 level. The rise is not smooth: it steepens after the Second World War, pauses briefly around the oil shocks of the 1970s and the 2008 financial crisis, and dips slightly in 2020, the first year of the COVID-19 pandemic, before climbing again. What the line really shows is the scale of the modern carbon economy: in a single recent year, humanity now emits about as much CO2 as the world did in the first fifteen years of the twentieth century combined. On the analysis side, we took the World aggregate row from the same dataset and plotted its total-emissions column for each year from 1900 onward, so this chart and the first one describe the same underlying data from two angles: who emits, and how much there is in total.

## Plot 3: The Ten Biggest Emitters in 2022

<vegachart schema-url="{{ site.baseurl }}/assets/json/co2_chart3.json" style="width: 100%"></vegachart>
<noscript><p><em>Chart description: Horizontal bar chart ranking the ten largest total CO2 emitters in 2022, led by China at 11,695 million tonnes (31.2% of the world total), the United States at 5,066 million tonnes (13.5%), and India at 2,821 million tonnes (7.5%), with the top ten together accounting for 68.6%.</em></p></noscript>

The third chart ranks the ten countries that emitted the most CO2 in total in 2022. China leads by a wide margin at 11,695 million tonnes (31.2% of everything the world emitted that year), followed by the United States at 5,066 million tonnes (13.5%) and India at 2,821 million tonnes (7.5%). Together, just those three countries produce more than half of the world's CO2, and the top ten together account for 68.6%. Russia (1,676), Japan (1,028), Iran (782), Indonesia (752), Germany (670), Saudi Arabia (610), and South Korea (607) fill out the rest of the list. Read together with the first plot, this chart makes an important distinction: total emissions and per-person emissions tell different stories. China is the biggest total emitter, but the average Chinese person emits 8.21 tonnes, far less than the average American's 14.83 tonnes. India is third in total, yet its per-person figure of 1.98 tonnes is the lowest of any large emitter, because its total is spread across a very large population. Any fair conversation about who should cut emissions has to hold both numbers in mind at once: the totals, which decide how fast the atmosphere fills up, and the per-person figures, which decide how the burden is shared.

## Plot 4: Where the Energy Comes From

<vegachart schema-url="{{ site.baseurl }}/assets/json/co2_chart4.json" style="width: 100%"></vegachart>
<noscript><p><em>Chart description: Scatter plot of 79 countries in 2022 plotting fossil-fuel share of primary energy against CO2 emissions per person and coloring countries by continent; the relationship slopes upward only loosely (correlation 0.27), with a median fossil-fuel share of 84.0%, Qatar at 99.8% and 35.77 tonnes per person, and Sweden at 26.4% and 3.56 tonnes per person.</em></p></noscript>

The first three plots all come from the CO2 dataset, so this final chart adds context from a second source: the [Our World in Data Energy dataset](https://nyc3.digitaloceanspaces.com/owid-public/data/energy/owid-energy-data.csv) (CC BY; underlying data from the Energy Institute Statistical Review of World Energy and Ember). For each country, it records what share of primary energy (the energy a country uses before it is converted into electricity, fuel, and heat) comes from fossil fuels. This plot puts that fossil-fuel share on the horizontal axis and CO2 emissions per person on the vertical axis for the 79 countries that have both measurements in 2022 (the energy data covers fewer countries than the CO2 data, which is why this chart has fewer dots than the first one). The pattern slopes upward, but loosely: the correlation is 0.27, much weaker than the 0.76 link with income in Plot 1. The typical country in this chart still gets 84.0% of its energy from fossil fuels. At one extreme, Qatar's energy is 99.8% fossil-based, matching its world-high 35.77 tonnes per person; at the other, Sweden (26.4% fossil) emits 3.56 tonnes per person and Norway (30.4% fossil) 7.48 tonnes, even though both are rich countries. France, at 54.5% fossil (thanks largely to nuclear power), emits 4.45 tonnes per person, far below the United States at 81.6% fossil and 14.83 tonnes. So the energy mix does not explain the whole story (how much a country consumes still matters, which is why the dots form a cloud rather than a line), but it does explain many of the exceptions in Plot 1: the rich countries that emit relatively little are mostly the ones whose energy is least fossil-based. Prosperity and carbon have gone together so far, but this chart hints at how they could come apart: not by growing more slowly, but by changing where the energy comes from.

## Interactivity

All four plots are interactive. In the first plot, a year slider lets you move from 1990 to 2022 and watch the cloud of countries shift over time (for example, China's dot climbs steeply as its economy grows), and hovering over any dot shows that country's exact income, emissions per person, and total emissions. Clicking a continent in the legend highlights just those countries, so you can compare, say, Europe with Africa at a glance. In the second plot, hovering anywhere near the line snaps to the nearest year and shows its exact total, and dragging across the small overview chart below it brushes a range of years to zoom the main chart into one period, such as the post-war acceleration or the 2020 dip; double-clicking resets the view. In the third plot, hovering over a bar shows the country's total, its share of world emissions, and its per-person figure. In the fourth plot, hovering over a dot shows that country's fossil-fuel share, emissions per person, and income per person, and clicking a continent in the legend highlights just those countries. Together, these interactions let you move from the global picture to the specific countries and years you are curious about.

## Search The Data & Methods

Below are links to the primary CO2 data, the contextual energy data, and the Python notebook used to generate these visualizations. All four visualizations in this article (including the contextual charts in Plots 2, 3, and 4) were created by us, Sabrina Li and Murphy Tso, and the Python code that made them is in the analysis notebook linked below, so anyone can see exactly how each chart was built. The contextual energy data comes from the [Our World in Data Energy dataset](https://nyc3.digitaloceanspaces.com/owid-public/data/energy/owid-energy-data.csv) (catalog: https://catalog.ourworldindata.org/energy/owid_energy/).

<div class="left">
{% include elements/button.html link="https://raw.githubusercontent.com/owid/co2-data/master/owid-co2-data.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/5a6r1na/5a6r1na.github.io/blob/main/projects/co2_emissions/Workbook.ipynb" text="The Analysis" %}
</div>
