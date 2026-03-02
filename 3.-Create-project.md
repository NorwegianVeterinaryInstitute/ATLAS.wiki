The first script is the `create_project.sh` script. This will generate a project directory in `~/nn9305k/projects` and populate it with necessary log files. The project directory is the top-most directory that is used to group all studies related to the project.

Usage:

```
create_project.sh <projectNumber_projectName>
```

Note that the two elements, projectNumber and projectName are mandatory. No underscores are allowed within each of these elements. The project number should preferably be the internal NVI project number, but can also be NRC project numbers or others. If no project number exists, please use other information that is useful or that helps other users identify which project this directory is connected to.

Example:
If the project name is "Cool Project" and the internal project number is "11111", then the resulting naming convention would be:

`11111_coolproject`

Always check if there is an existing project directory for your project before you use this script. The script will stop if it detects that the
directory you want to create already exists. However it will not detect deviations of the same project name. Thus, make sure you have checked if
a directory has already been created for your project.