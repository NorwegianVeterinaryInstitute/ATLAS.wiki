This script will connect the activated data and the initially created project to a specific individual study. A study is a sub-directory of a project, and holds a set of files that are used to ensure reproducibility and easier collaboration. The script is used as follows:

```
create_study.sh -p <project_dir> -d <data_dir>

Flags:
-p PROJECT_DIR    Name of the project directory
-d DATA_DIR       Name of the data directory
-h                Print help message
```

The `project_dir` parameter is the name of the project directory created by the `create_project.sh` script. The `data_dir` parameter is the name of the directory created by the `activate_data.sh` script. Please note that no paths to the directories are needed in the command - the script knows where the directories are located.
The script will generate a study directory inside the project directory given as the first parameter. This study directory has the following structure:

```
study_project_studyname_YYYYMMDD
|
|- data
|  |- sample1_R1.fastq.gz --> /path/to/sample1_R1.fastq.gz
|  |- sample1_R2.fastq.gz --> /path/to/sample1_R2.fastq.gz
|
|- sandbox
|- results
|- scripts
|- README.txt
|- info.txt
|- reads.csv
|- sha512sums.txt
```
The `data` directory holds the symbolic links to the activated data linked to this study. The `sandbox` directory is an area where the user is encouraged to run testing of different pipeline parameters or tools. This directory is meant to be deleted before archiving, so nothing important to the study should be going in here. The `results` directory is where the main results of the study is stored, e.g. the final results used in a paper. These are the main results that one would need to store long-term. The `scripts` directory holds all the scripts used in the study (e.g. slurm scripts). The `README.txt` need to be filled out by the user to provide information on what the study encompasses, who is responsible, etc. The files `info.txt`, `reads.csv` and `sha512sums.txt` are copies of the same files generated in the `activate_data.sh` script. This is to ensure that the files can be reconstituted.
