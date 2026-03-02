This script will temporarily pack and move a study directory on Saga to NIRD. This is typically done when you have a break in analysing a dataset, and will pick it up again at a later date. The stashing is then done to ensure that the user is not taking up unnecessary disk space while the analysis is on hold. The script will also delete the activated data associated with the study. The script is used as follows:

```
freeze_study.sh <study_dir> <project_dir>
```

The script will create a tarball of the study directory, run integrity checks, and move it to NIRD for short-term storage. It will also create a stash log in the project directory.