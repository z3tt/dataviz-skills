# Chart-Review Caveats Checklist

The 61 most common dataviz caveats, collected, curated, and formulated over years by **Yan Holtz** as the [Data to Viz flashcards](https://github.com/holtzy/dataviz-caveat-flashcards). The roast-skill concept and the original caveat reference both come from his `roast-my-chart` skill in [holtzy/dataviz-skills](https://github.com/holtzy/dataviz-skills) (MIT); this condensed adaptation is used here with credit. Go through every caveat; flag only when the chart shows the **Look for** pattern and the **Fine when** exception does not apply.
## Misleading charts

### Do not cut the y-axis

- **Look for:** A barplot, area chart or other length-encoded chart whose value axis starts above zero, for example bars on an axis that begins at 50. In code, look for a y-axis domain…
- **Fix:** Start the value axis at zero for bars and areas so bar lengths stay proportional to the values.
- **Fine when:** The chart encodes values by position rather than length, such as a line chart, dot plot or scatterplot, where a zoomed axis showing the variation is often appropriate…
- **Read more:** https://www.data-to-viz.com/caveat/cut_y_axis.html

### Boxplots hide information

- **Look for:** Boxplots shown alone, with no individual points, sample size labels or density shape. Be extra alert when groups could have very different sample sizes or multimodal data.
- **Fix:** Overlay the individual data points as jittered dots on the boxes, or use a violin or raincloud plot, and show the sample size for each group.
- **Fine when:** Sample sizes are large and similar, the distributions are known to be unimodal, or the sample size is shown and the audience only needs a quick summary.
- **Read more:** https://www.data-to-viz.com/caveat/boxplot.html

### Avoid counterintuitive visuals

- **Look for:** A chart that breaks a reading convention: a y-axis inverted so 0 is at the top and larger values go down, time running right to left…
- **Fix:** Use a standard y-axis with 0 at the bottom and values increasing upward, time running left to right, and conventional colors.
- **Fine when:** The inversion matches a domain convention the audience knows, such as depth below sea level, rankings where 1 is at the top, or right-to-left languages, and it is clearly labeled.
- **Read more:** https://www.data-to-viz.com/caveat/counter_intuitive.html

### Error bars on barplots

- **Look for:** A barplot of group means with error bars on top (sometimes called a dynamite plot), with no individual observations shown, or error bars with no note saying what they represent.
- **Fix:** Show the individual data points, for example as jittered dots over the bars, or use a boxplot, violin or strip plot, and state whether error bars are a confidence interval…
- **Fine when:** Raw data is not available or the values are aggregates by nature, and the error bars are clearly labeled with what they represent.
- **Read more:** https://www.data-to-viz.com/caveat/error_bar.html

### Dual y-axis

- **Look for:** A chart with two different y-axes, one on the left and one on the right, plotting two variables with different units or ranges on the same panel. In code, look for twinx, secondary_y…
- **Fix:** Plot the two variables in two separate charts sharing the x-axis, or normalize them to a common scale (such as an index or percent change) on a single axis.
- **Fine when:** The second axis is just a fixed conversion of the first, such as Celsius and Fahrenheit or counts and percent of a fixed total, so both axes show the same data.
- **Read more:** https://www.data-to-viz.com/caveat/dual_axis.html

### Avoid 3D

- **Look for:** Bars, pies, areas or other marks rendered with depth, perspective, extrusion or a tilted 3D floor and back wall, when the data has only one or two dimensions.
- **Fix:** Draw the same chart in flat 2D with a clear axis starting at zero.
- **Fine when:** The data is truly three-dimensional, such as a surface, terrain or 3D structure, and the chart is interactive so readers can rotate it.
- **Read more:** https://www.data-to-viz.com/caveat/3d.html

### Avoid cherry-picking data

- **Look for:** A time series limited to a short window, such as one year, that shows a clear trend when longer data obviously exists, with no mention of the wider period.
- **Fix:** Show the full or a longer time range and highlight the period of interest within it, for example by drawing the rest of the series in a light color.
- **Fine when:** The short period is the actual subject, it is clearly stated, and the longer trend does not change the conclusion.

### Draw proportions accurately

- **Look for:** Donuts, gauges, bars or areas whose drawn size does not match the labeled value, for example a ring labeled 14% that fills about a third of the circle…
- **Fix:** Compute every arc, bar length and area from the data, so a 14% arc covers exactly 14% of the circle.
- **Fine when:** —

### Respect time intervals

- **Look for:** Bars or points for dates that are unevenly spaced (for example 1990, 2000, 2010, 2015, 2017, 2019, 2020, 2021) placed at equal distances along the axis…
- **Fix:** Put time on a true continuous scale so that bars or points sit at their real dates and gaps between dates show as gaps on the chart.
- **Fine when:** Equal spacing is correct when the dates are evenly spaced, and categorical periods such as named seasons or survey waves can stay evenly spaced if this is made clear.

### Show the sample size

- **Look for:** A bar chart or summary chart that shows only a mean, median or proportion per group, with no individual points, no error bars and no sample size (n) given.
- **Fix:** Show the individual data points with the mean marked as a line, or at least print the sample size under each group, such as n = 8 and n = 1,000.
- **Fine when:** A bare summary is acceptable when all groups have large, similar sample sizes and this is stated in the text or caption.

### Beware of Simpson's paradox

- **Look for:** A scatterplot or summary showing one overall trend line or correlation on data that contains distinct groups (visible as separate clusters, or a grouping variable in the code)…
- **Fix:** Color points by group and fit a trend line per group, then check whether the within-group trends agree with the overall one before stating a correlation.
- **Fine when:** Not a concern when the data has no meaningful subgroups or confounding variable, or when per-group trends have been checked and match the overall trend.
- **Read more:** https://www.data-to-viz.com/caveat/simpson.html

## Wrong chart type

### Avoid the moiré effect with lollipops

- **Look for:** A barplot with many long, thick bars of similar length packed closely together, producing a dense striped block of ink.
- **Fix:** Replace the bars with a lollipop chart: a thin line ending in a dot for each category, which keeps the same information with much less ink.
- **Fine when:** There are only a few bars, the bars are short or clearly spaced, or the bar's filled area itself is important to the message.
- **Read more:** https://web.archive.org/web/20181226161528/http://gravyanecdote.com/uncategorized/wrappedbarsthoughts/

### What's wrong with pie charts?

- **Look for:** A pie or donut chart whose slices have similar sizes, has many slices, or several pies placed side by side for comparison.
- **Fix:** Use a barplot (or lollipop chart) with a shared axis, where differences in length are easy to see, and sort the bars when the order is not meaningful.
- **Fine when:** There are only two or three slices with clearly different sizes and the point is a simple part-of-whole message, such as one share being about half or a quarter.
- **Read more:** https://www.data-to-viz.com/caveat/pie.html

### Radial bar charts distort perception

- **Look for:** Bars drawn as concentric arcs around a center, where each category is a ring and its value is the angle swept (often called a radial bar chart, race track chart or circular gauge stack)…
- **Fix:** Use a standard horizontal bar chart with all bars starting from the same baseline, sorted by value.
- **Fine when:** The chart is decorative or meant to catch the eye with only a few categories and the exact values are labeled, so precise comparison is not the goal.
- **Read more:** https://www.data-to-viz.com/caveat/circular_barplot_accordeon.html

### Maybe you don't need a map

- **Look for:** A choropleth used to show a ranking or a precise comparison of a handful of regions, where the title or question is about who ranks first or by how much…
- **Fix:** When geography is not the point, use a bar chart sorted by value, with region names as labels and values printed at the end of each bar.
- **Fine when:** A map is the right choice when the spatial pattern matters, such as clusters, gradients or neighbors, or when readers need to find their own region.

### Two groups? Try a dumbbell plot

- **Look for:** A grouped bar chart with exactly two bars per category, often two years or two conditions, where the message is the change or gap between the two values.
- **Fix:** Use a dumbbell plot: one dot per group joined by a line for each category, so the gap and its direction are visible directly; label the two dot colors at the top.
- **Fine when:** Grouped bars are fine when readers need to compare absolute values against zero more than the gap, or when there are more than two groups.

### Use circular barplots with care

- **Look for:** A circular barplot or radial bar chart with few bars and a tiny or no inner circle, so outer bars become wide wedges, often with no radial axis or values shown.
- **Fix:** Prefer a regular bar chart for precise comparison; if you go circular, use many bars, a clear pattern such as sorted values, a large inner circle, and a light radial scale.
- **Fine when:** A circular layout is acceptable for many bars with a cyclical or striking overall pattern, such as hours of the day or months, when the general shape matters more than exact values.
- **Read more:** https://www.data-to-viz.com/caveat/circular_bar_yaxis.html

## Color

### Use color intentionally

- **Look for:** A chart where every bar, slice or mark has its own color even though the categories are already named on an axis, so the color carries no extra information. In code…
- **Fix:** Use one neutral color for all elements and add an accent color only for the item you want to highlight.
- **Fine when:** Color encodes a separate variable or grouping that the reader needs, or it matches colors used for the same categories elsewhere in the report.
- **Read more:** https://www.data-to-viz.com/caveat/color_com_nothing.html

### Optimize background colors

- **Look for:** A plot area or page background filled with a saturated or mid-tone color, such as a strong blue, or a pure black (#000000) background in dark mode.
- **Fix:** Use a very light, low-saturation tint or white as the background in light mode, and a soft dark gray instead of pure black in dark mode.
- **Fine when:** A colored background is a deliberate brand or editorial choice and the marks and text still have strong contrast against it.

### Color contrast

- **Look for:** Marks, labels or annotations whose color is close to the background, such as pale fill on a pale tinted background or light gray text. In code…
- **Fix:** Make the marks clearly darker or lighter than the background and write labels and annotations in a dark color with enough contrast, around 4.5:1 for text.
- **Fine when:** Low contrast is applied on purpose to secondary elements, such as context data or gridlines, while the main data and text stay clearly readable.

### Avoid pure, flashy colors

- **Look for:** Fully saturated primary colors such as #FF0000, #00FF00, #0000FF or default named colors like "red", "green", "blue" used for marks.
- **Fix:** Replace them with softer, slightly desaturated tones from a designed palette, and avoid relying on a red and green pair alone.
- **Fine when:** A single saturated color is used sparingly to highlight one element against otherwise muted colors.

### Use a sequential palette for numbers

- **Look for:** A map, heatmap or chart that encodes a numeric or ordered variable (values or ranked bins such as 0–20, 20–40) with unrelated hues like blue, red…
- **Fix:** Use a sequential palette where lightness steadily increases with the value, light for low and dark for high, keeping the same bins and legend.
- **Fine when:** Distinct hues are fine when the variable is categorical with no order, and a diverging palette is better when the values have a meaningful midpoint such as zero.

### Too many colors kill the story

- **Look for:** A chart with many colored series or groups, roughly more than six or seven, each with its own hue and a long legend the reader must match against…
- **Fix:** Pick the group or series that carries the story, color only that one, draw everything else in light grey, and label the highlighted group directly instead of using a legend.
- **Fine when:** Many colors can work in an interactive chart where readers filter or hover, or when the goal is only to show that groups form separate clusters rather than to identify each one.

### Don't use a gradient for groups

- **Look for:** Unordered categories (groups, countries, products) colored with shades of a single hue or a light-to-dark gradient, so that several lines, bars or areas look nearly the same color.
- **Fix:** Give each category a clearly distinct hue from a qualitative palette, and keep gradients for numeric or ordered variables.
- **Fine when:** A single-hue gradient is appropriate when the groups have a real order, such as age bands, years, or low to high income levels.

### Avoid the rainbow palette

- **Look for:** A heatmap, map or continuous color scale that uses a rainbow or jet palette (blue to cyan, green, yellow, red), for example cmap='jet' or 'rainbow' in matplotlib or rainbow() in R.
- **Fix:** Use a perceptually uniform sequential palette that goes smoothly from light to dark, such as viridis or a single-hue ramp.
- **Fine when:** Rainbow-like hues can be fine for categorical data or cyclical variables such as direction or phase, where a cyclic palette is designed for the purpose.
- **Read more:** https://blog.datawrapper.de/colors/

### Diverging data, diverging palette

- **Look for:** Data with a meaningful midpoint, such as zero, an average or a target, where negative and positive values are shown with a single sequential palette…
- **Fix:** Use a diverging palette with one hue for values below the midpoint and another for values above, meeting at a light neutral color at the midpoint.
- **Fine when:** A sequential palette is correct when all values are on one side of the midpoint or when the midpoint has no special meaning.

### Think of colorblind readers

- **Look for:** Two or more series or categories told apart only by red versus green (or other pairs that look alike under color vision deficiency), with a separate legend and no direct labels…
- **Fix:** Use a colorblind-safe palette such as blue and orange, and label each series directly at the end of its line instead of relying on a legend.
- **Fine when:** Fine when color is redundant with another cue, such as direct labels, position, shape or line style, so the chart still reads without telling the hues apart.

## Design

### Align everything with something

- **Look for:** Title, subtitle, axis labels, category labels and source note that each start at a different left edge, so the eye has to jump between several invisible vertical lines.
- **Fix:** Snap the title, subtitle, labels and notes to one shared left edge so the figure has as few alignment lines as possible.
- **Fine when:** Elements with their own deliberate alignment, such as right-aligned numbers or labels attached to data points, are fine as long as they follow a consistent rule.

### Two fonts are enough

- **Look for:** A chart that uses three or more typefaces, for example a script title, a monospace subtitle, italic serif labels and a condensed font for values…
- **Fix:** Use one or two font families at most and build the hierarchy with size and weight, such as a larger title and bold category labels.
- **Fine when:** A tabular or monospace font for numbers, or a required brand font for the title, is fine as long as the total stays at two families.

### Do you really need that box?

- **Look for:** A chart enclosed in a full rectangular frame, with ticks on all four sides and a dense grid of both horizontal and vertical lines, typical of default R base or matplotlib styling.
- **Fix:** Remove the box and the extra ticks, keep a few light horizontal gridlines at the main values, and let the data line or bars stand out.
- **Fine when:** A frame or denser grid is reasonable when separating several panels, or when readers must read precise values off the chart, as in technical or scientific plots.

### Font size matters

- **Look for:** Labels, values, axis text or source notes that are tiny compared to the chart, below about 14px at the intended display size, or a title that is barely larger than the body text.
- **Fix:** Set all text meant to be read to at least 14px at final display size and make the title clearly larger than the rest.
- **Fine when:** Small text is acceptable for print figures viewed up close at high resolution, or for secondary notes that are not needed to understand the chart.

### Group what belongs together

- **Look for:** Spacing that does not match the structure: a subtitle split into lines with large gaps, labels floating far from their points or bars…
- **Fix:** Keep related items tight, such as the lines of a subtitle and a label next to its point, and leave more space between separate groups like the header and the plot.
- **Fine when:** —

### Make the title say something

- **Look for:** A chart title that only names the variables or the dataset, like "Sales by year" or "Revenue over time", with nothing in the chart highlighting a key point.
- **Fix:** Write the main takeaway as the title, for example "Sales doubled since 2020", keep the units in a subtitle, and highlight the matching part of the chart with color and value labels.
- **Fine when:** A neutral descriptive title is fine for exploratory tools, reference charts or dashboards where the reader brings their own question and there is no single message.

### Declutter: less is more

- **Look for:** A chart with non-data ink that competes with the data: a heavy frame, a dense grid, a legend for a single series, tick labels with needless decimals like 2.5 steps or 30.0…
- **Fix:** Remove the frame, legend and extra gridlines, use fewer and rounder ticks, write the takeaway in the title, and color only the bars that carry the message while greying the rest.
- **Fine when:** Some structure is useful when readers must look up precise values, for example light gridlines on a reference chart…
- **Read more:** https://www.data-to-viz.com/caveat/declutter.html

## Maps

### Don't move countries around

- **Look for:** A map where a country or region is shifted from its true position, pulled closer to save space, or missing entirely because it did not fit the frame.
- **Fix:** Draw every country at its true position and accept the extra space it needs.
- **Fine when:** A clearly framed inset is used for distant territories, as is common for Alaska and Hawaii, and the inset is visibly separated and labeled.

### Beware of the Mercator projection

- **Look for:** A world or large-region map in the Mercator or Web Mercator projection, recognizable by a huge Greenland and stretched polar regions, used to show values by area such as a choropleth.
- **Fix:** Use an equal-area projection such as Equal Earth, so country sizes on the map match their real area.
- **Fine when:** The map is a zoomable web map for local navigation, or covers a small region near the equator, where area distortion is negligible.

### Normalize your maps

- **Look for:** A choropleth map whose colors encode raw counts or totals (cases, sales, events) per region, with a legend such as "Cases" rather than a rate like "per 100,000 people" or "per km²".
- **Fix:** Divide the counts by population or area and map the resulting rate, with a legend that states the unit such as cases per 100,000 people.
- **Fine when:** Raw totals are fine when the total itself is the point, for example where resources must go, and then proportional symbols such as bubbles are usually better than filled regions.
- **Read more:** https://xkcd.com/1138/

### Show missing data as missing

- **Look for:** A choropleth or heatmap where regions or cells without data share the lightest color of the scale, or a legend with no "No data" entry while some areas are clearly empty.
- **Fix:** Give missing data its own neutral style that is not part of the color scale, such as grey hatching or plain light grey, and add a "No data" entry to the legend.
- **Fine when:** Not needed when every region or cell has a value, or when areas outside the scope of the study are clearly shown as background…

### Don't let small regions disappear

- **Look for:** A choropleth where some regions are only a few pixels wide, such as Luxembourg, Malta or small islands, and their color, often an extreme value, cannot be seen or is not called out.
- **Fix:** Add markers and labels pointing to the small regions with notable values, or use a tile map or hexbin map where every region gets the same size.
- **Fine when:** Fine when the small regions have unremarkable values that the story does not depend on, or when the map is interactive and lets readers zoom in.

## Labels and legends

### Prefer horizontal labels

- **Look for:** Axis labels rotated at an angle or set vertically, typically under a vertical barplot with long category names. Also labels that overlap, are truncated or are shrunk to fit.
- **Fix:** Switch to a horizontal barplot so category names sit horizontally next to each bar, or otherwise change the layout so all labels read left to right.
- **Fine when:** Labels are short enough to fit horizontally under vertical bars, or the x-axis is a time or ordered scale that is expected to run left to right.
- **Read more:** https://www.data-to-viz.com/caveat/hard_label.html

### Minimize the use of legends

- **Look for:** A chart with a separate legend box mapping colors to series names, when the series could be labeled directly, for example a line chart with a few lines and a legend in a corner.
- **Fix:** Write each series name directly next to its line, bar or area, in the same color, and remove the legend.
- **Fine when:** There are too many series or the marks are too crowded for direct labels to fit, or the legend explains a continuous scale such as a color gradient or bubble size.

### Don't put labels on top of the data

- **Look for:** Text labels or annotations drawn directly over lines, bars, points or other marks, so that strokes cross the letters or the label hides part of the data.
- **Fix:** Move each label into nearby empty space, right next to what it describes, for example at the end of a line or beside a point.
- **Fine when:** Labels inside large shapes with enough room and contrast, such as values inside wide bars or names inside map regions, are fine.

### Round your numbers

- **Look for:** Value labels, tooltips or axis ticks showing many decimals, like 23.4567% or 0.20000, and an axis that repeats information already given by direct value labels.
- **Fix:** Round labels to the precision that matters, like 23%, and remove an axis that only duplicates the value labels on the bars.
- **Fine when:** Keep more digits when small differences are the point and the data is truly that precise, such as scientific measurements or values that would round to the same number.

### Annotation is crucial

- **Look for:** A chart with a clear notable feature, such as a sharp drop, a peak, a record or a known event period, but no text annotation, shaded area or value label explaining it.
- **Fix:** Add short text notes next to the important features, shade relevant periods like a lockdown, and label key values such as the peak and the last point.
- **Fine when:** Light or no annotation is fine for exploratory or interactive tools where the reader drives the analysis, or for small multiples where notes would clutter every panel.
- **Read more:** https://www.data-to-viz.com/caveat/annotation.html

### Don't label every tick

- **Look for:** An axis with a label on every tick, such as every integer from 0 to 25 or every date, so labels are crammed, touch each other, overlap or are rotated to fit.
- **Fix:** Label only round steps, such as every 5 or every 10, and keep shorter unlabeled ticks in between to show the scale.
- **Fine when:** Labeling every tick is fine when there are only a few, or when each tick is a category that must be named, such as months or countries, and the labels fit without touching.

## Dashboards and data stories

### Keep colors consistent across charts

- **Look for:** Several charts in the same figure, dashboard or report where the same group is drawn with different colors, for example group A is red in a line chart and yellow in the bar chart next to it.
- **Fix:** Define one color per group and reuse it in every chart, for example with a shared palette or a fixed color mapping.
- **Fine when:** The charts show unrelated variables or groups, so there is no shared category whose color needs to match.
- **Read more:** https://www.data-to-viz.com/caveat/consistency.html

### Share the y-axis to compare charts

- **Look for:** Small multiples or side-by-side panels that show the same measure, but whose y-axes have different ranges (for example 0–60 next to 0–300)…
- **Fix:** Give every panel the same y-axis range so that heights can be compared directly across panels.
- **Fine when:** Independent scales are acceptable when the panels show different units or measures, or when the goal is to compare the shape of each trend rather than its level, and this is clearly stated.

### Use margins between charts

- **Look for:** A dashboard or multi-panel figure where charts touch each other, share borders, or have titles and marks pressed against the panel edges with no padding.
- **Fix:** Leave clear gaps between charts, add padding inside each panel around the title and the plot, and optionally use light rounded card borders.
- **Fine when:** Tight spacing is fine for small multiples that share axes and are meant to be read as one chart, where removing gaps aids comparison.

### Link charts that share an axis

- **Look for:** An interactive dashboard with several charts sharing the same x-axis dates or the same categories…
- **Fix:** Synchronize hover across charts: show a shared vertical guide line or highlight the same date or group on every chart, with a tooltip on each, and fade the other elements.
- **Fine when:** Not relevant for static charts, or when the charts do not share a common date, group or key.

## Other

### Rank your barplot

- **Look for:** A barplot, lollipop or dot chart of categories whose bars appear in alphabetical, random or input-table order, so bar lengths go up and down instead of decreasing steadily. In code…
- **Fix:** Sort the categories by value, usually from largest to smallest, so the ranking reads top to bottom.
- **Fine when:** The categories have a natural order that matters more than the ranking, such as months, age groups, ordinal levels or a fixed sequence the reader expects.
- **Read more:** https://www.data-to-viz.com/caveat/order_data.html

### Histograms: mind the bin size

- **Look for:** A histogram with very few wide bins (or very many tiny noisy ones), or code that relies on the library default bin count without setting bins or binwidth.
- **Fix:** Try several bin widths and keep the one that reveals the shape of the distribution best; finer bins often expose structure that coarse bins hide.
- **Fine when:** The bin width has clearly been chosen on purpose, for example to match natural units like years or score bands, and it shows the distribution shape well.
- **Read more:** https://www.data-to-viz.com/caveat/bin_size.html

### Size bubbles by area, not radius

- **Look for:** A bubble chart, bubble map or proportional symbol where the circle radius or diameter is set linearly from the value, so a value twice as big looks about four times bigger. In code…
- **Fix:** Scale the area of each bubble proportionally to the value, for example with a square root scale on the radius, and include a size legend.
- **Fine when:** The plotting library already maps the value to area (for example matplotlib scatter s or ggplot2 scale_size), which is correct and should not be flagged.
- **Read more:** https://www.data-to-viz.com/caveat/radius_or_area.html

### The spaghetti chart

- **Look for:** A line chart with many series (roughly more than four or five) in different colors that cross and overlap, so no single line can be followed.
- **Fix:** Highlight the one or few lines that matter in a strong color and gray out the rest, ideally with an annotation, or split the series into small multiples.
- **Fine when:** The goal is only to show the overall spread or general trend of many series, and no single line needs to be read, or the lines are few and well separated.
- **Read more:** https://www.data-to-viz.com/caveat/spaghetti.html

### Connect the dots

- **Look for:** A scatter of unconnected points where the x-axis is ordered, such as dates, years, months or sequential steps, with one y value per x position.
- **Fix:** Connect the points in x order with a line, turning the scatter into a line chart. Points can be kept on the line if there are few of them.
- **Fine when:** The x-axis is not ordered (categories or an unrelated numeric variable), there are several y values per x…
- **Read more:** https://www.data-to-viz.com/caveat/connect_your_dot.html

### Z-index matters

- **Look for:** A bubble chart or sized scatter plot where large circles overlap and partly or fully cover smaller circles. In code, look for marks drawn in data order with no sorting by size.
- **Fix:** Draw the bubbles from largest to smallest so the small ones sit on top. Sorting the data by size in descending order before plotting is enough.
- **Fine when:** Bubbles do not overlap, or they are transparent enough that every bubble stays visible.

### UpSet plots

- **Look for:** A Venn or Euler diagram with four or more overlapping sets, where many small intersection regions carry labels or counts.
- **Fix:** Use an UpSet plot: a bar chart of intersection sizes sorted by size, a dot matrix below showing which sets each bar combines, and side bars for total set sizes.
- **Fine when:** There are only two or three sets, where a Venn diagram is simple and familiar.

### Stacked charts are hard to read

- **Look for:** A stacked area or stacked bar chart, absolute or 100 percent, where the message is about how one group, other than the bottom one, changes over time.
- **Fix:** Show each group with its own baseline, using a line chart or small multiples with one panel per group.
- **Fine when:** The main message is the total, or the part-to-whole split at a glance, or there are only two groups and the bottom one is the focus.
- **Read more:** https://www.data-to-viz.com/caveat/stacking.html

### Mind your scatter plot's shape

- **Look for:** A scatter plot with a very wide or very tall plot area, or one where both axes use the same unit but have different scales per unit.
- **Fix:** Use a square plot area by default, and set a 1:1 aspect ratio when both axes share the same unit.
- **Fine when:** The axes measure different quantities and the shape is chosen on purpose to fit the layout without hiding the pattern, or the chart is a time series where a wider shape is normal.
- **Read more:** https://www.data-to-viz.com/caveat/aspect_ratio.html

### Make date axes easy to follow

- **Look for:** A date axis with ticks on irregular or arbitrary dates, such as 4 Feb, 20 Jun, 4 Nov, and no year shown when the data spans more than one year.
- **Fix:** Place ticks at regular calendar intervals such as months or quarters, and show the year, for example once below the first tick of each year.
- **Fine when:** The data covers a short period within one year that is stated in the title, or the specific dates are meaningful events that need their own labels.

### Reorder your heatmap

- **Look for:** A heatmap whose rows and columns are in alphabetical, numeric-id or input order, so the cells look like a random checkerboard with no visible blocks of similar values.
- **Fix:** Reorder rows and columns, for instance with hierarchical clustering or by a summary value, so similar items sit next to each other and blocks of high and low values appear.
- **Fine when:** Keep the natural order when rows or columns have one that matters to the reader, such as time, age groups, ranks or a fixed geographic sequence.
- **Read more:** https://www.data-to-viz.com/graph/heatmap.html

### Beware of overplotting

- **Look for:** A scatterplot with hundreds or thousands of opaque, fairly large dots that merge into a solid area, so density differences and sub-clusters inside the cloud are invisible.
- **Fix:** Use smaller, semi-transparent dots, or switch to a 2D density plot, hexbin or 2D histogram so that dense areas stand out.
- **Fine when:** Not an issue when the number of points is small enough that dots rarely overlap, or when the goal is only to show the overall range and outliers.
- **Read more:** https://www.data-to-viz.com/caveat/overplotting.html
