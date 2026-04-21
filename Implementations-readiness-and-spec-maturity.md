This page summarizes the current understanding of different aspects of the OCM specifications and the existing implementations

| Spec aspect                                      | Status     | Usage and maturity                                                   |
| ------------------------------------------------ | ---------- | -------------------------------------------------------------------- |
| Discovery endpoint                               | Production | CERNBox on v1.2 format, all other implementations on v1.1            |
| Invite endpoint                                  | Production | All known implementations can interoperate                           |
| Sharing of Files/Folders via `webdav`            | Production | Most implementations interoperate, with different auth methods       |
| Notifications of changes to shares               | -          | Implemented by Nextcloud and oCIS BUT broken interoperability        |
| Sharing of Telcos and participants via `talk`    | Production | Implemented by Nextcloud only                                        |
| Synchronization of `calendar` objects            | Production | Implemented by Nextcloud only                                        |
| Sharing of Files via `webapp`                    | Prototype  | Demonstrated by CERNBox only                                         |
| Sharing of Files/Folders for `datatx` access     | Concept    | Partially demonstrated as part of the ScienceMesh project in 2022    |
| Sharing of Files/Folders via `ssh`               | Concept    | Prototype being developed                                            |
| Enforce `criteria` in a share                    | Concept    | No implementations available                                         | 
| Enforce `must-use-mfa` requirement               | Prototype  | Partial development in Nextcloud                                     |
| Enforce `must-exchange-token` requirement        | Prototype  | Developed being finalized in Nextcloud                               |
| Sharing of RO-Crates                             | Prototype  | Being developed in CERNBox for EOSC                                  |
| Sharing of Maps via custom GIS-specific protocol | Prototype  | Being developed in connection with Open Geospatial Consortium (OGC)  |
| [Requesting to share](https://github.com/cs3org/OCM-API/pull/194) | Early concept | -                                                |
| [Publishing of datasets](https://github.com/cs3org/OCM-API/pull/196) | Early concept | -                                             |
| DNS-based discovery via TXT records [Issue](https://github.com/cs3org/OCM-API/issues/141) | Prototype | Was in the spec, no impl.    |
| [Journaling / listing shares](https://github.com/cs3org/OCM-API/discussions/219) | Early concept | Spec to be written                |
| Sharing to groups or federations [Issue](https://github.com/cs3org/OCM-API/issues/270) | Early concept | Discussions ongoing         |
