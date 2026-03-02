A workflow example is presented in the figure below.

![](https://github.com/NorwegianVeterinaryInstitute/ATLAS/blob/main/img/atlas_data_flow.png)


The following core concepts encompass the ATLAS workflow.

### Project
A project is defined as a specific top-level entity, such as research project or a surveillance programme. The key function of the project is to group different studies together under the same top-level directory. This makes it easier to find the directories, and makes it easier to collaborate between colleagues.

### Activate
Activating data is here defined as unpacking and transfering data from tarballs to an active directory. The concept is designed to only extract what you need, and not moving and unpacking whole tarballs. This ensures that a lot less storage space is used. Activating data also encompass validation and logging of the file transfer, ensuring reproducibility.

### Study
A study is a sub-level directory below the project, and the main working element in ATLAS. A study encompass a specific set of analyses, most often connected to a publication, a hypothesis, or a ring-test, for example. One project has several studies, for example one per planned paper in a research project. Creating separate studies like this allows flexibility, as it makes it possible to freeze/thaw and archive these separately. This will free up more storage space, making it easier for everyone to work together. 

### Freeze/Thaw
Freezing involves temporarily packing and moving a study to a storage directory. This is especially useful when you don't expect to work on a study for a long time, freeing up space for others to use. Similarly, thawing moves the data from the storage directory back to the analysis directory, and reconstitutes the original data by automatically reactivating the data.

### Archive
Achiving a study is to permanently pack and move a study to NIRD for long-term storage. This is done on complete studies. The idea is to create a tarball that can be shared, f.ex. in a research paper.