## Input data

Data input allows tab delimited *.txt* files to be imported.

### Formatting requirements

For both metadata and data, each sample name and OTU name must be unique. 

**Data**  
1. The data file must be a **tab delimited .txt** (this is an option when you click 'Save as' from Excel).
2. The first column must contain gene/OTU identifier.
3. The first row must contain sample identifiers.
4. The last column may contain taxonomic level information, but is not required. If present, it must be labelled 'taxonomy'. **Taxonomy column must have at least four levels, separated by a semi colon, as shown below.**
5. Data table must have all blank rows removed (this may require you to check in a text editor like *Notepad ++* or *Atom* before using the app)

Here is an example of how your data file should look:

![exampledata](www/example_data.png)

**Metadata**  

1. Must be a **tab delimited .txt** (this is an option when you click 'Save as' from Excel).
2. The first column must contain sample identifiers. The sample identifiers must be identical to the data file (not required to be in the same order).
3. The first row must contain phenotypic information.

Here is an example of how your metadata file should look:

![examplemetadata](www/example_metadata.png)

**Example Data**

Alternatively, you can explore omicplotR using example data provided. Click on the *Example data* tab on the side bar to select an example data set. The vaginal dataset has been published by [Macklaim et al. (2015),](http://www.tandfonline.com/doi/full/10.3402/mehd.v26.27799) and includes a metadata table, whereas the 'Selex' dataset has been published by [McMurrough et al. (2014)](http://www.pnas.org/content/111/23/E2376.abstract) but does not include any metadata.

After clicking the checkbox or uploading your data, click *Show data* and *Show metadata* to preview your tables, or continue by clicking 'PCA Biplots' on the navigation bar to begin visualizing your data.
