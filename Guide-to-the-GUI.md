In this section, we will illustrate the graphical user interface (GUI) of ARIADNE. As of version 4.3, the left-hand navigation sidebar is organized in two groups, besides the "Home" landing page: **MINOTAUR DATABASE** (the "Overview" and "Analysis" tabs, described below and present since the earliest versions of the app) and **SOIL MONITORING LAW** (a newer "Overview" tab and a "Scenario testing" tab, covering the EU Soil Monitoring Law - Directive (EU) 2025/2360 - described in its own section further down this page). Following you will find some screen-shot from the application, with numbers annotation for the different section that will be explained in the text of this wiki, noted as numbers in square brackets.

*Note: the screenshots below predate the sidebar's two-group layout and the Soil Monitoring Law section - they still accurately show the "Overview"/"Analysis" content itself, just not the current sidebar grouping around them.*

<!-- Screenshot needed: the left-hand sidebar, expanded, showing (top to bottom) the "Home" item,
then the "MINOTAUR DATABASE" header with its two items ("Overview", "Analysis"), then the
"SOIL MONITORING LAW" header with its two items ("Overview", "Scenario testing") - to replace/
supplement GUI1.png below, which only shows the sidebar as it was before this grouping existed. -->

## The MINOTAUR database section

### The Overview section

Generally, all sections of the ARIADNE application are organized with a black navigation bar on the left [1], which is collapsible and provides a menu for navigation between the different sections, and a filtering/plotting/result displaying area [2]. 

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI1.png)

The **Overview** section has  has the aim of allowing for sample filtering on a set of parameter (i.e. land use, management, state, and biota group) [3] and of showing the resulting number of records, respect to total records for which biodiversity data are available [4], as well as a plotting area showing positioning on map of selected records and the count of selected records for each Member State [5]. In addition, sliders can be used to adjust latitude and longitude ranges of map visualization [6]. The filtering menu [3], and any other sections in ARIADNE enclosed in blue boxes can be collapsed and expanded. 

The following image displays the content of the filtering menu [3] when expanded. In this menu, further filtering could be implemented in the future application version. In ARIADNE v4.0 we implemented a drop-down filtering on land use, a drop-down filtering on management, a multiple checkbox filtering on biota group to be included or excluded, and a multiple selection box for the Member State to be included (here auto complete of state name is enabled). Information boxes [4] show the results of selected records respect to total records. In this example, we filtered for samples from Italy, France and Germany, for which data on macrofauna are available.  

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI2.png)

The **Overview** section has the objective of generally allowing for filtering/selection of desired records, and for an evaluation of their geographical positioning. Moreover, it also has the objective of setting the subset of samples on which to perform further analysis collected in the **Analysis** section. All analysis and visualization included, in fact, will be performed on the records subset that is selected by filters in the **Overview** section. 

### The Analysis section

The **Analysis** section has the aim of displaying a selected set of statistical analysis and visualizations, for the subset of records that were selected in the **Overview** section. This section is organized in sub-section, or tabs, depending on the type of data analyzed. The first level of content organization is based on the type of data that is considered, as showed in the following image. The first level of organization divides the data by its typology [1]  

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI3.png)

Within each data type, the second level of organization is based on the biota level considered for analysis [2]. For each measurement tabs, in fact, different collapsed blue boxes will be displayed, each of which reports data of a specific level of soil biota.

Here an example of the analysis displayed fo mesofauna, but that is visually similar to each of the collapsed boxes. In this example, a single biodiversity index was collected: the QBS-ar index (for more information on this index see [here](https://doi.org/10.5281/zenodo.7041393)).

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI4.png)

Data are reported in the form of a boxplot [1] and table [2], the latter reporting numerical value of the data distribution: different percentiles (10th, 12.5th, 25th, 50th, 75th, 87.5th, and 90th), minimum value, maximum value, average, and number of records. The data can be explored based on different explanatory variables (i.e. metadata), which can be selected by a dropdown menu [3]. The different levels of explanatory variable for selected measure are used in visualization and statistic for comparison. Here, the “Land use” explanatory variable is used, which is composed by three levels: “arable land”, “grass land” and “permanent crop”. Consequently, those same categories are reported in boxplot visualization [1] and in numerical table report [2]. Moreover, a Kruskal Wallis test for overall statistical differences of selected measure based on explanatory variable is performed [4] and a pairwise test between different levels of the explanatory variable is visualized in [5]  

If a numerical explanatory variable is selected [1] also the kind of output displayed changes, like in the following image, and a scatterplot like visualization is reported [2]. In those cases, the user can optionally visualize a line on the plot for a specific threshold value, for scenario exploration. Moreover, the table reported in [3] will only have one level generically reporting the numerical value of variable distribution, and results of Pearson and Spearman correlation will be reported in [4] 

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI5.png)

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
