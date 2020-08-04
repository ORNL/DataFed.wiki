# DataFed Introduction

DataFed is a federated data collaboration and management system for science. DataFed provides many features that ease the data management burden associated with general scientific research; however, the primary goal of DataFed is to improve scientific data quality by enabling precise full-life-cycle control over data artifacts, with the ability to uniformly share and access data across geographically distributed facilities. The combined capabilities of DataFed directly support the concept of "repeatable science" by unambiguously identifying data, capturing context and metadata, and by providing the means to access and utilize data globally.

DataFed can be thought of as a "Tier 2+" distributed data storage system - meaning it is intended for creating and working with data that is of medium- to long-term significance to the owner and/or collaborators. Unlike a Tier 1 storage system (i.e. a local file system), DataFed compromises raw access performance in favor of FAIR principles. While DataFed shares many features with Tier 3 storage systems (i.e. data archives), DataFed allows data and metadata to be updated and specifically includes features for disseminating any changes to downstream dependents (via provenance) and/or data subscribers. DataFed also provides additional collaboration features to enable precise "in-band" communication regarding data and collections of data (as opposed to ad hoc methods such as email).

DataFed utilizes Globus for efficient and secure data transfers, as well as for user authentication. Globus can be thought of as a "data network" where data transfers take place between Globus "endpoints" - which are Globus services that enable access to underlying file systems hosted by member organizations. DataFed adds a data management layer on top of Globus that permits data to be located and accessed without needing to know where the data is physically stored within the Globus network. Because DataFed relies heavily on Globus, it is recommended that DataFed users familiarize themselves with how Globus works from ther online documentation at [https://www.globus.org/what-we-do](https://www.globus.org/what-we-do "Globus Documentation Link").

# DataFed Publications and Presentations

[DataFed CSCI 2019 Paper](files/DataFed_CSCI_2019.pdf "DataFed CSCI 2019 PDF")

