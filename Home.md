# Project Road Map
## Alpha Release
* Base functionality
  * Data CRUD, get, put operations
  * Collections and inherited permissions
  * Low-level search, saved queries
  * Projects and groups
* Web Portal
* Command Line Interface (Python)
* Python Client Library
* No focus on availability, reliability, or disaster recovery
## Beta Release
The beta release will focus on bug fixes, availability, reliability, recovery, and some "quality of life" features.
* Metadata Schema support:
  * User-defined metadata schemas for input validation
  * Evolution of metadata schemas (mapping old fields to new)
  * Automatic translation of old metadata to new schemas
  * Schema-generated metadata input forms for web portal (create and update records)
  * Schema-guided metadata search wizard for web portal
* Reliability
  * Proper handling of long-running background tasks (state stored in DB)
  * Better awareness and handling of conflicting concurrent tasks
  * Detection and reporting of update collisions (using record revision #)
* Recovery
  * Back-up/restore of core database:
    * Duplication and co-location of metadata on data repositories
    * Re-synchronize of database with stored metadata
  * Mitigation of accidental data loss
    * Mark data (record and raw data) as deleted, but delay storage recovery (i.e. use a "trash can" paradigm)
* Availability
  * Move core services off CADES to OLCF OpenShift (maybe? must investigate suitability)
  * Deploy core database on cluster with data shards
* Quality of Life:
  * Moving raw data between repositories
  * Transfer of data ownership
  * FUSE "direct" local data access via NFS
  * Get and co-located metadata files with raw data
  * Use local metadata files for update/synchronization with core
  * Mirroring / auto-synchronization of whole collections on local storage
