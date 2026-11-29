# Assessment 1: Secure Copyright Enclave – UML Design Proposal

[← Back to e-portfolio home](../README.md) · [Unit 3 page](../units/unit-03.md)

*Individual submission, end of Unit 3 · 20% of the module mark · 600 words*

## The brief in short

Design a secure enclave for copyright owners and performers to store lyrics, music scores and recordings. The design had to include a database, checksums to confirm integrity, encryption at rest, creation and modification timestamps, and different roles: administrators who can create and delete artefacts, and users who can add, view and modify their own entries but only view those of others. It had to be modelled with at least three different UML diagram types, including a class diagram, and show the database, data structures and data flows.

## My submission

### 1. Introduction

Songwriters and performers face a growing number of copying disputes, and many now want a trusted place to lodge their work. In this proposal I design a secure enclave that stores lyrics, scores and recordings, can prove an artefact has not been altered, and keeps a reliable record of when it was created or changed. I modelled the system in Umbrello UML Modeller using UML 2.5.1 notation (Object Management Group, 2017), with five diagram types so that behaviour, structure and data are viewed from the angle that suits them (Booch, Rumbaugh and Jacobson, 2005).

### 2. Roles and use cases

<img width="1213" height="980" alt="preview-4" src="https://github.com/user-attachments/assets/4f59d2d0-6382-4994-8366-d21282494413" />

*Figure 1. Use case diagram – roles, permissions and included security functions*

Figure 1 sets out who can do what. Administrator is a generalisation of Rights Holder, inheriting every user capability and adding creation, deletion and user management. Rather than invent a permission scheme, I reused the role-based access control model of Sandhu et al. (1996). Hashing, encryption and timestamping are «include» relationships, because no upload should be able to skip them. I also added a read-only Auditor, since a log nobody reviews offers little protection.

### 3. Application design

<img width="1377" height="868" alt="preview-3" src="https://github.com/user-attachments/assets/973bf3e1-2db5-4f10-a9df-9ebfda79091b" />

*Figure 2. Class diagram – application design*

Figure 2 is where the object-oriented principles do most of the work. User and Artefact are abstract, and Lyrics, MusicScore and Recording each override getMediaType(), giving inheritance and polymorphism. Attributes are private, so a checksum can only be set through the service layer and ownership is checked through isOwnedBy(). ArtefactService acts as a Facade, a single entry point for clients. HashStrategy and CipherStrategy follow the Strategy pattern (Gamma et al., 1994), so SHA-256 could be replaced by SHA-3 without touching callers, while ArtefactRepository keeps persistence apart from business logic (Fowler, 2003).

### 4. Database and data structures

<img width="400" height="339" alt="thumbnail" src="https://github.com/user-attachments/assets/0d737f5d-2f6e-4dd1-87fd-90d857454d8e" />

*Figure 3. Entity relationship diagram – database design*

The database (Figure 3) is normalised to third normal form. Audio files stay out of the rows; artefact_versions holds a pointer to the ciphertext, its IV, a wrapped per-artefact key (envelope encryption), the SHA-256 digest (National Institute of Standards and Technology, 2015) and an RFC 3161 timestamp token (Adams et al., 2001). As a data structure, each artefact is an ordered list of immutable versions, so its history can serve as evidence in a dispute. The audit log is a hash chain: each entry stores the previous entry's hash, so any deletion or edit becomes visible.

### 5. Data flow


<img width="1476" height="812" alt="preview-2" src="https://github.com/user-attachments/assets/bc5e3948-f179-4ea5-ac64-a281994f27a9" />


*Figure 4. Sequence diagram – secure upload data flow*

Figure 4 follows one upload. Authorisation is checked before any processing, reflecting complete mediation and least privilege (Saltzer and Schroeder, 1975). The digest is calculated before encryption, tying integrity to the original work, and AES-256-GCM provides authenticated encryption (Dworkin, 2007).

<img width="1003" height="1204" alt="preview" src="https://github.com/user-attachments/assets/26bd67a8-c3cb-4fd7-9cda-2fb69cd3fcdf" />

Figure 5 shows the edit decision: a non-owner is refused and the attempt logged, addressing broken access control, which OWASP ranks as the top web risk (OWASP Foundation, 2021).

### 6. Critical evaluation

The design involves trade-offs. I chose role-based over attribute-based access control (Hu et al., 2014): ABAC could express rules such as 'co-writers may edit', but it adds policy complexity that three roles do not yet need. A plain digest lets anyone holding a copy confirm a file is stored; a keyed HMAC would hide this but complicate public verification. A hash also proves integrity, not authorship, so digital signatures would be needed for that. An external timestamping authority gives stronger evidence than the server clock, at the cost of an outside dependency. Finally, the byte[] signatures will not suit large FLAC files, so streaming will be needed at implementation.

