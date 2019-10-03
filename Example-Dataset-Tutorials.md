# Example dataset tutorials

The input files for the dataset used in omicplotr for generation of the supplemental figures 1 and 2 in the manuscript can be here: [dataset](www/PRJEB21446_data.txt) and [final_metadata.txt](www/final_metadata.txt).

Using the example datasets provided with `omicplotR`, these tutorials will run through usage examples as well as briefly describing the biological significance in each case. For more information, see the papers cited.

## Selex

The first example dataset is the SELEX dataset from:

```
McMurrough TA, Dickson RJ, Thibert SMF, Gloor GB, Edgell DR. Control of catalytic efficiency by a coevolving network of catalytic and noncatalytic residues. Proceedings of the National Academy of Sciences. 2014 Jun 10;111(23):E2376–83.
```

This dataset is a selective growth-type experiment (SELEX). It is a single gene library of a LAGLIDADG homing endonuclease that contains 1600 sequence variants at 4 codons, with seven indepedent growths of the library performed under both selective and non-selective conditions. The wild-type gene provides resistance to a DNA gyrase toxin.

To use this dataset, click the Example dataset tab and check the box.

![selex choice](www/selex_dataset_choice.png)

You can then go back to the Data, and click `Check data` to view what the table looks like in the main panel. The table is scrollable on the x-axis when there are too many samples to show on the page.

![selex show data](www/selex_show_data.png)

