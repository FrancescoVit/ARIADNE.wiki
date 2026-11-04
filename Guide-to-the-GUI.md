This page illustrates the graphical user interface (GUI) of ARIADNE. As of version 4.3, the left-hand navigation sidebar is organized in two groups, besides the "Home" landing page: **MINOTAUR DATABASE** (the "Overview" and "Analysis" tabs, described below and present since the earliest versions of the app) and **SOIL MONITORING LAW** (a newer "Overview" tab and a "Scenario testing" tab, covering the EU Soil Monitoring Law - Directive (EU) 2025/2360 - described in its own section further down this page). The screenshots below are annotated with numbered markers; the text refers to each marked area by its number in square brackets.

![ARIADNE Home page, with the sidebar showing the MINOTAUR DATABASE and SOIL MONITORING LAW groups](images/GUI0.png)

## The MINOTAUR database section

### The Overview section

All sections of ARIADNE share the same layout: a black navigation sidebar on the left [1], which can be collapsed and lets you move between sections, and a main area for filters, plots and results [2].

![Overview tab of the MINOTAUR database section, with numbered areas](images/GUI1.png)

The **Overview** section lets you filter samples on a set of parameters (land use, management, country and biota group) [3] and shows how many records match, out of all records with biodiversity data [4]. A plotting area shows the selected records on a map and their count for each Member State [5], and two sliders adjust the latitude and longitude range of the map [6]. The filtering menu [3], like every other section of ARIADNE enclosed in a blue box, can be collapsed and expanded.

The following image shows the filtering menu [3] expanded. Since ARIADNE v4.0 it offers a drop-down filter on land use, a drop-down filter on management, checkboxes to include or exclude each biota group, and a multiple-selection box for the Member States to include (with autocomplete on country names). More filters may be added in future versions. The information boxes [4] then report the number of selected records out of the total. In this example, we selected samples from Italy, France and Germany for which macrofauna data are available.

![Sample selection filters, expanded](images/GUI2.png)

In short, the **Overview** section is where you select the records of interest and check where they are located. The same selection also defines the subset of samples used in the **Analysis** section: every analysis and plot there is computed only on the records selected by the **Overview** filters.

### The Analysis section

The **Analysis** section displays a set of statistical analyses and visualizations for the records selected in the **Overview** section. Here you can explore biodiversity and ecological indices for the different levels of soil biota [1], each in its own collapsible box.

![Analysis tab, with one collapsible box per biota group](images/GUI3.png)

