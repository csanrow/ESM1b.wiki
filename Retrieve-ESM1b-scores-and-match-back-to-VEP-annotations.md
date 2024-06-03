ESM1b ([paper](https://www.nature.com/articles/s41588-023-01465-0), [visualization tool](https://huggingface.co/spaces/ntranoslab/esm_variants)) is a 650-million-parameter protein language model able to predict all ~450 million possible missense variant effects in the human genome.
# Using Google Colab

This program requires Ensembl Variant Effect Predictor [(VEP)](https://github.com/samanthaleejensen/VEP/wiki) annotations as an input file.

An [example file](https://drive.google.com/drive/folders/1dMUvdxTmHDdlTdraov8LQWz3miLvw5d3?usp=sharing) of VEP annotations called "ESM1b_test_vep.txt" along with associated data files can be used to test implementation. It includes 36 risk variants for coccidioidomycosis compiled from previous literature by Samantha L. Niles-Jensen.

You can view the original Google Colab notebook [here](https://colab.research.google.com/drive/1SPfVv_gy1vQqoIQb1SWdFj7F2Jpb81bc?usp=sharing).

Download the .ipynb from this repository and upload it onto your personal Google Drive to use. Run each cell by pressing the "play" button on the upper-left corner and follow the prompts in the notebook. 

At cell [2], there are variables that need user input. For `filepath`, please replace the filepath after "MyDrive/" with the folder where you will be uploading all your data. For `filename`, please replace the quoted text with the filename of your outputted VEP annotations.

```
filepath = "/content/drive/MyDrive/data/arboleda/"
filename = "ESM1b_test_vep.txt"
```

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

# get_variant_scores.py on Hoffman2

Download the results from BioMart and upload them to your Google Drive data folder. Run cell [3] to get a final list of all UniProtKB IDs associated with your variants called "run_ESM1b.csv". Download it from your Google Drive data folder and upload it onto Hoffman2 where you will use `get_variant_scores.py` to retrieve the ESM1b scores. First, request a node immediately after logging onto Hoffman2 so that the python program runs properly.

```
qrsh -l h_rt=12:00:00,h_data=20G
```

The python code may be prompted like so, where `$output` and `$uniprot_id` are replaced with the appropriate filepaths and filenames:
```
module load python
python /u/project/arboleda/DATA/OTHER/ESM1b_scores/get_variant_scores.py -o $output $uniprot_id
```

Alternatively, you may use `get_ESM1b.sh`. This program will also allow you to submit a job to Hoffman2 in the case that your input file is too large and requires a longer time to retrieve the data. Download the .sh file from the repository and upload it onto your personal directory on Hoffman2. Edit the file using `vim get_ESM1b.sh`. Press the `i` key on your keyboard to enter "INSERT" mode and use arrow keys to navigate.

Replace the text following `dir=` with the filepath of your personal directory on Hoffman2.
```
dir=/u/project/arboleda/bruin/
```

The first lines of the file will allow you to submit a job and receive an email notification once it is finished.
```
#!/usr/bin/bash
#$ -cwd
#$ -N ESM1b_job
#$ -l h_data=8G,h_rt=24:00:00
#$ -M bruin@g.ucla.edu
#$ -m bea
```
Replace the email following `#$ -M` with your personal email.

Once finished editing, press the `esc` key. Then, press `:wq` on your keyboard to save changes. Run the program with the following:
```
./get_ESM1b.sh
```
If the program takes too long to finish running, you may want to submit a job.
```
qsub get_ESM1b.sh
```

If using `get_ESM1b.sh`, your output will be called "ESM1b_scores.csv". This file can be uploaded to your Google Drive data folder and cell [4] can be run immediately. Otherwise, if your output is NOT labeled "ESM1b_scores.csv", you must edit the following code in the Google Colab notebook with the correct name of your output file before running it.
```
ESM1b_scores = pd.read_csv(filepath + "ESM1b_scores.csv")
```

After running cell [4], your VEP file will appear in your Google Drive data folder with the additional column for ESM1b scores.