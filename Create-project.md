The `create_project.sh` script will generate a directory in `PROJ_DIR`, defined in the configuration. This directory is conceptually the topmost directory that is used to group all studies related to the project. The script will also populate the project directory with necessary log files. The project readme needs to be created as `project_readme.txt` in the `TEMPLATE_DIR`, defined in the configuration, for the script to properly function. This allows the administrator of the system to set necessary information in the readme, tailored to their own setup. Lastly, the script creates a `creation.txt` file, which logs which user created the directory, and when.

Usage:

```
create_project.sh -p <projectNumber_projectName>

Flags:
-p PROJECT_NAME     Name of the project in format: projectNumber_projectName
-h                  Print help message

```

Note that the two elements, projectNumber and projectName are mandatory. No underscores are allowed within each of these elements. The project number should preferably be internal project numbers, but can also be set to reflect other things.

Example:
If the project name is "Cool Project" and the internal project number is "11111", then the resulting naming convention would be:

`11111_coolproject`

Always check if there is an existing project directory for your project before you use this script. The script will stop if it detects that the
directory you want to create already exists. However it will not detect deviations of the same project name. Thus, make sure you have checked if
a directory has already been created for your project.