![](https://github.com/NorwegianVeterinaryInstitute/ATLAS/blob/main/img/atlas_logo.png)

ATLAS (**A**utomated **T**ransfer, **L**ogging, **A**rchiving, and **S**tructures) is a set of scripts that encompasses the main workflow on Saga. The principle of the scripts located in this repository is to make it easier for users to work reproducibly, collaboratively, and structured.
The automation of transferring files and creating directories ensures that everyone adhere to the same structure, which makes collaboration much easier. Proper temporary storage and archiving enables reproducible work, and makes it easier to publish the analyses afterwards.

The scripts follow a set of core concepts:
### Activate
Activating data is here defined as unpacking and transfering data from tarballs on NIRD to `/cluster/shared/vetinst`. The concept is designed to only extract what you need, and not moving and unpacking a whole tarball from NIRD. This ensures that a lot less storage space is used. Activating data also encompass validation and logging of the file transfer, ensuring reproducibility.

### Project
A project is defined as a specific top-level entity, such as an NRC research project or a surveillance programme. The key function of the project is to group different studies together under the same top-level directory. This makes it easier to find the directories, and makes it easier to collaborate between colleagues.

### Study
A study is a sub-level directory below the project, and the main working element in ATLAS. A study encompass a specific set of analyses, most often connected to a publication, a hypothesis, or a ring-test, for example. One project has several studies, for example one per planned paper in a research project. Creating separate studies like this allows flexibility, as it makes it possible to stash/unstash and archive these separately. This will free up more storage space on Saga, making it easier for everyone to work together. 

### Stash/Unstash
Stashing involves temporarily packing and moving a study to NIRD. This is especially useful when you don't expect to work on a study for a long time, freeing up space for others to use. Similarly, unstashing moves the data from NIRD back to Saga, and reconstitutes the original data by automatically reactivating the original data.

### Archive
Achiving a study is to permanently pack and move a study to NIRD for long-term storage. This is done on complete studies. The idea is to create a tarball that can be shared, f.ex. in a research paper. The plan is to connect this to the concepts within the NIRD archive.