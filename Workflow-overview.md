The principle of the scripts located in this repository is to make it easier for users to work reproducibly, collaboratively, and structured.
The automation of transferring files and creating directories ensures that everyone adhere to the same structure, which makes collaboration much easier. Proper temporary storage and archiving enables reproducible work, and makes it easier to publish the analyses afterwards.

The scripts are designed to be used in a specific order:

`create_project.sh` -> `activate_data.sh` -> `create_study.sh` -> (`stash_study.sh/unstash_study.sh`) -> `archive_study.sh`