The example below shows the analysis for mesofauna; the other boxes look the same once expanded. For mesofauna a single biodiversity index is available, the QBS-ar index (more information on this index [here](https://doi.org/10.5281/zenodo.7041393)).

![Mesofauna QBS-ar index by land use: boxplot, summary table and statistical tests](images/GUI4.png)

Data are shown as a boxplot [1] and a table [2]. The table summarizes the distribution: percentiles (10th, 12.5th, 25th, 50th, 75th, 87.5th and 90th), minimum, maximum, average and number of records. The data can be explored against different explanatory variables (i.e. metadata), chosen from a drop-down menu [3]; each level of the chosen variable becomes a group in the plot, the table and the statistics. Here the "Land use" variable is used, with three levels: "arable land", "grass land" and "permanent crop", which therefore appear in both the boxplot [1] and the table [2]. A Kruskal-Wallis test checks for overall differences between the groups [4], and pairwise tests between levels are shown in [5].

If a numerical explanatory variable is selected [1], the output changes, as in the following image: the data are shown as a scatterplot [2]. In this case you can optionally draw a line at a chosen threshold value, to explore scenarios. The table [3] then has a single row describing the distribution of the index, and the results of Pearson and Spearman correlations are reported in [4].

![Mesofauna QBS-ar index against pH: scatterplot, summary table and correlations](images/GUI5.png)

## The Soil Monitoring Law section

This section was added after version 4.0 and covers the EU Soil Monitoring Law (Directive (EU)
2025/2360), the first Union-wide legal framework for monitoring, assessing and managing soil
health. It is independent from the MINOTAUR database section above: it does not require any
filtering/selection to have been made in the "Overview" tab, although its "Scenario testing" tab
can optionally reuse that selection (see below). No screenshots are available yet for this
section - it is documented here in text only.

### SML Overview

A reference/informational tab, not an interactive one. It summarizes the Directive itself (scope,
timeline, objectives) and reproduces its Annex I table of soil descriptors, grouped into the four
parts defined by the Directive:

- **Part A** - descriptors whose healthy-soil criteria are fixed directly by the Directive at EU
  level (e.g. electrical conductivity below 4 dS/m).
- **Part B** - descriptors for which each EU Member State must set its own numeric threshold
  within the framework the Directive establishes (e.g. extractable phosphorus).
- **Part C** - descriptors the Directive requires Member States to measure, but without any
  associated threshold (e.g. the mandatory DNA metabarcoding for fungi and bacteria, and several
  optional soil biodiversity indices - this is where MINOTAUR's own strengths lie).
- **Part D** - soil sealing and soil-removal indicators, tracked over time rather than against a
  threshold.

For every descriptor, the table also shows an "Existing national precedent" column: a clickable
count (out of the 27 EU Member States) that opens a pop-up listing which countries were found, in
an unverified AI-assisted research pass (Sept-Oct 2026), to already have *some* national
legislation touching that variable - in any legal domain, not necessarily soil law, and
independent of the Soil Monitoring Law itself. This is explicitly flagged in the app as a lead to
verify against the official source, not a citable fact, and deliberately carries no numeric
thresholds (the legislative landscape across states is too inconsistent in units and methods to
present as comparable figures). A final column shows whether MINOTAUR has an equivalent variable
for each descriptor, with footnotes where the match is only partial (e.g. MINOTAUR records a
single bulk density value that does not distinguish topsoil from subsoil).

<!-- Screenshot needed: the Annex I descriptor table (Part A/B/C/D rows), ideally with the
national-precedent pop-up open for one row - e.g. click the "x/27" link next to "Bulk density
(subsoil)" - so both the table and the modal's country list are visible in the same image. -->

### Scenario testing

An interactive tool for defining and comparing "healthy soil" threshold scenarios against Part A/B
of the Annex I table above, and for checking how real or hypothetical samples classify against
them. The tab is organized top to bottom as:

1. **Part A - fixed EU-level criteria**: a read-only table of the three Part A thresholds
   (electrical conductivity, SOC/clay ratio, bulk density), identical for every scenario since the
   Directive fixes them at EU level.
2. **Part B - your threshold scenarios**: up to 8 user-defined scenarios (one colour each), each
   setting a numeric threshold for the Part B variables (extractable phosphorus, soil erosion
   rate, water holding capacity, saturated hydraulic conductivity, air capacity, SOC stock) via the
   "+ Add scenario" button. A scenario only appears in the plot below once all six values are
   filled in.

   <!-- Screenshot needed: the Part A table together with the Part B scenario builder, with at
   least two scenarios filled in (so their different legend colours are visible). -->
3. **Upload your own samples**: optional, session-only (never written to disk or shared). Either
   upload a CSV of samples (a template is downloadable from this box; any extra categorical column
   beyond the SML variables becomes available further down as a way to colour/group samples), or
   use the **"Use current MINOTAUR samples selection"** button to classify whichever MINOTAUR
   sampling points are currently selected by the "Overview" tab's filters (land use, management,
   country, biota group) instead of uploading a file - since MINOTAUR's coverage of SML variables
   is sparse, many samples typically come back "undetermined", which reflects the data rather than
   an error. The **"Clear sample data"** button drops whichever source is active, returning to a
   view of just the scenarios/thresholds with no sample data loaded. Uploading a new file always
   switches the source back to that file.

   <!-- Screenshot needed: this box right after clicking "Use current MINOTAUR samples selection",
   so the status line underneath (e.g. "Using N MINOTAUR sampling point(s)...") is visible next to
   the "Clear sample data" button. -->
4. **Healthy soil space**: plots the scenarios' thresholds against each other and, if loaded,
   against the sample data - as a radar/spider chart (overlaid or side-by-side per scenario),
   a histogram, or a violin plot depending on sample count and user choice, with samples
   optionally coloured/grouped by a chosen metadata column.

   <!-- Screenshot needed: the radar/spider plot with 2-3 scenarios and some sample points plotted
   (coloured by a chosen metadata column, e.g. land use), with the plot-type selector and
   colour/group-by dropdown visible above it. -->
5. **Sample classification per scenario**: a table reporting, per scenario and per variable, how
   many samples meet (green), fail (red) or cannot be evaluated for (grey) each threshold. It has
   an "Aggregated" view (pooling all samples), a "Detailed" per-sample view, and - once a
   colour/group-by column is chosen - a per-category breakdown.

   <!-- Screenshots needed (two): this table once in "Aggregated" view and once in "Detailed" view,
   each showing the green/red/grey colour coding clearly. -->
