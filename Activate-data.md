The `activate_data.sh` script will take a `csv` file as input, as well as a study name. It will then generate a directory in `ACTIVE_DATA_DIR`, defined in the configuration, followed by identification and safe transfer of read files from the paths defined in the `csv` file. The script will count the expected number of read files from the input `csv`, and output any missing samples in `missing_samples.csv`. Lastly, the script will populate the created active data directory with log files including information on who created it and when, as well as which project and study the data is connected to. A copy of the input `csv` file is also included in the directory.

### Usage
```
activate_data.sh -c <csv> -d <project_study_YYYYMMDD> -p <project_dir> -a -h

Flags:
    -c INPUT_CSV      Path to CSV file containing sample names and tarball paths
    -d OUTPUT_DIR     Output directory name in format: project_study_YYYYMMDD
    -p PROJECT_DIR    Name of the project directory (optional, to be used with append mode)
    -a                Append mode (optional)
    -h                Show this help message
```

### Input csv
The input csv has to be a comma-separated text file containing two columns, one for sample ID, and one for tarball path. All paths have to be absolute. The script will loop through this file and identify read files in the tarballs based on partial-matching to the respective sample ID, and file endings of `fq.gz` or `fastq.gz`. Thus, it is important that the sample IDs exactly match some part of the read file names, otherwise the script will output them in the `missing_samples.csv` file.

In the example below, sample 1 and two are located in the same tarball, while sample 3 is in a different tarball.
```
id,tarball
sample1,/path/to/tarball1.tar
sample2,/path/to/tarball1.tar
sample3,/path/to/tarball2.tar
```

The naming convention of the output directory is mandatory. No underscores are allowed within each element in the name. Here, `projects` refers to the name of the project directory created over (only the name, the second element of the directory name). The second element, `study`, refers to the name of the study where this data is to be used, see under the `create_study.sh` documentation. Lastly, the YYYYMMDD is the date of creation, in that exact order. The script will stop and provide an error message if the date is formatted wrong.

### Output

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
|- data.csv
|- (missing_files.csv)
```

The `data.csv` file is a copy of the input csv used with the script. This is to ensure proper documentation and that the files can be reconstituted during freezing and thawing. The `info.txt` file holds information on who created the directory, which project it is under, and what study it is connected to.