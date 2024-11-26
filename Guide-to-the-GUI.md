In this section, we will illustrate the graphical user interface (GUI) of ARIADNE. The application is made by two principal sections: the “Overview” and the “Analysis” sections. Following you will find some screen-shot from the application, with numbers annotation for the different section that will be explained in the text of this wiki, noted as numbers in square brackets. 

## The Overview section

Generally, all sections of the ARIADNE application are organized with a black navigation bar on the left [1], which is collapsible and provides a menu for navigation between the different sections, and a filtering/plotting/result displaying area [2]. 

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI1.png)

The **Overview** section has  has the aim of allowing for sample filtering on a set of parameter (i.e. land use, management, state, and biota group) [3] and of showing the resulting number of records, respect to total records for which biodiversity data are available [4], as well as a plotting area showing positioning on map of selected records and the count of selected records for each Member State [5]. In addition, sliders can be used to adjust latitude and longitude ranges of map visualization [6]. The filtering menu [3], and any other sections in ARIADNE enclosed in blue boxes can be collapsed and expanded. 

The following image displays the content of the filtering menu [3] when expanded. In this menu, further filtering could be implemented in the future application version. In ARIADNE v3.0 we implemented a drop-down filtering on land use, a drop-down filtering on management, a multiple checkbox filtering on biota group to be included or excluded, and a multiple selection box for the Member State to be included (here auto complete of state name is enabled). Information boxes [4] show the results of selected records respect to total records. In this example, we filtered for samples from Italy, France and Germany, for which data on macrofauna are available.  

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI2.png)

The **Overview** section has the objective of generally allowing for filtering/selection of desired records, and for an evaluation of their geographical positioning. Moreover, it also has the objective of setting the subset of samples on which to perform further analysis collected in the **Analysis** section. All analysis and visualization included, in fact, will be performed on the records subset that is selected by filters in the **Overview** section. 

## The Analysis section

The **Analysis** section has the aim of displaying a selected set of statistical analysis and visualizations, for the subset of records that were selected in the **Overview** section. This section is organized in sub-section, or tabs, depending on the type of data analyzed. The first level of content organization is based on the type of data that is considered, as showed in the following image. The first level of organization divides the data by its typology [1]  

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI3.png)

Within each data type, the second level of organization is based on the biota level considered for analysis [2]. For each measurement tabs, in fact, different collapsed blue boxes will be displayed, each of which reports data of a specific level of soil biota.

Here an example of the analysis displayed fo mesofauna, but that is visually similar to each of the collapsed boxes. In this example, a single biodiversity index was collected: the QBS-ar index (for more information on this index see [here](https://doi.org/10.5281/zenodo.7041393)).

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI4.png)

Data are reported in the form of a boxplot [1] and table [2], the latter reporting numerical value of the data distribution: different percentiles (10th, 12.5th, 25th, 50th, 75th, 87.5th, and 90th), minimum value, maximum value, average, and number of records. The data can be explored based on different explanatory variables (i.e. metadata), which can be selected by a dropdown menu [3]. The different levels of explanatory variable for selected measure are used in visualization and statistic for comparison. Here, the “Land use” explanatory variable is used, which is composed by three levels: “arable land”, “grass land” and “permanent crop”. Consequently, those same categories are reported in boxplot visualization [1] and in numerical table report [2]. Moreover, a Kruskal Wallis test for overall statistical differences of selected measure based on explanatory variable is performed [4] and a pairwise test between different levels of the explanatory variable is visualized in [5]  

If a numerical explanatory variable is selected [1] also the kind of output displayed changes, like in the following image, and a scatterplot like visualization is reported [2]. In those cases, the user can optionally visualize a line on the plot for a specific threshold value, for scenario exploration. Moreover, the table reported in [3] will only have one level generically reporting the numerical value of variable distribution, and results of Pearson and Spearman correlation will be reported in [4] 

![MINOTAUR project logo](https://github.com/FrancescoVit/ARIADNE/blob/main/src/GUI5.png)