A typical first step after obtaining a counts table in sequencing analysis (whether it's SELEX experiments, 16S rRNA gene sequencing, metagenomics, etc...) is to perform principal component analysis (PCA). In `omicplotR`, this the first step in the pipeline. The reason for this is that a PCA biplot is an excellent method to visually estimate whether there is a difference between groups or not. If there is a strong difference between conditions, you would expect to see separation of the samples belonging to those conditions on the first component.

The two groups in this dataset are organized by column, where the first 7 columns are the samples grown under non-selective groups ("NS") and the last 7 columns are the samples grown under selective conditions ("S"). Below is summarized the sample names for each condition.

|Non-selective|Selective|
|:----:|:----:|
|X1_ANS|X1_AS|
|X1_BNS|X1_BS|
|X1_CNS|X1_CS|
|X1_DNS|X1_DS|
|X2_ANS|X2_AS|
|X2_CNS|X2_CS|
|X2_DNS|X2_DS|

Clicking the `PCA biplots` tab will automatically do the calculations and generate a PCA biplot.

![selex biplot](www/selex_biplot.png)

Having many samples may cause difficulty reading the sample names. Opacity and size and be changed by click on the `Options` sub tab, and the arrows can be removed as well.

![selex biplit options](www/selex_biplot_options.png)

There are two strongly separated groups on the 1st component that explains > 50% of the variance in the dataset, corresponding to the non-selective and selective conditions. This is a strong indication that there is a large difference between the conditions.

**After generating this plot, if there is no distinct separation between your groups in your own dataset (i.e., the sample names in different conditions appear randomly interspersed), this is evidence that there is very little or no difference between your conditions.** A PCA biplot is a very useful tool to visually estimate whether there is a strong difference or no difference at all between your conditions.

Since we do have strong separation in this dataset, we can test for which features are differentially abundant using `ALDEx2` package. Click on the `Effect plots` page to do this.

Currently, the release version requires you to either order your dataset by conditions (i.e., first 10 columns are samples from condition x, and the next 10 are from condition y), or to upload a metadata file to describe the conditions by samples. If you install the [development branch](https://github.com/dgiguer/omicplotR/wiki), you can select your conditions manually by inputting column names, this will be released in the next version of Bioconductor. For the purpose of this tutorial, I will demonstrate how to do all options.

**Using order of columns**

The first way in the SELEX dataset is to select conditions using the ordering of the columns. The selex dataset has been included in order, where the first 7 are the Non-selective condition and the last 7 are the Selective condition. Input 7 and 7 in the provided space, and click `Generate effect plot`. Calculations may take several minutes, depending on the speed of computer. A progress bar should appear to keep you informed. **This method of choosing conditions will be deprecated in the next Bioconductor release. It has been updated to be easier (don't need to order your columns before running omicplotR) and more intuitive in the development version, to be released October 2019**. You can also install the development version by following the instruction on the Wiki. The Github development version is recommended. For now, here is what is should look like:

![selex manual](www/selex_effect_plot_manual.png)

**Using metadata**

You can create metadata table for your data to describe the conditions, and use this to describe the conditions. The ordering does not matter, but the sample names **must match exactly**. If you only have condition metadata (such as in this case), the table should look like this. You can download a working example [here](www/selex_metadata.txt)

|SampleId|Condition|
|:-------:|:------:|
|X1_ANS|Nonselective|
|X1_BNS|Nonselective|
|X1_CNS|Nonselective|
|X1_DNS|Nonselective|
|X2_ANS|Nonselective|
|X2_CNS|Nonselective|
|X2_DNS|Nonselective|
|X1_AS|Selective|
|X1_BS|Selective|
|X1_CS|Selective|
|X1_DS|Selective|
|X2_AS|Selective|
|X2_CS|Selective|
|X2_DS|Selective|

Using this as the metadata file, input this as the metadata file and click the "From metadata" radiobutton. For group 1, choose "Nonselective" and for group 2, choose "Selective" following parameters are selected and will generate an Effect Plot.

![selex_metadata_effect](www/selex_effect_metadata.png)

**Using the development version manual mode**

This feature is available only in the development version (i.e., master branch on Github). Follow the wiki to install.

This method allows users to select the columns that belong in each condition by their column number. A pop-up allows users to select by looking at the column names and corresponding column number. The pop-up is accessible by click `Select column for effect plot`. If you find any bugs or have ideas to make this better, please report them by submitting an issue!

![selex manual column selection](www/manual_column_selection.png)

## Biological Significance of the SELEX dataset.

From the effect plot we can see several features that are highly enriched in the Selective condition. In the context of this study, these features represent the mutants of the gene library that conferred a better ability to bind and cleave the recognition site of the toxic plasmid, allowing the relative abundance of these cells to increase. All possible codons are reported as a heatmap in Supplementary Figure 3. This dataset is a great example of what the differential expression looks like when you have massive differences in the conditions. The large effect sizes mean that the cells have massive increases in relative abundance. By inspecting the raw counts after clicking "Check data", you can see that relative to other features, these features have many fold more reads. These genes variants are much better at cleaving the recognition site of on the pTox plasmid in the selective conditions. For more information, see the paper.

## Vaginal dataset

The second example dataset provided is a 16S rRNA gene sequencing experiment that was done to characterize changes in the vaginal microbiome following oral antimicrobial and probiotic treatments. This dataset contains and OTU table, as well file with associated metadata. Below is the paper:

```
Macklaim JM, Clemente JC, Knight R, Gloor GB, Reid G. Changes in vaginal microbiota following antimicrobial and probiotic therapy. Microbial Ecology in Health & Disease. 2015 Aug 14;26(0):1–9.
````

The first step will to visualize the PCA biplot. Since we have associated metadata for these samples, we can generate a coloured biplot to easily visualize which samples belong to which group. This is especially useful when there are many samples, such as in this dataset.

Click `Vaginal dataset` under the `Example Data` sub-tab to select this dataset. You can inspect the metadata by clicking `Check Metadata` under the `Data sub-tab on the left, and clicking the `Metadata` sub-tab on the right.

To create a coloured biplot, click on coloured Biplot, and click on the `Options` sub-tab in the side bar panel. From the drop-down menu, select `study`. This is categorical data, so click on the "Nonnumeric metadata" radiobutton. Here, we can choose to examine biologically meaningful groups, in this case, we will examine different disease states (healthy - `b_cont`, vulvovaginal candidiasis - `b_vvc`, and bacterial vaginosis - `b_bv`).

 We will filter the samples to visualize only the samples that fit into the 3 studies (there are a few samples without metadata - these are coloured black). To filter the samples by metadata, click the `Filter by metadata values` button under the `Options` sub-tab of the side bar panel. A drop down menu will automatically be populated with the values detected in that colour. Enter `b_cont`, `b_vvc`, and `b_bv` as the selected values, and click `Update Filter`. This will automatically filter the samples by those groups. If the filter needs to be reset, click `Reset Filter` in the pop up menu.

![bv filter metadata](www/bv_filtered_metadata.png)

After the filtering, the coloured biplot will be re-plotted as below (black sample names are removed).

![bv filtered biplot](www/bv_filtered_biplot.png)

With this PCA biplot, although there is a low % variance explained on the 1st component, we can see general clustering of the samples. The bacterial vaginosis samples appear to drive the most variance, while there is some clustering between the vulvovaginal vaginosis samples and the healthy.

We can further investigate the differences between the healthy and disease state by performing differential expression analysis using `ALDEx2`. To compare the healthy group against the bacterial vaginosis group, select the conditions from the metadata by clicking the "From metadata" radiobutton. For the column, select `study`, for group 1 select the bacterial vaginosis group (`b_bv`), and for group 2 select the healthy `b_cont`. Click the "Generate effect plot" button. By hovering your cursor over point on the graph, you can identify features that are differentially expressed. In this case, the 1, 3, 17, 43 have a significantly different effect size above 1. **Note: statistical significance does not always imply biological significance.** Although are the red points are statistically significant, it is up to the user to determine if they are biologically significant (i.e., is there a big enough difference?).

![bv effect](www/bv_effect.png)

## Biological Significance

In this example, we have identified at least 4 OTUs as differentially abundant between the healthy and bacterial vaginosis group. The OTUs that were enriched in the healthy group correspond to *Lactobacillus crispatus*, *Gardnerella vaginalis*, *Lactobacillus vaginalis* and *Lactobacillus (unclassified)*. This corresponds to the clustering found in Figure 1 of the paper, where a large fraction of the samples with bacterial vaginosis had a low proportion of Lactobacillus and a greater proportion of *Gardnerella*. This dataset is a great example to show how to use associated metadata to filter a dataset for biologically meaningful groups. In this case, the PCA biplot shows variation driven by the bacterial vaginosis group, which we see in the effect plot may be associated with differences in the relative abundance of several Lactobacillus species.