### 7. Professional reflection

I would expect a small Scrum team to build this (Schwaber and Sutherland, 2020): a product owner from the rights-holder community, two developers and a tester. I would act as security architect. In my IT administration work, most access problems I meet are not sophisticated attacks but folders shared too widely, and that shapes how I read the AccessPolicy class. Each sprint I would run a STRIDE threat-modelling session (Shostack, 2014) and turn findings into testable acceptance criteria, such as 'a non-owner edit returns 403 and is logged'. Front-end work is not my strength, so I would pair with a colleague there. Above all, I would keep these diagrams as living documents, updated each sprint rather than frozen after approval.

## Tutor feedback

**Overall mark: 77/100**

| Criterion | Mark | Main point for improvement |
| --- | --- | --- |
| Knowledge and understanding | 20/25 | Clarify associations, multiplicities and visibility; make admin and rights-holder permissions explicit. The ER diagram is not a UML diagram type, although the other four meet the requirement. |
| Application of knowledge | 19/25 | Explain key management and rotation, show integrity verification on retrieval, and keep timestamps consistent across versions. |
| Criticality | 20/25 | Discuss key compromise and audit-log tampering more deeply, and compare the chosen patterns with alternatives. |
| Presentation and structure | 18/25 | Remove repeated discussion of the activity diagram, enlarge small diagram text, and check references against the Essex style. |

## References

Adams, C., Cain, P., Pinkas, D. and Zuccherato, R. (2001) *Internet X.509 public key infrastructure time-stamp protocol (TSP)*. RFC 3161. Internet Engineering Task Force. Available at: https://doi.org/10.17487/RFC3161 (Accessed: 31 October 2026).

Booch, G., Rumbaugh, J. and Jacobson, I. (2005) *The unified modeling language user guide*. 2nd edn. Upper Saddle River, NJ: Addison-Wesley.

Dworkin, M. (2007) *Recommendation for block cipher modes of operation: Galois/Counter Mode (GCM) and GMAC*. NIST Special Publication 800-38D. Gaithersburg, MD: National Institute of Standards and Technology. Available at: https://doi.org/10.6028/NIST.SP.800-38D (Accessed: 31 October 2026).

Fowler, M. (2003) *Patterns of enterprise application architecture*. Boston, MA: Addison-Wesley.

Gamma, E., Helm, R., Johnson, R. and Vlissides, J. (1994) *Design patterns: elements of reusable object-oriented software*. Reading, MA: Addison-Wesley.

Hu, V.C., Ferraiolo, D., Kuhn, R., Schnitzer, A., Sandlin, K., Miller, R. and Scarfone, K. (2014) *Guide to attribute based access control (ABAC) definition and considerations*. NIST Special Publication 800-162. Gaithersburg, MD: National Institute of Standards and Technology. Available at: https://doi.org/10.6028/NIST.SP.800-162 (Accessed: 8 November 2026).

National Institute of Standards and Technology (2015) *Secure hash standard (SHS)*. FIPS PUB 180-4. Gaithersburg, MD: NIST. Available at: https://doi.org/10.6028/NIST.FIPS.180-4 (Accessed: 31 October 2026).

Object Management Group (2017) *OMG unified modeling language (OMG UML), version 2.5.1*. Needham, MA: Object Management Group. Available at: https://www.omg.org/spec/UML/2.5.1 (Accessed: 31 October 2026).

OWASP Foundation (2021) *OWASP Top 10:2021*. Available at: https://owasp.org/Top10/ (Accessed: 31 October 2026).

Saltzer, J.H. and Schroeder, M.D. (1975) 'The protection of information in computer systems', *Proceedings of the IEEE*, 63(9), pp. 1278–1308. Available at: https://doi.org/10.1109/PROC.1975.9939 (Accessed: 31 October 2026).

Sandhu, R.S., Coyne, E.J., Feinstein, H.L. and Youman, C.E. (1996) 'Role-based access control models', *Computer*, 29(2), pp. 38–47. Available at: https://doi.org/10.1109/2.485845 (Accessed: 31 October 2026).

Schwaber, K. and Sutherland, J. (2020) *The Scrum guide*. Available at: https://scrumguides.org/scrum-guide.html (Accessed: 31 October 2026).

Shostack, A. (2014) *Threat modeling: designing for security*. Indianapolis, IN: Wiley.
