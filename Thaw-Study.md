When you want to start analysing a dataset that has been stashed, you can use this script to thaw the study. The script will ensure that all data associated with the study will be properly reconstituted in the exact same form as before the stashing. The script is used as follows:

```
thaw_study.sh -s <study_dir> -p <project_dir>

Flags:
-s STUDY_DIR     Name of the study directory to thaw
-p PROJECT_DIR   Name of the project directory to restore the study to
-h               Print help message
```

When running the script, it will log the un-stashing of the study within the project directory.
