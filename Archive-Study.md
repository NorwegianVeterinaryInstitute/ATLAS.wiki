The archive study script will ensure proper long-term archiving of a complete study. This is typically done when for example a paper review has been completed, or if this years ring test analysis is done. The script is used as follows:

```
archive_study.sh -s <study_dir> -p <project_dir>

Flags:
-s STUDY_DIR    Name of the study directory to archive
-p PROJECT_DIR  Name of the project directory containing the study
-h              Print help message
```

Before archiving, the `sandbox` directory has to be deleted. The script will stop if it detects the `sandbox` directory, asking you to delete it. The script will also looks for the `data` and `results` directories. If they are missing, the script will stop. Also note that all unnecessary intermediate files should be deleted before archiving, to reduce the size of the final archived tarball. The script will give out a warning if the produced tarball is very large, encouraging you to remove more intermediate files. Lastly, the transfer is logged in an archiving log in the archive directory.