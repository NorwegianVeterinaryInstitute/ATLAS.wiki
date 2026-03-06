The `activate_data.sh` script is used to activate data for analysis, or in other words, transferring raw sequencing data from a storage directory to `ACTIVE_DATA_DIR`, defined in the configuration. The script has two main functionalities, the normal data activation mode, and the `append` mode.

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
### Flag explanations
#### `-c INPUT_CSV`
The input csv has to be a comma-separated text file with a header line, containing two columns, one for sample ID, and one for tarball path. All paths have to be absolute. The script will loop through this file and identify read files in the tarballs based on partial-matching to the respective sample ID, and file endings of `fq.gz` or `fastq.gz`. Thus, it is important that the sample IDs exactly match some part of the read file names, otherwise the script will output them in the `missing_samples.csv` file.

In the example below, sample 1 and two are located in the same tarball, while sample 3 is in a different tarball.
```
id,tarball
sample1,/path/to/tarball1.tar
sample2,/path/to/tarball1.tar
sample3,/path/to/tarball2.tar
```

#### `-d OUTPUT_DIR`
The naming convention of the output directory is mandatory. No underscores are allowed within each element in the name. Here, `project` refers to the name of the overall project directory (only the name, the second element of the directory name). The second element, `study`, refers to the name of the study where this data is to be used, see under the `create_study.sh` documentation. Lastly, the YYYYMMDD is the date of creation, in that exact order. The script will stop and provide an error message if the date is formatted wrong.

#### `-p PROJECT_DIR`
Only used with `-a`, append mode. The name of the project connected to the data is supplied here.

#### `-a` 
Activates append mode. Must be supplied along with `-p`.

### Normal mode
The script will take a `csv` file as input, as well as a data directory name. It will then generate this directory in `ACTIVE_DATA_DIR`, defined in the configuration, followed by identification and safe transfer of read files from the paths defined in the `csv` file. The script will count the expected number of read files from the input `csv`, and output any missing samples in `missing_samples.csv`. Lastly, the script will populate the created active data directory with log files including information on who created it and when, as well as which project and study the data is connected to. A copy of the input `csv` file is also included in the directory. 

### Append mode
In append mode, activated with the flag `-a`, the script will append the reads defined in the input `csv` to an existing data directory connected to a study. In append mode, the project name must be supplied with the flag `-p`, along with the existing data directory name with `-d`. The script will compare the input `csv` with the previously used input `csv` and look for duplicates. If duplicates are detected, the script will stop and print the duplicated lines. After successful transfer of the additional read files, an `append_log.txt` file is generated and added to the existing data directory and the study directory, as well symbolic links to the additional reads in the study directory.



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