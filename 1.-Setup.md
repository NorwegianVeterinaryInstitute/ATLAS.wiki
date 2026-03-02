ATLAS' paths and variables are set with a configuration file. The scripts assume this file to be located in `$HOME/.config/atlas/config.sh`. Users can also set an alternative path by setting an `XDG_CONFIG_HOME` variable, pointing to a directory containing `atlas/config.sh`.
The file must contain values for the following variables:

```
# Directory paths
PROJ_DIR="<path>"
ACTIVE_DATA_DIR="<path>"
FREEZE_DIR="<path>"
ARCHIVE_DIR="<path>"
TEMPLATE_DIR="<path>"
ARCHIVE_SIZE_THRESHOLD_GB="value"
```

The archive size threshold adjusts the warning threshold for the `archive_study.sh` script.