# Core concepts
Conceptually, ATLAS follows six core concepts: Project, Study, Activation, Freezing, Thawing, and Archiving. All of these concepts work together to enable reproducible and collaborative analyses of sequencing data. Each concept is described in detail below.

### Project
A project is defined as a specific top-level entity, such as research project or a surveillance programme. The key function of the project is to group different studies together under the same top-level directory. This makes it easier to find the directories, and makes it easier to collaborate between colleagues.

### Study
A study is a sub-level directory below the project, and the main working element in ATLAS. A study encompass a specific set of analyses, most often connected to a publication, a hypothesis, or a ring-test, for example. One project may have several studies, for example one per planned paper in a research project. Creating separate studies like this allows flexibility, as it makes it possible to freeze/thaw and archive these separately. This will free up more storage space, making it easier for everyone to work together.

### Activation
Activating data is here defined as unpacking and transfering data from tarballs to an active directory. The concept is designed to only extract what you need, and not moving and unpacking whole tarballs. This ensures that a lot less storage space is used, and less data transfer. Activation also encompass validation and logging of file transfers, ensuring reproducibility.

### Freezing/Thawing
Freezing involves temporarily packing and moving a study to a storage directory. This is especially useful when you don't expect to work on a study for a long time, freeing up space for others to use. Similarly, thawing moves the data from the storage directory back to the analysis directory, and reconstitutes the original data by automatically reactivating the data.

### Archive
Achiving a study is to permanently pack and move a study for long-term storage. This is done on complete studies. The idea is to create a tarball that can be shared, f.ex. in a research paper.

# Workflow example
The directory paths used in ATLAS are provided in a configuration file, which makes ATLAS flexible for many system set-ups. Below is an example of ATLAS from our storage and HPC systems.

![](https://github.com/NorwegianVeterinaryInstitute/ATLAS/blob/main/img/atlas_data_flow.png)