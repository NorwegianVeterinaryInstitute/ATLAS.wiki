The scripts are designed to be used in a specific order. This is because some scripts rely on the presence of directories generated in other scripts.

<img align="left" src="https://github.com/user-attachments/assets/cd85182b-2774-4a04-a414-ae811562c4c6" width=40% height=40%>

First, the `create_project.sh` script is used to generate the top-level directory for the project. This only has to be done once per project. Then, data needs to be transferred from NIRD to Saga, this is done by the `activate_data.sh` script. After that, a study can be created by using the `create_study.sh` script, which will auto-populate the study with the necessary files for reproducible and collaborative work. Individual studies can be stashed away temporarily by using the `stash.sh` script, followed by the `unstash.sh` script to reconstitute the study and the connected data. Lastly, individual studies may be permanently archived when the work is done by using the `archive_study.sh` script, enabling proper long-term storage of analysis data.

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

<br>

The scripts follow a set of core concepts:
### Activate
Activating data is here defined as unpacking and transfering data from tarballs to an active directory. The concept is designed to only extract what you need, and not moving and unpacking whole tarballs. This ensures that a lot less storage space is used. Activating data also encompass validation and logging of the file transfer, ensuring reproducibility.

### Project
A project is defined as a specific top-level entity, such as research project or a surveillance programme. The key function of the project is to group different studies together under the same top-level directory. This makes it easier to find the directories, and makes it easier to collaborate between colleagues.

### Study
A study is a sub-level directory below the project, and the main working element in ATLAS. A study encompass a specific set of analyses, most often connected to a publication, a hypothesis, or a ring-test, for example. One project has several studies, for example one per planned paper in a research project. Creating separate studies like this allows flexibility, as it makes it possible to freeze/thaw and archive these separately. This will free up more storage space, making it easier for everyone to work together. 

### Freeze/Thaw
Freezing involves temporarily packing and moving a study to a storage directory. This is especially useful when you don't expect to work on a study for a long time, freeing up space for others to use. Similarly, thawing moves the data from the storage directory back to the analysis directory, and reconstitutes the original data by automatically reactivating the data.

### Archive
Achiving a study is to permanently pack and move a study to NIRD for long-term storage. This is done on complete studies. The idea is to create a tarball that can be shared, f.ex. in a research paper.