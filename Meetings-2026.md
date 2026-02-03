## Date: 2026-02-03 11:00 CET

### Agenda
* [STA work](https://github.com/orgs/cs3org/projects/3) status update
* Spec work
  - v1.3 is out. Tried to fix the formatting but failed -> need to involve the WG chairs.
* CS3 workshop
  - Eventually we are going to have an OCM Campfire for the technology foundation, and an Interoperability and Federations session for the "consumers" of OCM.
* AOB
  - [EC call for feedback about Open Source](https://digital-strategy.ec.europa.eu/en/news/commission-opens-call-evidence-open-source-digital-ecosystems), ends today

### Present
* [Giuseppe Lo Presti](https://github.com/glpatcern)
* [Enrique P. Arnaud](https://github.com/enriquepablo) [offline report]
* [Micke Nordin](https://github.com/mickenordin)
* [Yul Bahat](https://github.com/yulbahat)
* [Julian Koberg](https://github.com/kobergj)
* [Rasmus Welander](https://github.com/rawe0)
* [Michael Barz](https://github.com/micbar)
* [Mahdi Baghbani](https://github.com/MahdiBaghbani)

### Minutes
* STA work
  * Enrique [offline]: progress on fixing https://github.com/nextcloud/server/pull/57234 but some errors are due to recent changes from upstream (the PR is against master).
  * STA reached out about publicity, we should do something about this.
  * FileSender has sent a proposal to implement OCM with funding from STA
  * CernBox will merge tests soon, ownCloud and OpenCloud has not received PR:s yet.

* Spec work
  * 1.3 is out, but formatting of ASCII art is broken, we need help with this. Giuseppe will send an email to the mailing list to see if someone can assist.
  * Request to share and discovery - is this something we want? Big Tech have this functionality, were you get knowledge about a resource, and can request access. From ownCloud side OCM is seen as complicated and mostly useful for scientific usecase, so adding features is ok even if only useful for research.

* CS3 Workshop
  * The schedule will be cramped, but we will have two sessions, one for consumers and one for in-depth technical details. All vendors invited to describe their commitment to OCM, and willingness to come to Vienna IETF meeting.

* AOB
  * EC call for feedback on Open Source. We will discuss in matrix if and how to respond as a community.

## Date: 2026-01-20 11:00 CET

### Agenda
* [STA work](https://github.com/orgs/cs3org/projects/3) status update
* Spec work
  - Proposal: create a change log with all modifications so far and tag 1.3 + submit to data tracker. See https://github.com/cs3org/OCM-STA/issues/25
* CS3 workshop
  - Record number of contributions => the Campfire session on Interoperability and OCM will have to be particularly effective. Giuseppe proposes to approach the 3 major vendors to give a one-slide statement on their plans to support OCM, and there are significant contributions from other actors. A draft schedule will be published soon.
* AOB

### Present
* [Giuseppe Lo Presti](https://github.com/glpatcern)
* [Enrique P. Arnaud](https://github.com/enriquepablo)
* [Micke Nordin](https://github.com/mickenordin)
* [Yul Bahat](https://github.com/yulbahat)
* [Julian Koberg](https://github.com/kobergj)
* Ron Trompert
* [Antoon Prins](https://github.com/redblom)
* Bo Nygaard Bai

### Minutes
#### STA
* A few tests are still in need of fix for https://github.com/nextcloud/server/pull/57234 - probably done by end of week, for sure end of month.

#### Spec work
* We will create a 1.3 version tag and a 01 version of the spec and ask OCM-WG chairs to start a call for adoption. Micke will tag a version and upload the xml to the data tracker.

#### CS3 Workshop
We will hold a Campfire session in Oslo - all three major vendors will be there. European Commission may also be represented. Giuseppe will chair and Mahdi will present on the test suite.

Richard will be in Taiwan to present OCM and Micke will do the same in IETF125.

#### AOB
Should we keep a version field in the discovery? We need to talk about it in the Working group and decide, the options are:
Prescribe a version with a point release, e.g. 1.4.1 OR prescribe version 1 without points, OR remove version completely.

Should we have a IANA register for protocols, now we have webdav, ssh and webapp, but we allow anything explicitly in the the spec, maybe they can be registered in a registry.
