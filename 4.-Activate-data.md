The activation script will unpack files from NIRD based on a user-supplied list, and send them to a user-defined directory at `/cluster/shared/vetinst/datasets/wgs`. This script ensures safe unpacking and transfer of files between NIRD and Saga.

To use:
```
activate_data.sh <csv> <project_study_YYYYMMDD>
```
The naming convention of the output directory is mandatory. No underscores are allowed within each element in the name. Here, `projects` refers to the name of the project directory created over (only the name, the second element of the directory name). The second element, `study`, refers to the name of the study where this data is to be used, see under the `create_study.sh` documentation. Lastly, the YYYYMMDD is the date of creation, in that exact order. The script will stop and provide an error message if the date is formatted wrong.
The supplied csv file looks like this:

```
sampleid1,tarballName
sampleid2,tarballName
```

The script will look for the sampleID within the tarball and identify the exact file names from that. It will only match to read files ending in either `fastq.gz` or `fq.gz`. If a file is not found, they will be reported in an output file in the resulting output directory, called `missing_files.csv`.

The resulting output directory will look like this:

```
project_experiment_YYYYMMDD
|
|- sampleid1_R1.fastq.gz
|- sampleid1_R2.fastq.gz
|- sampleid2_R1.fastq.gz
|- sampleid2_R2.fastq.gz
|- info.txt
|- sha512sums.txt
|- reads.csv
|- (missing_files.csv)
```

The `reads.csv` file is a copy of the input csv used with the script. This is to ensure proper documentation and that the files can be reconstituted during stashing and unstashing. The `info.txt` file holds information on who created the directory, which project it is under, and what study it is connected to.