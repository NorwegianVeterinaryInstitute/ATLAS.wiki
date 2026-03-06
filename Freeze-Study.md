This script will temporarily pack and move a study directory on Saga to NIRD. This is typically done when you have a break in analysing a dataset, and will pick it up again at a later date. The stashing is then done to ensure that the user is not taking up unnecessary disk space while the analysis is on hold. The script will also delete the activated data associated with the study. The script is used as follows:

```
freeze_study.sh -s <study_dir> -p <project_dir>

Flags:
-s STUDY_DIR    Name of the study directory to freeze
-p PROJECT_DIR  Name of the project directory containing the study
```

The script will create a tarball of the study directory, run integrity checks, and move it to NIRD for short-term storage. It will also create a stash log in the project directory.