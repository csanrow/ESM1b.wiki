ESM1b ([paper](https://www.nature.com/articles/s41588-023-01465-0), [visualization tool](https://huggingface.co/spaces/ntranoslab/esm_variants)) is a 650-million-parameter protein language model able to predict all ~450 million possible missense variant effects in the human genome. It is particularly helpful for supplementing variant annotations to determine pathogenicity.

# Using Google Colab

An example file of VEP annotations is uploaded to this repository and can be used to test implementation. It includes 36 risk variants for coccidioidomycosis compiled from previous literature by Samantha L. Niles-Jensen.

Download the .ipynb from this repository and upload it onto your personal Google Drive to use. Run each cell by pressing the "play" button on the upper-left corner and follow the prompts in the notebook. 

At cell [2], there are variables that needs user input. For `filepath`, please replace the filepath after "MyDrive/" with the folder where you will be uploading all your data. For `filename`, please replace the quoted text with the filename of your outputted VEP annotations.

`filepath = "/content/drive/MyDrive/data/arboleda/"`

`filename = "ESM1b_test_vep.txt"`

# BioMart settings

After running cell [2], a file will appear in your Google Drive data folder called "biomart.csv". This file must be uploaded onto [BioMart](http://useast.ensembl.org/biomart/martview/) to find the UniProtKB IDs that VEP missed. Enter the following settings:

```
Ensembl Genes 112 > Human genes (GRCh38.p14)

Filters > Gene > Input external references ID list [Max 500 advised] > Protein stable ID(s) [e.g. ENSP00000000233] > Choose File > biomart.csv

Attributes > Gene > Ensembl > Protein stable ID

Uncheck Gene stable ID, Gene stable ID version, Transcript stable ID, Transcript stable ID version

Attributes > External > UniProtKB Gene Name ID, UniProtKB isoform ID

Results > Unique results only > Go
```

# get_variant_scores.py

Download the results from BioMart and upload them to your Google Drive data folder. Run cell [3] to get a final list of all UniProtKB IDs associated with your variants called "run_ESM1b.csv". Download it from your data folder on Google Drive and upload it onto Hoffman2 where you will use `get_variant_scores.py` to retrieve the ESM1b scores.

If using `get_ESM1b.sh`, your output will be called "ESM1b_scores.csv". This file can be uploaded to your Google Drive data folder and cell [4] can be run immediately. Note that you may need to edit the Hoffman2 program with `vim get_ESM1b.sh` with the correct filepaths if you decide to use this program. Otherwise, if your output is NOT labeled "ESM1b_scores.csv", you must edit the following code with the correct name of your output file before running it.

`ESM1b_scores = pd.read_csv(filepath + "ESM1b_scores.csv")`

After running cell [4], your VEP file will appear in your Google Drive data folder with the additional column for ESM1b scores.